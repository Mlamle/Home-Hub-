# Home Hub: Build Roadmap

Status: draft 1 · Last updated: 2026-12-29

The app is built in sections. Each phase ends with something Meghan can use, and each has a gate that must pass before the next phase starts. The old Home Hub artifact stays live until Phase 4's gate passes.

## At a glance

| Phase | What ships | Gate to move on |
|---|---|---|
| 0. Foundation docs | The 8 docs, the design tokens, the data backup | Meghan approves the PRD, design system and mockups |
| 1. Skeleton | Repo, stack, sign-in, database, design tokens, `Card` and `CardHeader`, empty page on Vercel | Sign in on phone; empty page passes accessibility and visual checks |
| 2. Data backbone | API, contracts, connector (MCP), data import from the backup | A test skill writes a daily brief through the connector and reads it back; old data imported |
| 3. Daily core (v1) | Header and brain dump, Today timeline, Daily resets, Review queue, Tasks, Money | The morning refresh fills it for 7 days straight with no broken cards and no manual fixes |
| 4. Switch over | Point every skill and scheduled task at the app; old artifact goes read-only | 14 days of daily use with zero manual upkeep; nothing left that only the old Hub does |
| 5. Rest of the week (v1.1) | Weekly reset, Learning, Reading/listening/news, For you, Building, Launchpad | Everything from the old Hub works in the app |
| 6. New sections | Receipts, Returns and RSVPs, Quarterly reset | Each one runs for a month and earns its place in the monthly review |
| 7. Starter kit | A build without work, sales and health modules, with setup docs | Someone other than Meghan installs it from the docs alone |

## Phase details

### Phase 0: Foundation docs
- [x] Back up the old Hub's page and data (kept outside the repo)
- [x] PRD, design system, architecture, security, code style, testing, roadmap, agent instructions
- [ ] Mockups: phone and desktop, light and dark
- [ ] Decide: make the repo private; confirm the stack

### Phase 1: Skeleton
- [ ] Next.js + TypeScript app, pnpm, lint, format, CI
- [ ] Vercel project with protected previews
- [ ] Google sign-in with an allow-list
- [ ] Tokens to CSS variables; self-hosted fonts
- [ ] `Card`, `CardHeader`, `BandLabel`, `NavChips`, `SunriseHeader`, `Button`, `StatusPill`, the three states
- [ ] Visual and accessibility checks in CI

### Phase 2: Data backbone
- [ ] Postgres and Drizzle migrations for the tables in `ARCHITECTURE.md`
- [ ] Zod contracts and API routes
- [ ] Scoped tokens and the MCP connector at `/api/mcp`
- [ ] Import script for the backup; `review_action` trimmed to 90 days
- [ ] Contract tests for each skill's payload

### Phase 3: Daily core (v1)
Build in this order, one pull request per module:
1. Header and brain dump (sort goes through the connector)
2. Today timeline and call intel
3. Daily resets (ticks, add, skip, dismiss, ClickUp flag)
4. Review queue (with the two-step send confirm)
5. Tasks: Luxury Beauty, Life tasks, Sorted inbox
6. Money: cash collected, spending vs budget

### Phase 4: Switch over
- [ ] Update the morning refresh, weekly reset and brain-dump skills to write to the app
- [ ] Update every scheduled task that wrote to the old Hub
- [ ] Old Hub artifact: banner saying it moved, read-only
- [ ] Update "How My Claude Works" and the OS playbook

### Phase 5: Rest of the week (v1.1)
- [ ] Weekly reset view (Sundays and days off)
- [ ] Learning: math refresher, courses
- [ ] Reading and inspo with the Reading HQ sync, News, Listen and watch
- [ ] For you stack
- [ ] Building: six-month build, playbook checklist
- [ ] Launchpad

### Phase 6: New sections
- [ ] Receipts (wins collected automatically)
- [ ] Returns and RSVPs (inbox facts skill)
- [ ] Quarterly reset

### Phase 7: Starter kit
- [ ] Feature flags to leave out work, sales and health modules
- [ ] Setup guide and sample data
- [ ] A test install by someone else

## Rules for the build

- One phase at a time. No new sections until the current gate passes.
- Each module ships with its three states, tests and a PRD update.
- If a phase runs more than two weeks past its gate, cut scope rather than add time.
