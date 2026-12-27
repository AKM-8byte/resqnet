# Contributing to RESQNET

Thanks for helping. Bug reports, tests, documentation, accessibility fixes and code are all welcome.
New here? Start with an issue labelled
[`good first issue`](https://github.com/contacttriogridd/resqnet/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22).

## Before you start

- Comment on the issue you want so two people don't do the same work.
- For anything larger than a small fix, open an issue first and describe your idea.

## Setup

You need Node.js 20.19+ and npm 10+.

```bash
git clone https://github.com/<your-username>/resqnet && cd resqnet
npm install
```

That is enough to work on `shared/` and the frontend unit tests. To run the whole app or the backend
tests you also need PostgreSQL and a `.env` file: follow
[Getting started](README.md#getting-started) in the README.

> The backend tests **wipe** the database in `TEST_DATABASE_URL`. Never point it at data you want to keep.

## Where things live

| Folder | What it holds |
|---|---|
| `shared/` | Types, validation schemas, priority rules and helpers used by both sides |
| `backend/` | Express API, services, integration tests |
| `frontend/` | The React PWA, service worker and sync engine |
| `prisma/` | Database schema and migrations |
| `docs/` | Architecture, database and API reference |

## Checks to run

| You changed | Run |
|---|---|
| `shared/` | `npm test -w @resqnet/shared`, and rebuild with `npm run build:shared` |
| `frontend/` | `npm test -w @resqnet/frontend` |
| `backend/` | `npm test -w @resqnet/backend` (needs PostgreSQL) |
| Offline or sync behaviour | `npm run test:e2e` (needs PostgreSQL and Playwright's Chromium) |
| Any TypeScript | `npm run typecheck` |

Add a test when you fix a bug or change behaviour.

## Rules this project depends on

People may use this app in an emergency, so please keep these true:

1. **Save on the device first.** A help request must never be lost because the network failed.
2. **Be honest about data.** Show how old offline data is, and never suggest a request was delivered when it wasn't.
3. **Collect as little as possible.** Family details stay on the device. Volunteers see an approximate location until they accept a task.
4. **Keep it usable by everyone.** Large touch targets, keyboard access, and no status shown by colour alone.
5. **Cite safety advice.** Changes to guides or emergency numbers need an official source, such as NDMA, linked in the pull request.

## Pull requests

1. Fork the repo and create a branch, for example `fix/distance-rounding`.
2. Keep each pull request to one change.
3. Say what changed and why, how you tested it, and link the issue (`Closes #12`).
4. Add a screenshot for visual changes.

You're responsible for the code you submit, including code written with AI tools: understand it and test it first.

## Security problems

Don't post details of a vulnerability, or anyone's personal data, in a public issue. Open an issue that
only asks for a private way to report it, and a maintainer will reply.

## Licence

By contributing, you agree that your contribution is licensed under the [MIT License](LICENSE).
