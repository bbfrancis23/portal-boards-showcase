# How it works: in plain words

No code needed. This page explains what portal-boards is made of and what happens when you use it.

## 1. The big picture
The app has three parts, like a shop: a **shop window** you look at, a **clerk** who does the work, and a **filing cabinet** where everything is kept. You prove who you are with an account you already have (GitHub or Google), so the app never stores a password.

```mermaid
flowchart LR
    You["🧑 You<br/>in your web browser"]
    Window["🪟 The website<br/>what you see and click"]
    Clerk["🧠 The server<br/>checks who you are,<br/>saves and fetches your things"]
    Cabinet[("🗄️ The database<br/>where everything is kept")]
    ID["🪪 GitHub or Google<br/>vouches for who you are"]

    You --> Window
    Window <--> Clerk
    Clerk <--> Cabinet
    Clerk <-.->|"at log-in"| ID
```

The **privacy policy** (linked from the home page and the log-in page) says in plain words what the filing cabinet holds, who else handles it (the web host, the database company, GitHub or Google at log-in, and Anthropic when you ask the assistant a question), and how to ask for everything to be deleted. Nothing is sold, and there are no ads or tracking cookies. The one thing counted is which of our posted links brought someone, like a shop asking "how did you hear about us?": each link carries a short tag, and it's kept with the demo or the account it led to.

There's also a **suggestion box**: the Feedback button in the header. A note goes in with the page it was written on, and only the owner can open the box. Notes stay even after a demo ends, but then they no longer say who wrote them.

## 2. How things fit together
Everything you make sits inside something bigger, like folders inside folders.

```mermaid
flowchart TD
    Account["👤 Your account"]
    Account --> P1["🏢 Portal: Atrium Spa and Wellness<br/>one per business"]
    Account --> P2["🏢 Portal: another business"]
    P1 --> B1["📋 Board: Overview"]
    P1 --> B2["📋 Board: Members"]
    P1 --> B3["📋 Board: Revenue"]
    B2 --> W1["🧩 Widget: Members table"]
    B2 --> W2["🧩 Widget: Membership mix chart"]
    W1 --> R1["📝 Row: Jane, Monthly unlimited"]
    W1 --> R2["📝 Row: Sam, 10-class pack"]
```

- A **portal** is everything about one business.
- A **board** is one page of that portal.
- A **widget** is one card on a board: a table, a schedule, a number, or a chart.
- A **row** is one line of information you type into a table, or one class or appointment on a schedule.

## 3. Templates are photocopies
Every new portal starts from a **template** made for your kind of business. There's no blank portal: the template decides what the portal can hold. The template is **photocopied** into your portal. After that the copy is yours: change anything you like, and the original stays the same.

The template also decides what each table and schedule keeps track of: a member's name and membership, or a class's time and how many are booked. The real estate investor template tracks different things: properties, leases and rent, short-term stays, flips and expenses.

New kinds of business are being added all the time, each with its own template, look and assistants. If yours isn't here yet, come back and check again.

```mermaid
flowchart LR
    T["📄 Wellness studio template<br/>(the original)"]
    T -->|"photocopy"| Mine["📁 Your portal<br/>boards and widgets ready to fill in"]
    T -->|"photocopy"| Theirs["📁 Someone else's portal"]
    Mine -->|"you edit"| Edited["✏️ Your changes<br/>only affect your copy"]
```

## 4. Tables and schedules feed the charts
You only type information into **tables** and **schedules**. The numbers and charts read from them and redraw themselves, so you never update a chart by hand.

```mermaid
flowchart LR
    Type["⌨️ You add a member<br/>to the Members table"] --> Table["📝 Members table"]
    Table --> Pie["🥧 Membership mix chart<br/>updates by itself"]
    Table --> Number["🔢 Active members<br/>updates by itself"]
    Book["📅 You add a class<br/>to the schedule"] --> Sched["📅 Schedule"]
    Sched --> Trend["📊 Average attendance chart<br/>updates by itself"]
```

Tables show values the way people read them: money as `$1,200.00`, big numbers as `1,200`, dates as `Nov 2, 2026`, and times on a schedule as `1:30 PM`. A name too long for its column ends in "…", and hovering shows all of it. Big tables show 25 rows at a time, newest first, with page buttons underneath, like the pages of a ledger; gray placeholder bars hold the spot while rows load. Behind the scenes the plain numbers are kept, so the charts can still add them up.

Numbers that already live in a spreadsheet don't have to be typed again: copy the cells, header row included, and paste them into a table. If the sheet's headers say "Property Name" where the table says "Name", Claude can match them up, the way a new bookkeeper would read your old ledger's column titles. You check its matches and a preview of the first rows before anything is added.

## 5. An assistant on every board
Each board has a helper you can ask about its numbers. In the wellness studio they're the spa's staff, each with their own name, face and personality, and they know each other. A real estate portal can wear one of two looks, Blueprint (a modern firm, the default) or Arizona (the Wild West), and each look brings its own crew.

```mermaid
flowchart LR
    Q["❓ You ask:<br/>How's spa revenue this month?"] --> Who["🧑‍💼 The board's assistant<br/>(on Revenue: Holt 6, the accountant)"]
    Who --> Reads["📊 Reads this board's<br/>tables, numbers and charts"]
    Reads --> AI["🤖 Claude writes the answer<br/>in Holt's blunt voice"]
    AI --> You["💬 The answer appears<br/>word by word"]
```

