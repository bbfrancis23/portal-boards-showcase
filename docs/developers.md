# How it works: developers

The programmer's view of portal-boards. The full architecture plan lives in the private source repo.

## 1. System architecture
One Vercel project serves two services from the same origin: the Vite SPA and the FastAPI backend. Locally, Vite proxies `/api` to `127.0.0.1:8000`.

```mermaid
flowchart LR
    Browser["Browser<br/>React 19 SPA<br/>Mantine · TanStack Query"]

    subgraph Vercel["Vercel (region pdx1)"]
        Rewrites{"rewrites"}
        Frontend["frontend service<br/>Vite build"]
        Backend["backend service<br/>FastAPI app.main:app"]
    end

    subgraph Data["Database"]
        SQLite[("SQLite<br/>local and tests")]
        Turso[("Turso / libSQL<br/>production")]
    end

    GitHub["GitHub OAuth"]
    Google["Google OAuth"]
    Claude["Claude API<br/>Anthropic SDK"]

    Browser --> Rewrites
    Rewrites -- "/(.*)" --> Frontend
    Rewrites -- "/api/(.*)" --> Backend
    Backend -- "SQLAlchemy 2.0" --> SQLite
    Backend -- "sqlite+libsql" --> Turso
    Backend <-- "Authlib" --> GitHub
    Backend <-- "Authlib" --> Google
    Backend -- "streams answers" --> Claude
```

## 2. Request lifecycle
Every call goes through the typed openapi-fetch client, which sends the `pb_session` cookie. Every query is scoped to the current user through `Portal.owner_id`, and anything the user doesn't own returns 404.

```mermaid
sequenceDiagram
    autonumber
    participant C as React component
    participant H as TanStack Query hook
    participant A as api client (openapi-fetch)
    participant R as FastAPI router
    participant U as get_current_user
    participant O as get_owned_board
    participant DB as Database

    C->>H: useWidgets(boardId)
    H->>A: api.GET("/api/boards/{board_id}/widgets")
    A->>R: HTTP + pb_session cookie
    R->>U: decode JWT
    alt no or invalid cookie
        U-->>A: 401
        A-->>C: redirect to /log-in
    else valid
        U->>U: refresh cookie if older than 24h
        R->>O: board joined through Portal.owner_id
        alt not the owner
            O-->>A: 404
        else owner
            O->>DB: select widgets
            DB-->>R: rows
            R-->>A: Pydantic response (typed by schema.d.ts)
            A-->>H: data
            H-->>C: cached data, re-render
        end
    end
```

