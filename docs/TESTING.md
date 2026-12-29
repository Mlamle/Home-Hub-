# Home Hub: Testing

Status: draft 1 · Last updated: 2026-12-29

## 1. What has to be true before anything merges

- Lint, type check and unit tests pass in CI.
- New or changed cards have their loading, empty and error states tested.
- No real personal data in any test or fixture.

## 2. Layers

| Layer | Tool | What it covers |
|---|---|---|
| Unit | Vitest | Contracts (Zod schemas accept good data, reject bad), date helpers, small logic like "which reset block is current" |
| API | Vitest + a test Postgres | Each route: auth required, validation (422 on bad input), upserts don't duplicate, soft deletes |
| Component | Vitest + Testing Library | Each card renders its three states; the × closes it; buttons have accessible names |
| End to end | Playwright | Phone (390px) and desktop (1280px): sign in, see today, tick a reset item, sort a brain dump, approve a review item with the confirm step |
| Visual | Playwright screenshots | The full page at both widths, light and dark, compared to approved snapshots |
| Accessibility | axe in Playwright | No serious or critical violations |

## 3. Fixtures

- `tests/fixtures/` holds made-up daily and weekly briefs that match the contracts. One "busy day", one "empty day", one "error" set.
- Fixtures are generated from the Zod schemas so they can't drift from the contract.

## 4. Contract tests for skills

- Each skill that writes to the app has a sample payload in `tests/contracts/<skill>.json`.
- CI checks every sample against the current schema, so a schema change that would break a skill fails before it ships.

## 5. Checks that guard the old Hub's problems

- No card's header wraps the × onto its own line at 390px.
- No card is taller than its content (no stretched empty space).
- Every band has exactly one band label and one nav chip.
- A re-run of the morning refresh with the same payload changes nothing.

## 6. Before a release

- Preview deploy checked on a phone.
- The morning refresh run against the preview with real skills, then reviewed.
- 5-second test on the new screen.