- **Mira 6** runs the spa and sees the big picture.
- **Daisy 3** at the front desk knows the schedule.
- **Willow 4**, the yoga instructor, knows the members.
- **Holt 6**, the accountant, knows the money. "The numbers don't lie."

Before you ask anything, the assistant says hello in their own voice and suggests a few questions you could ask. Those lines are written ahead of time, like a script, so showing them costs nothing; only a question you actually send goes to the AI.

Each assistant remembers your conversation on its board, even after you leave and come back, so you can ask a follow-up without repeating yourself. A "New conversation" button wipes the slate clean.

Every question costs a little money, so there are a few house rules, like a buffet that's all-you-can-eat but not all-day: a question can be up to 2,000 characters, you can ask five a minute and 30 a day, and the assistant is handed each chart's and stat's numbers already added up, like a manager reading the summary sheet instead of every receipt. It looks at individual rows only when a question is about them (and says so when a very big table means it saw only the newest ones).

### A guide at the door
Outside your portals, in the app's own sunlit look, there's one more helper: the **Portal Boards Assistant**. She's like the guide at a museum's front desk: she knows every hall and how everything works, but she doesn't have the keys to anyone's rooms. What she knows comes from these how-it-works pages, so when the pages are updated, so is she.

```mermaid
flowchart LR
    Visitor["🧑 Anyone, even<br/>without an account"] --> GK["💁 Portal Boards Assistant"]
    Book["📖 These how-it-works pages"] --> GK
    GK --> Answer["💬 How portal-boards works"]
    GK -. "a board's numbers" .-> Keeper["🧑‍💼 That board's own assistant"]
```

- She can't see your portals or change anything, and she only talks about portal-boards.
- Anyone can ask her from the home page, with no account.
- Nothing she says is saved: it's a chat at the door, not a file in the cabinet.

### An assistant that helps out
Ask it to add a chart or a row, or to book two people into a class, and it changes the board for you. It can only do what you could do by hand: it picks charts from the same ready-made list you see in **Add widget**, and it can rename, move or remove widgets. It can't invent a new chart or change what a table keeps track of: those come from the template, which we design for each kind of business.

```mermaid
flowchart LR
    Ask["💬 You: book Ana into<br/>Thursday's yoga"] --> Look["👀 Looks at the schedule"]
    Look --> Do["✍️ Adds the booking<br/>(checks it isn't full)"]
    Do --> Refresh["🔄 The board updates"]
    Do --> Log["📝 Writes down what it did,<br/>shown as badges under the answer"]
```

- Each staff member sticks to their own job: Mira 6 at the spa and the investor's Overview assistant (the Architect, or Wyatt) can add, rename, move and remove widgets, while the others only add and change rows.
- It checks its work like a careful clerk: it won't book a class past capacity, or put words where a number goes.
- It remembers what it did, so a later question like "did you rename that chart?" gets a true answer.
- There's a limit on how many steps one question can take, so a runaway request can't run up the bill.
- Every change it makes is written down, so after an answer that changed the board, one click on **Undo** puts back everything it did, even a table it removed, with its rows and charts.

## 6. Try it without an account
Anyone can open a demo, made just for them: a spa already full of members, classes and sales, or a real estate business with rentals, short-term stays and flips. Each has its own link, so you can send someone straight to the one they'd care about. It's like a show home you're allowed to rearrange.

The **home page** is the shop window, drawn in portal-boards' own look: warm white, tan and plant green, like a sunlit room with an arched doorway. It shows the two businesses side by side, a question each one's assistant has answered, and a look at each business's Overview board with today's numbers, drawn by the same parts as the real boards. Looking around makes nothing: only pressing **Try this demo** makes a guest pass. Anyone already logged in skips the shop window and goes straight to their own portal.

```mermaid
flowchart LR
    Click["🎟️ Try this demo"] --> Guest["🪪 A guest pass<br/>no account needed"]
    Guest --> Studio["🏢 Your own sample business<br/>nobody else sees it"]
    Studio --> Timer["⏳ Gone after 24 hours"]
    Studio --> Keep["🔑 Log in before then<br/>and it's yours to keep"]
```

- Every visitor gets their own copy, so one person's changes never show up for another.
- A banner says how many hours are left.
- Trying the other business adds it to the same guest pass, so both sit side by side on the same 24 hours. Trying one you already have opens yours again.
- The demo can't delete portals, dashboards or widgets, so the business stays whole while you look around.
- Each guest pass gets the same daily number of assistant questions as an account, so the demo can't run up the AI bill.
- Logging in from the demo keeps the portal, changes and all. New here? The guest pass becomes your account. Already have one? It joins your other portals.
- Right after that, you're asked whether to keep exploring the sample or start fresh. Starting fresh is like being handed the keys to an empty office laid out the same way: same boards, empty tables. The show home stays in your list.

**Starting with your own numbers.** The home page's other door, **Try it free with your own numbers**, goes to log-in, which also makes new accounts (it's free during the beta). A new account is asked one thing, what kind of business it is, and gets that business's boards with empty tables. Its first board shows a short to-do card, three tables to fill in first, such as a landlord's properties, this month's rent and this month's expenses. Each step opens that table's paste window, or hands you a blank spreadsheet with the right column names to fill in. If you're not sure how, **Help me with this** opens the assistant and asks it for you. Each step gets a check once its table has a row, and the card leaves once they're all done.