## 3. Data model
SQLAlchemy 2.0 typed models. Every foreign key below the user is `ON DELETE CASCADE`, so deleting a portal removes its boards, widgets and rows. A stat or chart's link to its table or schedule is not a foreign key: it's `source.widget` inside its JSON config, or each part's `widget` in `sources` for one that combines tables (#252), and in `dividedBy` for a stat that divides (#321). So deleting a table or schedule removes its readers in code, combined ones included (`get_widget_dependents`, in the same commit), and `GET /api/widgets/{id}/dependents` lists them for the delete confirmation. Each board has at most one `Conversation` with the assistant, and its `Message` rows hold each turn, with `content` as JSON blocks saved exactly as Claude sent them. Every change the board assistant's tools make is an `AgentChange` row, grouped by `turn_id`, with `before` holding how the widget or row looked (empty when the tool created it), so a whole turn can be undone. Its `widget_id` and `row_id` aren't foreign keys, because undoing a removal needs them after the thing is gone. `DailyAiUsage` counts each user's questions per UTC day for the daily limit; it's kept apart from conversations, so "New conversation" doesn't reset it. `VisitorAiUsage` counts the app assistant questions asked without an account, one row per UTC day, shared by every visitor (#263).

```mermaid
erDiagram
    User ||--o{ OAuthAccount : "logs in with"
    User ||--o{ Portal : owns
    User |o--o| Portal : "default_portal_id"
    Portal ||--o{ Board : contains
    Board ||--o{ WidgetInstance : contains
    WidgetInstance ||--o{ WidgetData : "rows (input widgets only)"
    Board ||--o| Conversation : "chat with the assistant"
    Conversation ||--o{ Message : "turns"
    Board ||--o{ AgentChange : "assistant's changes"
    User ||--o{ DailyAiUsage : "questions per day"
    User |o--o{ Feedback : "sent (kept when the user is deleted)"

    User {
        int id
        string email "unique, null for guests"
        string display_name
        string avatar_url
        bool is_guest
        datetime expires_at
        int default_portal_id
        string signup_source "the ?src= tag that brought them (#298)"
        datetime registered_at "when it became a real account"
    }
    OAuthAccount {
        int user_id
        string provider "github | google"
        string provider_account_id
    }
    Portal {
        int id
        int owner_id
        string name
        string description "null = show the template's"
        string template_id "wellness-studio | real-estate-investor | landscaping | null"
        string picked_theme "null = the template's default"
    }
    Board {
        int id
        int portal_id
        string name
        int position
        string persona_id "null = the template's default"
    }
    WidgetInstance {
        int id
        int board_id
        string type "stat | chart | table | schedule | form"
        int x
        int y
        int w
        int h
        string template_key
        json config
    }
    WidgetData {
        int id
        int widget_instance_id
        json data
    }
    AgentChange {
        int id
        int board_id
        string turn_id
        int widget_id "not a foreign key"
        int row_id "null for a widget change"
        json before "null = the tool created it"
    }
    DailyAiUsage {
        int id
        int user_id
        date day "UTC; unique with user_id"
        int questions
    }
    VisitorAiUsage {
        date day "UTC; primary key"
        int questions "all visitors together"
    }
    DemoStart {
        string template_id
        string source "the ?src= tag, or null"
        datetime created_at "outlives the guest (#298)"
    }
    Feedback {
        int id
        int user_id "null once the sender is deleted"
        string message "up to 2,000 characters"
        string page "the path they were on"
        string template_id "null outside a portal"
        string board_name "null outside a board"
        bool may_reply
        datetime created_at
    }
```

## 4. Log-in
GitHub and Google OAuth through Authlib. Accounts are linked by verified email. The session is a 7-day HS256 JWT in an httponly cookie.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant SPA as /log-in page
    participant API as FastAPI /api/auth
    participant P as GitHub or Google
    participant S as users_service
    participant DB as Database

    User->>SPA: click "Log in with GitHub/Google"
    SPA->>API: GET /api/auth/{provider}/login
    API-->>User: redirect (OAuth state in pb_oauth cookie)
    User->>P: approve
    P-->>API: GET /api/auth/{provider}/callback
    API->>P: exchange code, fetch profile + verified email
    API->>S: find_or_create_oauth_user
    S->>DB: by OAuthAccount, else by verified email, else new User
    API->>API: landing_path: home portal, else first portal, else /portals
    API-->>User: Set-Cookie pb_session (JWT, 7 days) + redirect to the landing path
```

`PUT /api/users/me/default-portal` sets the home portal (the home button on a portal card). `/portals/{id}` forwards to the portal's first board.

### Counting what each link brings
Each place we post gets its own link with a tag, like `/?src=biggerpockets` (#298). `captureSource` in `main.tsx` keeps the first valid tag of the visit (letters, numbers and dashes, up to 30) in `sessionStorage`. Starting a demo sends it as `?src=` on `POST /api/demo/{template_id}`: a new guest pass adds a `DemoStart` row, which outlives the guest, and the guest keeps the tag as `signup_source`. The log-in links carry it too (`logInHref`); the login route keeps it in the session cookie while the browser is at GitHub or Google, and the callback saves it on a new account. The first tag wins: a guest who logs in keeps the one they arrived with, and a returning user isn't retagged. `registered_at` is set when an account is made or a guest logs in; the migration fills it with `created_at` for older accounts.

The private page `/admin` reads `GET /api/admin/stats` (`services/admin_stats_service.py`): per tag and per week (starting Monday, UTC), demo starts, sign-ups, and testers, meaning accounts that added `TESTER_ROWS` (10) or more rows after `registered_at`, leaving out a demo's sample rows (they share their board's `created_at`), so a kept demo doesn't count. Only log-in emails listed in the `ADMIN_EMAILS` setting (comma-separated) get an answer; everyone else, visitors included, gets a 404, and the page then shows "Page not found".

### Feedback
The header's Feedback button (#297) shows for logged-in users and demo guests. It posts the message, the page's path and the ids of the portal and board to `POST /api/feedback`, 5 a minute per user. `save_feedback` (`services/feedback_service.py`) looks those ids up among the sender's own portals and saves the template and the board's name, not the ids: the row has to make sense after a guest and their portal are deleted at 24 hours. The user foreign key is `ON DELETE SET NULL` for the same reason. `GET /api/admin/feedback` gives `/admin` the newest 200, behind the same `ADMIN_EMAILS` check, with the sender's email only if they said we may reply.

### The demo
Anyone can try a filled-in portal without logging in: the spa (`/demo/wellness-studio`) or the real estate investor (`/demo/real-estate-investor`), each with its own link to share. Plain `/demo`, and the log-in page's demo link, go to the landing page's demos (`/#try-a-demo`), so visitors pick there. `POST /api/demo/{template_id}` makes a guest `User` (`is_guest`, `expires_at` 24 hours away) and logs them in with the same `pb_session` cookie as everyone else, so every other route works for them unchanged.

```mermaid
sequenceDiagram
    autonumber
    actor V as Visitor
    participant SPA as /demo/{template_id} page
    participant API as POST /api/demo/{template_id}
    participant S as users_service
    participant P as portals_service
    participant DB as Database

    V->>SPA: open a demo's link (logged in for real? go to their portal instead)
    SPA->>API: start the demo (once, even under StrictMode)
    Note over API: rate-limited: 10 a minute per IP, else 429<br/>no such template: 404, and no guest is made
    Note over API: a guest still in time (get_demo_guest)?<br/>already has this business: return that portal,<br/>else the new portal joins their pass
    API->>S: delete_expired_guests (portals go too, by cascade)
    API->>S: create_guest_user (expires in 24 hours), unless a guest already
    API->>P: create_portal(template, its default_portal_name, with_sample_data=True)
    P->>DB: boards, widgets and sample rows from today's date
    API-->>SPA: 201 portal id + Set-Cookie pb_session
    SPA-->>V: /portals/{id}, with a banner: hours left + log in
```

- **Expiring:** `get_current_user` turns away a guest whose `expires_at` has passed with a 401, "Your demo has expired". Expired guests are deleted when the next demo starts, and once a day by `delete-expired-guests.yml`.
- **No deleting:** `refuse_guests` answers a guest's `DELETE` on a portal, dashboard or widget with a 403, and a guest's assistant isn't offered `remove_widget` (which also refuses guests itself). The frontend hides those Delete buttons (`useIsGuest`). Rows can still be added, changed and deleted.
- **AI:** guests share the daily question cap of section 8, counted per guest.
- **Keeping the demo:** the guest's `pb_session` cookie is `SameSite=Lax`, so it still arrives when GitHub or Google redirects back to the log-in callback. The callback reads it with `get_demo_guest` (a guest whose time hasn't run out, or `None`) and passes it to `find_or_create_oauth_user`, which handles it in the same commit as the log-in:

```mermaid
flowchart TD
    CB["log-in callback<br/>get_demo_guest(cookie)"] --> Known{"provider account or<br/>verified email known?"}
    Known -- yes --> Move["move the guest's portals to that user<br/>delete the guest"]
    Known -- no --> Guest{"a demo guest?"}
    Guest -- yes --> Real["the guest becomes the account:<br/>email, name, avatar set<br/>is_guest and expires_at cleared"]
    Guest -- no --> New["create a new user"]
    Move --> Link["link the provider account, commit"]
    Real --> Link
    New --> Link
```

  A converted guest keeps its id, so its portal, boards, chats and today's question count stay as they are, and the cleanup no longer matches it. An expired guest counts as no guest: the log-in makes a new account, and the cleanup deletes the old guest.

### The landing page
`/` is the landing page (#91), drawn in Portal, the app's own theme (#263). It pitches both templates: a demo card for each, a scripted question and answer for each business's assistant (written into the page, so no Claude call), and a preview of each template's Overview board. A logged-in user is sent to their home portal (`homePagePath`, shared with the log-in page); a guest stays, to try the other demo. Its API calls only read, so visiting it never makes a guest.

```mermaid
sequenceDiagram
    autonumber
    actor V as Visitor
    participant L as / (App.tsx)
    participant API as API
    participant T as template_preview_service

    L->>API: GET /api/users/me
    API-->>L: 401 (a logged-in user is sent to their home portal instead)
    L->>API: GET /api/templates/{template_id}/preview
    API->>T: first_board_preview(template, today)
    Note over T: first board's widgets + the rows they read,<br/>built in memory: no user, no portal, nothing saved
    T-->>L: {widgets, rows by widget id}
    L-->>V: the board, drawn by the real widget components
    V->>L: Try this demo
    L-->>V: /demo/{template_id} (the only way a guest is made)
```

`BoardPreview` puts each widget's rows into its own TanStack Query client, under the key the widgets read (`["widgets", id, "data"]`), with queries turned off, so the stat and chart components draw it unchanged and never ask the server. The page also carries the link preview (`og:image` and friends in `index.html`, the image in `public/og-image.png`).

## 5. Creating a portal from a template
Templates live in code (`app/templates/`), not the database. `create_portal` copies one into new rows in a single transaction. After that the portal belongs to the user. A template offers one or more themes, each with its own crew of assistants, and the first is its `default_theme`. The New portal window offers only templates (#263): a blank portal can't hold any widgets, since templates decide them, so it's gone from the UI until Version 2 (#265). The API still accepts `template_id: null`. A portal stores only `picked_theme`, set when the owner picks a theme in Edit portal: `Portal.theme` is that pick, else the template's default (`null` for a blank portal). The portal API returns it as `theme`, with `themes` (the ones it can switch between), for the frontend to draw the portal in.

A template that isn't finished sets `listed=False`: `GET /api/templates` leaves it out, so nobody can pick it for a new portal, but `/demo/<its id>` still opens it, which is how to look at it while building. The landscaping template is unlisted until its demo is on the home page (#324).

Copying a template takes a fixed handful of statements, however many sample rows it has (#299). On Turso each statement is a network round trip, and the ORM's way of adding many objects (the driver's executemany) sends one statement per row, so the spa demo's 1,300 sample rows once took 7.8 seconds. `create_portal` now writes multi-row INSERTs, at most `ROWS_PER_INSERT` (500) rows each, reads back the ids it needs with one SELECT per kind, and rewrites every widget's sources in one UPDATE. A test counts the statements, so it can't creep back.

```mermaid
flowchart TD
    Req["POST /api/portals<br/>{name, template_id}"] --> Blank{"template_id?"}
    Blank -- "null" --> Empty["Insert Portal only<br/>(blank portal)"]
    Blank -- "a template id" --> T["get_template()"]
    T --> P["Insert Portal"]
    P --> B["One INSERT for every board<br/>(position + persona_id), then SELECT their ids"]
    B --> W["One INSERT for every widget, in template order<br/>(with template_key), then SELECT their ids"]
    W --> Ref["One UPDATE (CASE by id) rewrites each<br/>source from template key to real widget id"]
    Ref --> Sample{"with_sample_data?"}
    Sample -- "False (API default)" --> Done["Commit"]
    Sample -- "True (the demo)" --> Rows["Sample WidgetData from today's date,<br/>500 rows to an INSERT"]
    Rows --> Done
```

### Starting with your own numbers
A new account with no portals doesn't get an empty Portals page: `StartPortal` asks what kind of business it is and `useStartFresh` makes an empty portal from that template (`POST /api/portals`, no sample rows) and makes it home (`PUT /api/users/me/default-portal`) (#296). A demo guest who logs in gets the same offer: `useStartDemo` remembers the demo's template in `sessionStorage`, the log-in page marks the log-in as coming from it, and once the account is real, `AfterDemoModal` (in `AppLayout`) asks "keep exploring the sample, or start fresh?". The tab's `sessionStorage` survives the trip to GitHub or Google and back.

Each template lists its `getting_started` steps (`StartStep`: a template key, a title, a hint and the question its help button asks). `GET /api/portals/{id}/getting-started` returns them with the board and widget each one is on in this portal, and a table's column labels, leaving out any whose table was removed. `GettingStartedCard`, on the portal's first board, counts each step's rows with the same row queries as the widgets, so it updates as rows are added and hides once every step has one. **Paste** links to the table's board with `?paste=<widget id>`, which `TableWidget` reads to open its paste window; closing it drops the parameter. **Blank spreadsheet** builds a one-row CSV from the column labels in the browser. **Help me with this** (#308) stays on the board and calls `askForHelp` from `HelpQuestionContext`, which `AppLayout` provides: it opens the assistant panel, and `BoardChat` asks the step's `question` as if it had been typed, once the saved chat has loaded and no answer is still coming in. A draft in `QuestionBox` is left alone. The shared `BOARD_ASSISTANT_RULES` describe getting data in with the app's real button names, so every board's assistant can answer. Closing the card is remembered per portal in `localStorage`.

```mermaid
flowchart TD
    New["Logged in, no portals"] --> Pick["StartPortal:<br/>what kind of business?"]
    Demo["Logged in from a demo<br/>(sessionStorage mark)"] --> Ask["AfterDemoModal:<br/>keep the sample or start fresh?"]
    Pick --> Fresh["useStartFresh:<br/>POST /api/portals (empty)<br/>PUT default-portal"]
    Ask -- "start fresh" --> Fresh
    Fresh --> First["First board"]
    First --> Steps["GET /api/portals/{id}/getting-started"]
    Steps --> Card["GettingStartedCard<br/>rows per step from the row queries"]
    Card -- "Paste" --> Table["board?paste=widget id<br/>TableWidget opens PasteSheetModal"]
    Card -- "Blank spreadsheet" --> CSV["CSV of the column labels"]
    Card -- "Help me with this" --> Help["same board · panel opens<br/>BoardChat asks the step's question"]
```

### Adding a widget from a preset
The Add widget modal lists the portal template's widgets, grouped Tables → Schedules → Stats → Charts. A table or schedule can be added once per portal, and a stat or chart only when the table or schedule it reads is already in the portal.

```mermaid
flowchart LR
    Modal["AddWidgetModal"] -- "useWidgetPresets" --> List["GET /boards/{id}/widgets/presets"]
    List --> Filter["skip stats/charts whose table or schedule is missing<br/>mark tables and schedules already in the portal"]
    Modal -- "useAddWidgetPreset" --> Add["POST /boards/{id}/widgets/presets/{key}"]
    Add --> Check{"409 if the table or schedule is already in the portal<br/>or the one it reads is missing"}
    Check -- ok --> Insert["copy config, resolve each source widget,<br/>place at the bottom of the board"]
    Insert --> Inv["invalidate ['boards', id, 'widgets']<br/>(refreshes widgets and presets)"]
```

## 6. Widget rendering and live queries
Only **input** widgets (table, schedule, form) store `WidgetData` rows. **Output** widgets (stat, chart) store a `source` query in their config and compute their value in the browser, so a new row updates every stat and chart that reads it. A combined one stores `sources` instead: a query per table, each added or taken away, like the investor's net cash flow (rent plus stay payouts, less expenses) (#252). A stat can also divide its result by another query, `dividedBy`, like the landscaper's win rate (#321).

```mermaid
flowchart TD
    Page["BoardPage"] --> Canvas["DashboardCanvas<br/>react-grid-layout, 24 cols"]
    Canvas -- "useWidgets(boardId)" --> Widgets[("widgets query")]
    Canvas --> Reg["widgetRegistry.get(type)"]
    Reg --> Shell["WidgetShell<br/>drag handle · rename · delete"]
    Shell --> Table["TableWidget"]
    Shell --> Schedule["ScheduleWidget<br/>@mantine/schedule"]
    Shell --> Stat["StatWidget"]
    Shell --> Chart["ChartWidget"]
    Shell --> Placeholder["PlaceholderWidget<br/>form"]

    Table -- "useCreateWidgetRow(s) / useEditWidgetRow / useDeleteWidgetRow" --> RowsAPI["/api/.../widgets/{w}/data"]
    Schedule -- "ScheduleEntryModal (spa) or ColumnEntryModal:<br/>create / edit / delete<br/>drag or resize: useEditWidgetRow" --> RowsAPI
    RowsAPI --> Rows[("rows query<br/>per source widget")]
    Stat -- "useRowsByWidget(each source widget)" --> Rows
    Chart -- "useRowsByWidget(each source widget)" --> Rows
    Rows -- "useWidgetRows(instance.id)" --> Schedule
    Rows --> Agg["aggregate: count · sum · avg<br/>subtract · groupBy · groupOrder<br/>bucket · period"]
    Agg --> Stat
    Agg --> Chart

    Canvas -- "drag/resize stop → useSaveLayout" --> Layout["PATCH /boards/{id}/widgets/layout"]
```

## 7. CI and deploy
Every PR runs CI and gets a Vercel preview. Previews share the production database and can't log in, so pages behind log-in are checked on production after merging. Migrations are run by hand.

```mermaid
flowchart LR
    Branch["branch NNN-short-name"] --> PR["Pull request<br/>Closes #N"]
    PR --> CI
    subgraph CI["GitHub Actions ci.yml"]
        BE["backend × {sqlite, libsql}<br/>ruff · pyright · alembic upgrade + check · pytest"]
        FE["frontend<br/>lint · prettier · vitest · build"]
    end
    PR --> Preview["Vercel preview<br/>(check styling here)"]
    CI --> Merge["merge to main"]
    Preview --> Merge
    Merge --> Prod["Vercel production<br/>portalboards.com"]
    Merge -. "if there's a new migration" .-> Migrate["migrate.yml (manual)<br/>alembic upgrade on Turso"]
    Daily["every day, 09:17 UTC"] --> Guests["delete-expired-guests.yml<br/>deletes expired demo guests on Turso"]
```

## 8. The board assistant
Each board has a persona, and the assistant panel chats about the board you're on. The answer streams back as server-sent events, so words appear as Claude writes them. Each board keeps its conversation, and follow-up questions send the last 10 turns so Claude remembers what you were talking about.

Four limits keep the AI bill predictable: a question is at most 2,000 characters, a user can ask 5 a minute (slowapi, keyed by the logged-in user) and `AI_DAILY_MESSAGE_LIMIT` a day (30 by default, reset at midnight UTC), and each question sends only what Claude needs up front (below). All the refusals are JSON errors with a `detail` the panel shows as it is.

**What Claude is sent (#223).** A stat or chart goes out with `shows`: its result, worked out on the backend over **all** its source tables' rows (from any board in the portal), with the same math as the browser's `aggregate.ts`. A chart's last month or week is marked `so_far` ("28 of 30 days"), and the rules tell Claude never to compare it with a whole one. A table or schedule goes out with only its newest 50 rows, plus `rows_left_out`; Claude calls `get_widget_rows` for up to the newest 200 when a question is about particular rows. On the sample studio this took the board data from about 11,000 tokens to 3,000 on Schedule, 7,000 to 2,200 on Revenue and 3,700 to 2,000 on Members, and gave Overview its numbers for the first time.

```mermaid
sequenceDiagram
    autonumber
    participant P as AiPanel / BoardChat
    participant H as useBoardChat
    participant R as POST /api/boards/{id}/chat
    participant S as ai_service
    participant D as Database
    participant C as Claude API

    P->>H: ask("How's revenue?")
    H->>R: question (parseAs: stream)
    R->>R: question ≤ 2,000 characters? (422)<br/>AI turned on? (503) · 5 a minute per user? (429)<br/>board owned? (404)
    R->>D: count the question in DailyAiUsage<br/>(over the daily limit: 429 saying when it resets)
    R->>D: the board's conversation (created if none) and its messages
    R->>S: build_system_prompt(board)
    S->>S: get_board_ai: board persona → template default → generic
    S-->>R: [rules + persona prompt, today + board data JSON (cached)]<br/>(stats and charts: what they show · tables and schedules: newest 50 rows)
    R->>C: tool_runner(stream, effort low, persona's tools, max 8 rounds):<br/>last 10 turns + tool log (cached) + question
    loop each round
        C-->>R: text
        R-->>H: event: text (later rounds start with a paragraph break)
        H-->>P: append to the answer
        opt Claude asked for tools
            S->>D: run the tools now (generate_tool_call_response)<br/>(a cut-off round's tools never run)
            R-->>H: event: tool_call {name, ok}
            H-->>P: add a badge (red outline if it failed)
            opt a board-changing tool worked
                R-->>H: event: board_updated
                H->>H: invalidate the board's widgets and rows
            end
        end
    end
    alt the answer finished
        S->>S: hit the round cap or max_tokens? append a note saying so
        S->>D: save_turn: question + every round's text + tool_calls (name, input, ok)
        opt a board-changing tool worked
            R-->>H: event: changes_applied {turn_id, count}
            H-->>P: "Undo N changes" button under the answer
        end
        H->>H: move the turn into the saved conversation
    else AI error after the stream started
        R-->>H: event: error {status, detail}
        H-->>P: show the message under the answer (nothing saved)
    end
    Note over P,H: leaving the board aborts the request
```

### The app assistant
Outside any portal (home, log-in, privacy, Portals, Settings) the panel holds one assistant, the Portal Boards Assistant, who answers questions about the app itself (#263). She has no tools and nothing is saved: the browser keeps the chat and sends back its newest 20 turns with each question. Her knowledge is this folder's users and plain-words pages, copied into the backend (a test fails if the copies drift) and sent as a cached system block.

```mermaid
sequenceDiagram
    autonumber
    participant P as AppAssistantChat<br/>(useAppAssistantChat)
    participant R as POST /api/app-assistant/chat
    participant D as Database
    participant C as Claude

    P->>R: question + history (up to 20 turns)
    R->>R: rate limit: 5 a minute per user or IP
    alt logged in (member or guest)
        R->>D: count in DailyAiUsage (their own 30 a day)
    else visitor
        R->>D: count in VisitorAiUsage (50 a day, shared)
    end
    Note over R,D: over a limit: 429, "The assistant<br/>isn't available right now", with no count
    R->>C: her prompt + the how-it-works pages (cached) + history, no tools
    C-->>P: text events, streamed
```

### Matching pasted columns
A table's **Paste from a spreadsheet** window can ask Claude which sheet column fills each table column (#295). Headers that equal a column name are matched in the browser first, and Claude is only asked when the person presses **Match my columns**. It's one plain request, not a chat: no persona, no tools, nothing saved, and it counts as one question toward the daily limit. The answer comes back as structured output (a JSON schema), and the backend keeps only what fits: a header that's in the sheet and used once, and an option that's one of the column's choices. Every match can be changed by hand before the rows are added through the usual bulk row route.

```mermaid
sequenceDiagram
    autonumber
    participant M as PasteSheetModal<br/>(useMatchSheet)
    participant R as POST /api/boards/{b}/widgets/{w}/import/match
    participant D as Database
    participant C as Claude

    M->>R: headers + first 20 rows<br/>+ up to 25 distinct values per column (choice tables only)
    R->>R: table widget on your board? AI on? 5 a minute
    R->>D: count the question in DailyAiUsage (429 over the limit)
    R->>C: the table's columns and choices + the sample,<br/>effort low, JSON schema output
    C-->>R: {columns: [{column, header}], values: [{column, value, option}]}
    R->>R: keep_what_fits drops made-up headers,<br/>doubled headers and options that aren't choices
    R-->>M: SheetMatch (502 if Claude's answer doesn't parse)
    M->>M: mapping → preview of 5 rows → Add N rows
```

### The saved conversation
```mermaid
flowchart LR
    Open["Open a board"] --> Get["GET /api/boards/{id}/conversation<br/>role + text + tool_calls (name, ok) per message"]
    Get --> Show["BoardChat shows it,<br/>then this visit's turns"]
    New["New conversation button"] --> Delete["DELETE /api/boards/{id}/conversation<br/>messages go with it (cascade)"]
    Delete --> Empty["chat starts empty;<br/>the next question creates a new one"]
```

### Which persona answers
```mermaid
flowchart TD
    Board["Board"] --> Template{"portal has<br/>a template?"}
    Template -- "no (blank portal, API only)" --> Generic["GENERIC_AI<br/>the architect (Blueprint)"]
    Template -- "yes" --> Crew["the crew of the portal's theme<br/>e.g. Blueprint → the Architect's firm"]
    Crew --> Own{"board.persona_id?"}
    Own -- "set" --> Pick["that job in the crew<br/>e.g. Rentals → the Super<br/>(Etta in Arizona)"]
    Own -- "null" --> Default["template.persona_default_id<br/>e.g. the Architect"]
    Pick --> API["boards API sends<br/>id · name · avatar_id · bio<br/>greetings · suggested_prompts"]
    Default --> API
    Generic --> API
    API --> Panel["panel: avatar + name<br/>click → bio card"]
    API --> Empty["empty chat: a random greeting<br/>+ suggested prompt buttons<br/>click → ask(prompt)"]
```

### The board tools
Every chat can change the board; there's no separate agent mode. `create_tools` builds the tools for one turn, with the session, user, board and turn id in a closure, so Claude never passes them. Each persona lists the tools it may use: each crew's Overview assistant (Mira 6, the Architect, Wyatt, Walt) and the generic assistant get all of them, and the others can read the board and add or change rows, but not change widgets.

```mermaid
flowchart TD
    Turn["a chat turn"] --> Create["create_tools(session, user, board, turn_id)"]
    Create --> Filter["tools_for_persona<br/>drops tools the persona can't use"]
    Filter --> Runner["tool runner<br/>Claude picks a tool, up to 8 rounds"]
    Runner --> Tool
    subgraph Tool["each tool (in the thread pool)"]
        Own["get_owned_widget<br/>this board only, else 404"] --> Check["checks<br/>preset, title or row columns"]
        Check --> Record["record_change<br/>AgentChange with before"]
        Record --> Commit["commit<br/>the change and its record together"]
    end
    Commit --> Report["JSON report to Claude<br/>ids of what changed"]
    Own -- "404 / failed check" --> Refuse["ToolError<br/>Claude gets the message, nothing logged"]
    Record --> Undo["Undo the turn"]
```

| Group | Tools | Who gets it |
|---|---|---|
| Reading | `list_widgets`, `get_widget_rows` | every persona |
| Rows | `add_data_rows`, `update_data_row` | every persona |
| Widgets | `list_widget_presets`, `add_widget`, `rename_widget`, `remove_widget`, `move_widget` | each crew's Overview assistant, generic |

**The assistant can only do what a user can do by hand.** `add_widget` takes a preset key from `list_widget_presets`, the same list as the Add widget menu (shared through `widget_presets_service`), so it can't design a widget. `rename_widget` changes only the title. Rows from a tool must fit the widget's columns: required ones filled, no unknown keys, and values that fit the column type. Schedules list their columns in the template too, and a schedule entry must end after it starts and can't be booked past capacity.

### Undo
When an answer changed the board, the stream ends with `changes_applied`: the turn's id and how many tool calls changed something. The panel shows an "Undo N changes" button under that answer until the next question, a new conversation, or leaving the board.

```mermaid
flowchart TD
    Click["Undo N changes, under the answer"] --> Route["POST /api/boards/{id}/agent-turns/{turn_id}/undo<br/>your board only, else 404"]
    Route --> Changes["the turn's AgentChange rows,<br/>newest first"]
    Changes --> Kind{"what changed?"}
    Kind -- "created (before empty)" --> Delete["delete the widget or row"]
    Kind -- "row changed" --> Data["put back its data"]
    Kind -- "widget changed" --> Fields["put back its layout and config"]
    Kind -- "widget removed" --> Restore["recreate it with the same id,<br/>and its rows"]
    Delete & Data & Fields & Restore --> Done["delete the records, commit<br/>(a second Undo gets 404)"]
    Done --> Refresh["the panel refetches the board's widgets and rows"]
```

Going newest first means a removed table comes back before the stats and charts removed with it, and they come back with the same ids, so their sources still point at it.

**History remembers the tools.** The saved answer keeps only its text, not the tool requests and results. So each answer's `tool_calls` (name, input, whether it worked) are saved beside it, and `content_claude_sees` adds a one-line `tool_log` to that answer when it's sent back. Without it, Claude sees a change it doesn't remember making and denies it. The same names give the badges under the answer.
