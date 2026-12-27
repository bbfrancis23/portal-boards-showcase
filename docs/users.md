# How it works: users

What you can do in portal-boards, step by step.

## 1. Getting started
The **home page** shows what portal-boards is, with a **Try it free with your own numbers** button (portal-boards is free during the beta) and a **Log in** button, then the two sample businesses side by side, each with a **Try this demo** button, a question each one's assistant has answered, and a preview of each business's Overview board with today's numbers. Already logged in? The home page sends you straight to your home portal.

The home page, log-in, privacy, Portals and Settings pages are drawn in portal-boards' own look, **Portal**: warm white, tan and plant green, like a sunlit room. Each portal is drawn in its own business's look, so opening one switches to it, and leaving it switches back.

Log in with GitHub or Google; the first time, that makes your account. You land on your home portal's first board. A new account with no portals is asked what kind of business it is (real estate investor or spa) and gets that business's boards with empty tables, as its home portal, ready for your own numbers. Or try a demo first, with no account: the spa or the real estate investor, each with its own link. The log-in page's "try a demo" link takes you to the home page's demos, so you pick there. The home page and the log-in page both link to the **privacy policy**, which says what's stored, who else handles it (including Anthropic, for the assistant) and how to have your account deleted. The links we post in each place carry a short tag, like `?src=biggerpockets`; if you came through one, it's saved with your demo or account, so we can count which places bring people.

```mermaid
flowchart TD
    Home["Home page"] --> LogIn["Try it free with your own numbers,<br/>or log in"]
    Home --> Demo["🎟️ Try this demo:<br/>real estate investor or spa"]
    LogIn -- "or try a demo" --> Home
    Demo --> Sample["Your own sample spa or<br/>real estate portfolio, for 24 hours"]
    LogIn --> Which{"GitHub or Google?"}
    Which --> Approve["Approve on GitHub / Google"]
    Approve --> Any{"Any portals yet?"}
    Any -- "yes" --> HomePortal["🏠 Your home portal's first board<br/>(no home chosen: your first portal)"]
    Any -- "no" --> Pick{"What kind of business is it?"}
    Pick -- "Real estate investor" --> Investor
    Pick -- "Spa" --> Studio
    HomePortal -.- Portals["Portals page<br/>all your portals"]
    Portals --> New["New portal"]
    New --> Kind{"Start from"}
    Kind -- "Wellness studio" --> Studio["Portal with ready-made boards:<br/>Overview · Schedule · Members · Revenue"]
    Kind -- "Real estate investor" --> Investor["Portal with ready-made boards:<br/>Overview · Properties · Rentals ·<br/>Short-term stays · Flips · Expenses"]
    Studio --> Board["First board"]
    Investor --> Board
    Portals -- "open a portal" --> Board
    Board -. "empty tables" .-> Started["✅ Getting-started card:<br/>three tables to fill in"]
```

**The demo:** a banner at the top says how many hours your sample portal has left. Trying the other demo adds it to your portals, on the same clock. You can add and change rows, add widgets and rearrange them, and ask the assistants, but not delete portals, dashboards or widgets. Logging in from the demo keeps the portal: it becomes yours, or moves into the account you already have. Then you're asked: keep exploring the sample, or start fresh with your own numbers? Starting fresh adds an empty portal of the same kind and makes it your home; the sample stays in your Portals list.

**Getting started:** while a portal's first tables are empty, its first board shows a card with three steps. An investor's are your properties, this month's rent and this month's expenses; a spa's are your members, this week's classes and this month's sales. Each table step has **Paste**, which opens that table's paste window on its own board, and **Blank spreadsheet**, which downloads a CSV with the table's column names to fill in. The classes step opens the schedule. Every unfinished step also has **Help me with this**, which opens the assistant on the board you're on and asks it a question like "How do I add my rent payments?", using one of the day's questions. Anything you'd already started typing stays in the box. Any board's assistant can walk you through pasting, matching your columns, adding a row by hand and the blank spreadsheet, and if you paste rows into the chat, it can add them for you. A step shows a check once its table has a row, and the card goes away when they all do, or for good when you close it. Demo guests don't see it.

## 2. Working on a board
A board is a grid of widgets. Add tables and schedules first, then the stats and charts that read from them.

In a real estate investor portal, each board starts with its numbers along the top, a chart under them and its tables below. The Overview shows net cash flow this month: the rentals' cash flow, rent plus stay payouts less expenses. Rent, stay payouts and expenses sit on their own beside it, then net cash flow for each of the last six months (this month up to today, so it matches), total equity, and what the properties are worth by strategy. Flips aren't in cash flow: a flip's costs go on its deal, and the Flips board judges each one by what it sold for, less what it cost to buy, rehab, hold and sell. Each deal also keeps its rehab's % complete and a revised rehab budget, so the original budget still shows how far a rehab ran over. When a number isn't on the board, like a flip's selling costs before it sells, the flips assistant estimates it with the usual rule of thumb and says it's an estimate. The Expenses table is for the rentals and the LLC. Each strategy keeps its own color on every chart: long-term turquoise, month-to-month green, short-term copper and flips terracotta.

