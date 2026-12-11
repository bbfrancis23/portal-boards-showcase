# Portal Boards

**Ready-made dashboards for small businesses, with an AI assistant on every board.**

**Live app:** https://portal-boards.vercel.app/

Portal Boards gives a business a portal of drag-and-resize boards built from tables, schedules, charts and stat widgets. Each board has its own Claude-powered assistant that answers questions about that board's numbers, streams its answer as it writes, and can change the board on request: adding rows, adding widgets from the preset list, renaming, moving or removing them, with one-click undo.

> This is a showcase repo: a pitch, live demos and the architecture docs. The source code is in a private repo. If you're reviewing my work for a role and want to see the code, ask me and I'll give you read access.

![The real estate investor's Overview board, with the Architect assistant answering a question about the portfolio](Portal%20AI%20in%20action.png)

*The real estate demo's Overview board. Its assistant, the Architect, answers "Which strategy holds the most value?" from the board's own numbers.*

## Try a demo (no account needed)

Each demo is a filled-in sample business, yours for 24 hours.

| Demo | What's in it |
|---|---|
| [Hollister Property Group](https://portal-boards.vercel.app/demo/real-estate-investor) | A real estate investor's portfolio: long-term rentals, short-term stays and flips, with rent, bookings, equity and expenses in one place |
| [Atrium Spa and Wellness](https://portal-boards.vercel.app/demo/wellness-studio) | A spa and wellness studio: classes, members, memberships and spa services, with the week's schedule and the month's revenue |

## Screenshots

![The Expenses board with charts, an editable table and the Controller assistant](Full%20Portal.png)

*The Expenses board: charts by category and by month, an editable expenses table, and the Controller assistant naming the property that costs the most in repairs.*

<img src="Home%20Page%20AI%20in%20action%202.png" alt="The Portal Boards Assistant on the home page explaining what a portal is" width="300">

*The home page's Portal Boards Assistant, answering "What's a portal?" from the app's own documentation. No account needed.*

## Highlights

- **A specialist assistant on every board.** Each one knows its own board's data. It gets each chart's and stat's totals computed on the backend, and looks up individual rows through a tool only when a question needs them.
- **An agent that edits the board.** Using tool calls, the assistant adds and edits rows, adds widgets from the same preset list a user sees, and renames, moves or removes widgets. Every change is logged, so one **Undo** puts it all back.
- **Board summaries and saved conversations.** Each board keeps its conversation, so follow-up questions work.
- **AI chat grounded in app documentation.** The home page's Portal Boards Assistant answers "how does this work?" questions from the how-it-works pages in this repo.
- **Templates and themes.** Each kind of business gets its own template, look and assistant personas.
- **Guardrails.** Per-user rate limits and daily caps on AI questions, and a cap on agent steps per question.
- **Sign in with GitHub or Google.** No passwords stored.

## Tech stack

- **Frontend:** Vite, React 19, TypeScript, Mantine, react-grid-layout, TanStack Query
- **Backend:** Python 3.12, FastAPI, SQLModel, Alembic
- **Auth:** GitHub and Google OAuth
- **Database:** SQLite locally, Turso (libSQL) in production
- **AI:** Claude API with streaming responses, board summaries and tool use
- **Hosting and CI:** Vercel, GitHub Actions

## How it works

The diagrams are the best way to see how the app is put together:

- [Developers](docs/developers.md): architecture, request lifecycle, data model, log-in, templates, widget rendering, CI and deploy, the board assistant
- [In plain words](docs/non-programmers.md): the same app explained without code
- [Users](docs/users.md): what a user can do, step by step

## About

Built by Brian Francis, front-end and full stack developer.

## License

All rights reserved. See [LICENSE](LICENSE).
