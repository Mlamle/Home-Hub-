# Home Hub: Code Style

Status: draft 1 · Last updated: 2026-12-29

## 1. Language and tooling

- TypeScript everywhere, `strict: true`. No `any` without a comment saying why.
- Prettier for formatting and ESLint (Next.js and TypeScript rules) for linting. CI fails on lint errors.
- Node LTS, pnpm.

## 2. Structure

```
src/
  app/            routes and pages (thin: fetch data, render modules)
  modules/<name>/ one folder per PRD section: schema.ts, api.ts, Card.tsx, tests
  components/     shared UI from the design system (Card, CardHeader, Button…)
  contracts/      Zod schemas shared by API, page and connector
  lib/            small helpers (dates, auth, tokens)
db/migrations/    Drizzle migrations
design/tokens.json
docs/
```

- One module per section. A module never imports from another module's internals; shared code moves to `components/` or `lib/`.
- One component per file. Files under about 200 lines; split when bigger.

## 3. Naming

- Files and folders: `kebab-case` (except React components: `PascalCase.tsx`).
- Variables and functions: `camelCase`. Types and components: `PascalCase`. Database tables and columns: `snake_case`.
- Names say what something is in plain words (`dailyBrief`, not `db2` or `hubT`).

## 4. Components and styling

- Build every card from `Card` and `CardHeader`. No one-off card layouts.
- Styles use CSS variables from `design/tokens.json`. No hard-coded colors, font sizes or spacing.
- No inline styles except for values computed at runtime (for example a progress width).
- Every interactive element is a real `button` or `a`, keyboard reachable, with an accessible name.

## 5. Data

- Every API input and output goes through a Zod schema in `contracts/`.
- Server components fetch; client components only for interactivity.
- Dates: use the helpers in `lib/dates.ts` (America/Denver). Never `new Date()` math scattered in components.
- Handle loading, empty and error states in every card.

## 6. Comments and docs

- Comment why, not what.
- When a module's behavior changes, update its section in `docs/PRD.md` in the same pull request.

## 7. Git

- Branch per change: `feat/today-timeline`, `fix/card-header-wrap`.
- Small pull requests, one module or one concern each.
- Commit messages in the imperative ("Add review queue card").
- `main` is always deployable; merge only with CI green.
