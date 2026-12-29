# Home Hub: Architecture and Data Model

Status: draft 1 · Last updated: 2026-12-29

## 1. Shape

```
Claude skills and scheduled tasks ──► Home Hub API (+ MCP connector) ──► Postgres
                                            ▲
Meghan (phone / laptop) ──► Home Hub web app ┘
```

- **One app, one database, one contract.** Skills never write to the page. They call the API, and the page reads the same API.
- **Read-heavy, write-light.** The morning refresh writes once a day; Meghan's taps write small records.

## 2. Stack (working assumption; confirm before Phase 1)

| Layer | Choice | Why |
|---|---|---|
| App | Next.js (App Router) + TypeScript | One codebase for pages and API; first-class on Vercel |
| Hosting | Vercel | Already connected; preview deploy for every branch |
| Database | Postgres (Neon via Vercel) | Real tables and constraints instead of loose documents |
| Data access | Drizzle ORM + migrations in `db/migrations/` | Typed queries; migrations are reviewable |
| Validation | Zod schemas in `src/contracts/` | One schema per record, shared by the API, the page and the connector |
| Auth (app) | Sign in with Google, allow-list of one email | Single user; no passwords stored |
| Auth (Claude) | A scoped API token per connector, kept in Vercel env vars | Skills can write the day's data but can't delete or read secrets |
| Styling | CSS variables generated from `design/tokens.json` | The design system can't drift |
| Connector | MCP server at `/api/mcp` exposing the same operations | Claude reads and writes the app like the Luxuri connector |

## 3. Modules

Each section of the PRD is a module under `src/modules/<name>/` with its own:
- `schema.ts` (Zod contract and the database table)
- `api.ts` (route handlers)
- `Card.tsx` (UI, built from `Card` and `CardHeader`)
- `*.test.ts`

Modules: `header`, `today`, `resets`, `learning`, `review`, `weekly`, `money`, `tasks`, `inbox`, `foryou`, `reading`, `building`, `launchpad`, and later `receipts`, `returns`, `quarterly`.

## 4. Data model

Old collection → new table. Names are draft.

| Table | Holds | Written by | Old collection |
|---|---|---|---|
| `daily_brief` | One row per date: headline, theme, schedule, calls, money, news, listen, reading, stack, quote, tasks snapshot | Morning refresh | `hub/today` |
| `weekly_brief` | One row per week: plan, review, routine, heads-up, appointments, car, workouts, meals, restocks, decisions | Weekly reset | `hub/week` |
| `build_status` | Current month, gate, roadmap and playbook checklists | Morning refresh | `hub/build` |
| `wellness_phase` | Phase start and length | App (tap) or the wellness log | `hub` (wellness doc) |
| `check_state` | Tick state per item per date (resets, stack, blocks) | App | `checks` |
| `routine_item` | Items added to reset blocks, with a ClickUp flag | App | `routineAdds` |
| `inbox_item` | Sorted brain-dump items, their list and ClickUp status | Brain-dump sort | `inbox` |
| `review_item` | Review-queue items: drafts, questions, broken things | Morning refresh | (inside `hub/today`) |
| `review_action` | ✓ / − decisions on review items, kept 90 days | App | `queueActs` (≈9,200 rows) |
| `review_answer` | Answers to weekly quick questions | App | `reviewAnswers` |
| `week_pick` | One goal per area | App | `weekPick` |
| `schedule_note` | "Schedule changed" notes for workouts | App | `scheduleNotes` |
| `block_pick` | Chosen suggested work blocks | App | `blockPicks` |
| `restock_add` | Manual restock additions | App | `restockAdds` |
| `course` | Courses and lesson counts | App | `courses` |
| `reading_elsewhere` | Books read outside Kindle, with status | App; synced to Reading HQ | `readingElsewhere` |
| `listen_pick` | Extra listen and watch picks | App | `listenMore` |

Rules:
- Every row has `id`, `created_at`, `updated_at`, and `source` ("app", "morning-refresh", a skill name).
- Dates are stored as `date` in America/Denver, timestamps as UTC.
- Writes are upserts keyed on natural keys (date, item id), so a re-run of a scheduled task never duplicates.
- Deletes are soft (`deleted_at`). This avoids the "can't overwrite or delete" failures of the old Hub.

## 5. API contract

- `GET /api/day/:date`: everything the page needs for one day in one call.
- `GET /api/week/:weekOf`
- `PUT /api/brief/daily/:date`, `PUT /api/brief/weekly/:weekOf`: skills only (token scope `brief:write`).
- `POST /api/checks`, `POST /api/inbox`, `POST /api/review/:id/action` and so on: the app, signed in.
- All bodies are validated with the Zod contract. A bad payload returns 422 with the field that failed.

## 6. Integrations

External systems (Gmail, Calendar, ClickUp, Copilot, Luxuri, Instacart, Readwise) are not called by the app. Claude skills call them and write results to the API. This keeps secrets for those systems out of the app entirely.

The one exception is actions Meghan approves in the app (for example ✓ send a draft). The app records the approval, and the next skill run carries it out.

## 7. Migration of existing data

A one-time script in `scripts/import-artifact-backup.ts` reads the backup (`data/*.jsonl`, kept outside the repo) and loads it into the new tables. `review_action` keeps the last 90 days and archives the rest to a file.