```mermaid
flowchart TD
    Board["📋 Board"]

    Board --> Add["➕ Add widget"]
    Add --> Presets["Pick from the template's presets:<br/>Tables → Schedules → Stats → Charts"]
    Presets --> Note["A stat or chart appears in the list<br/>once its table or schedule is in the portal"]

    Board --> Arrange["✋ Arrange"]
    Arrange --> Drag["Drag a widget by its title"]
    Arrange --> Resize["Resize from the corner"]
    Arrange --> Saved["Saved automatically"]

    Board --> Menu["⋯ Widget menu"]
    Menu --> Rename["Rename"]
    Menu --> Delete["Delete (asks first)"]
    Delete --> DelData["Deleting a table or schedule also deletes<br/>the stats and charts that read it (listed first)"]

    Board --> Rows["📝 Table rows"]
    Rows --> AddRow["Add a row<br/>(in a pop-up on a phone)"]
    Rows --> PasteCsv["Paste from a spreadsheet<br/>(match the columns, see a preview,<br/>add the rows that fit)"]
    Rows --> EditRow["Edit a row"]
    Rows --> DelRow["Delete a row (asks first)"]
    AddRow --> Required["Required columns<br/>must be filled in"]
    EditRow --> Required
    AddRow --> Live["Stats and charts using<br/>that table update right away"]
    PasteCsv --> Live
    EditRow --> Live
    DelRow --> Live

    Board --> Sched["📅 Schedule<br/>opens on this week;<br/>day, month and year views too"]
    Sched --> NewEntry["Click an empty time<br/>to add a class or appointment"]
    Sched --> EditEntry["Click an entry to edit it:<br/>title, times and staff;<br/>a class's type, capacity and booked;<br/>an appointment's service and client"]
    EditEntry --> DelEntry["Delete it (asks first)"]
    Sched --> MoveEntry["Drag an entry to move it,<br/>or its edge to change its length"]
    NewEntry --> Live
    EditEntry --> Live
    MoveEntry --> Live
```

Names and text have a length limit, and a box stops taking characters when it's reached: 50 for a dashboard name, 100 for a portal name or widget title, 200 for a portal description, 25 for a text cell such as a member's name, 100 for an address, and 1,000 for a note, which gets a bigger box. A pasted row with a longer cell is skipped and counted with the others.

**Times on a schedule** read as AM and PM, like 1:30 PM, both on the calendar and in the box where you add or edit an entry.

**Pasting from a spreadsheet.** Copy cells from Excel, Google Sheets or Numbers, header row included, and paste them into the table's **Paste from a spreadsheet** box. A sheet column whose header is the same as a table column's name is matched right away. For the rest, pick where each table column comes from, or press **Match my columns**: Claude reads your header row, your first 20 rows, and the different values in columns that repeat only a few, and matches them by meaning (Property Name goes to Name, LTR to Long-term), which counts as one of the day's assistant questions. You can change any match it makes. A value that isn't one of a column's choices can be given one, or its rows skipped. Before anything is added you see the first 5 rows as they'll look, and how many rows will be skipped and why.

## 3. Organizing
The bar under the header shows where you are: the portal switcher, then the portal's boards as tabs (a menu on a phone).

```mermaid
flowchart LR
    subgraph Portals["Portals page"]
        PNew["Create a portal"]
        PEdit["Rename a portal or change its description<br/>(none shows the template's)"]
        PTheme["Pick a portal's theme<br/>(real estate investor: Blueprint or Arizona;<br/>its picture and assistants switch too)"]
        PHome["🏠 Make a portal your home<br/>(where log-in lands; marked in the switcher)"]
        PDel["Delete a portal<br/>(removes everything in it)"]
    end
    subgraph Bar["Bar under the header"]
        Switch["Portal switcher<br/>jump to another portal or All portals"]
        Tabs["Board tabs<br/>+ creates a board"]
    end
    subgraph Boards["On a board"]
        BEdit["Rename a board"]
        BDel["Delete a board<br/>(removes its widgets)"]
    end
```

## 4. Settings
Open it from the avatar menu.

```mermaid
flowchart LR
    Settings["⚙️ Settings"]
    Settings --> Account["Account<br/>avatar, name, email,<br/>linked GitHub / Google"]
    Settings --> Appearance["Appearance"]
    Appearance --> LiteNite["Lite or Nite"]
    Appearance --> Motion["Reduce motion<br/>boards stop gliding,<br/>the background stops drifting"]
    LiteNite --> Kept["Both are remembered<br/>after a reload"]
    Motion --> Kept
```

### Send feedback
The **Feedback** button in the header (just its icon on a phone) sends us a message: what's working, what isn't, or what's missing. The page and board you're on are sent with it. Tick the box if we may reply to your log-in email. It works in a demo too, without the reply box, since a demo has no email.

## 5. The board assistant
Every board has its own assistant, shown at the top of the assistant panel. On the wellness studio's boards, each one is a member of the spa's staff. On the real estate investor's boards, the crew depends on the portal's theme: in Blueprint, the staff of a modern firm, shown by their titles; in Arizona, the Wild West look, the crew of Hollister & Sons Land Company, an old West outfit in Phoenix. Click their picture or name to read about them.

On a computer the assistant panel starts open. The sparkles button in the header closes it, to give the page more room, and turns into an **Ask the assistant** button that opens it again. Your browser remembers if you closed it. On a phone the panel starts closed, and the same button, without the words, opens it.

```mermaid
flowchart LR
    Open["📋 Open a board"] --> Who["🧑‍💼 The panel shows who answers<br/>Spa: Mira 6 · Daisy 3 · Willow 4 · Holt 6<br/>Investor, Blueprint: the Architect · the Archivist<br/>the Super · the Hostess · the Estimator · the Controller<br/>Investor, Arizona: Wyatt · Clay · Etta<br/>Belle · Doc · Annie"]
    Who --> Bio["Click them<br/>to read their story"]
    Who --> Greet["👋 An empty chat: they greet you<br/>and suggest a few questions"]
    Greet -- "click one" --> Answer
    Who --> Ask["💬 Ask a question<br/>Enter sends, Shift+Enter adds a line"]
    Ask --> Answer["The answer appears as it's written,<br/>using that board's numbers"]
```

- New boards you add to a wellness portal are answered by Mira 6, the manager.
- Before you've asked anything, the assistant greets you in their own voice (a different line now and then) and offers a few questions about their board. Clicking one asks it, just as if you'd typed it.
- Each board keeps its own conversation. Leave the board or reload the page, and it's still there when you come back.
- The assistant remembers what you've been talking about, so a follow-up like "and last month?" works.
- **New conversation**, at the top of the chat, clears that board's conversation and starts fresh.
- **Limits:** a question can be up to 2,000 characters (a count appears near the end). You can ask 5 questions a minute and 30 a day across all your boards; the day starts over at midnight UTC, and the assistant tells you how many hours that is. The assistant reads each stat's and chart's numbers as they appear on the board, over all your rows. For questions about particular rows it looks them up, and with a very big table it says when an answer is based on the newest 200 only.

### The assistant can change the board
Ask for a change and the assistant makes it, the same way you would by hand. The board updates as soon as it's done.

```mermaid
flowchart LR
    Ask["💬 Add a bar chart of<br/>monthly revenue"] --> Pick["🧑‍💼 Mira 6 picks it from<br/>the Add widget menu's list"]
    Pick --> Board["📊 The chart appears<br/>on the board"]
    Pick --> Badges["🏷️ Badges under the answer<br/>Looked at widgets to add · Added a widget"]
```

- It can only do what you can do yourself: add rows, change a row, add a widget from the **Add widget** list, rename a widget, move or resize it, or remove it. It can't design a new chart or change a table's columns.
- Each staff member sticks to their own job. **Mira 6**, **the Architect** or **Wyatt** (and the general assistant) can change widgets; everyone else adds and changes rows.
- The badges under an answer show what it did. Solid badges changed the board; light ones only looked. Rarely, a red outlined badge, like "Couldn't update a row", means it tried something the app didn't allow. They stay when you come back.
- Before removing a table or schedule that has data or charts reading from it, it asks you first.
- A big request may stop partway; the answer says so, and you can ask it to carry on.
- **Undo:** an answer that changed the board has an **Undo N changes** button under it. Click it to put back everything that answer changed, including a removed table with its rows and charts. It stays until you ask your next question or leave the board.

### The Portal Boards Assistant
Outside your portals there's one assistant, the **Portal Boards Assistant**, who knows how portal-boards works. She answers from the same how-it-works pages you're reading, so she can explain portals, templates, the demos, the assistants, settings and privacy. She can't see inside anyone's portal or change anything: for questions about a board's numbers, she sends you to that board's own assistant.

```mermaid
flowchart LR
    Where["🏠 Home, log-in, privacy<br/>Portals, Settings"] --> Open["✨ The assistant panel"]
    Open --> GK["💁 Portal Boards Assistant<br/>greets you, suggests questions"]
    GK --> Ask["💬 Ask how anything works"]
    Ask --> Answer["The answer appears as it's written"]
    Ask -. "a board's numbers" .-> Board["She sends you to<br/>that board's assistant"]
```

- She's in the assistant panel, which opens and closes the same way as on a board.
- You don't need an account to ask her.
- Her conversation isn't saved: reloading the page or **New conversation** starts fresh.

## 6. Coming soon
```mermaid
flowchart LR
    More["🏪 More kinds of business<br/>each with its own template,<br/>look and assistants"]

    classDef planned stroke-dasharray: 5 5
    class More planned
```

New kinds of business are being added all the time. If yours isn't here yet, come back and check again.
