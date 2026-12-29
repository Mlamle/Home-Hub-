# Home Hub: Design System

Status: draft 1 · Source: the Meghan OS design system (Nov 2026) and Meghan's standing dashboard rules · Last updated: 2026-12-29

The single source for colors, type, spacing and radius is [`design/tokens.json`](../design/tokens.json). Code reads tokens from that file, generated into CSS variables. Never hard-code a color, size or font in a component.

## 1. Principles

1. **Five seconds from looking to knowing.** Every screen states its takeaway first.
2. **Calm by default, loud only on purpose.** Rose-tinted neutrals and one accent carry the page. Status color appears only when something needs her.
3. **Work and life look different.** Accent (berry) is work: calls, pipeline, money. Life (mauve) is life: routines, fun, reflection.
4. **Every card is built the same way.** Same header, same close button, same spacing. A new card is new content, never a new layout.
5. **Phone first.** Designed at 390px wide, then widened.

## 2. Color

All values are in `tokens.json`, with light and dark versions.

| Role | Tokens | Use |
|---|---|---|
| Ground | `bg`, `surface` | Page behind, cards on top. Rows inside a card use `bg`. |
| Text | `ink`, `muted` | `ink` for anything she must read; `muted` for labels, times, axes. |
| Edges | `line`, `track` | Hairline borders and dividers; empty bars and skeletons. |
| Work | `accent`, `accent-soft` | Primary button, focus ring, links, calls, "now". |
| Life | `life`, `life-soft` | Personal events, routines, fun, reflection. |
| Header | `dawn-1` → `dawn-2` | The sunrise gradient. Header and weekly-reset banner only. |
| Status | `good`, `warn`, `bad`, plus `-soft` | On track / at risk / failing: strong text on its soft fill. |

Rules:
- One filled accent button per card. Everything else is an outline button.
- Never color alone. Every status carries a word and an icon.
- Every text pair clears 4.5:1 contrast in both themes. `line` is decorative and is never the only edge of a control.
- Dark mode follows the system setting, with a manual override.

### Seasonal accents (Home Hub only)

The accent and life colors change with the season; every role stays the same.

| Season | Months | Accent light / dark | Life light / dark |
|---|---|---|---|
| Winter | Dec–Feb | `#2B6A70` / `#7FC2C6` | `#9A3A63` / `#E794B7` |
| Spring | Mar–May | `#B03C6E` / `#EC90B6` | `#6E62A8` / `#B6ABE6` |
| Summer | Jun–Aug | `#B9502C` / `#F2A07C` | `#2D7380` / `#7FC6D0` |
| Fall | Sep–Nov | `#8E3456` / `#E58FB0` | `#7A4E7E` / `#C9A3CC` |

## 3. Type

| Family | Token | Used for |
|---|---|---|
| Fredoka | `display` | Greeting, card titles, the big KPI number, quotes |
| Atkinson Hyperlegible | `body` | All reading text |
| JetBrains Mono | `mono` | Times, dates, money (tabular numerals) |

Self-host the three fonts in the app (no third-party font requests). The scale is in `tokens.json`: `greeting` 38px (28px on phones), `kpi-number` 40px, `card-title` 22px, `subhead` 16px, `lead` 18px, `body` 16px, `small` 14px, `band-label` 13px uppercase, `pill` 13px, `data` 13px mono.

Body text is 16px. Nothing meant to be read in full goes below 14px.

## 4. Space, grid and shape

- **8px unit.** Row gaps `space-1` (8), items in a card `space-1-5` (12), cards in a row `space-2` (16), card padding `space-2-5` (20), header padding `space-3` (24), between bands `space-4` (32).
- **12-column grid**, 1120px max width, 16px side gutter on phones. Cards go full width under 560px.
- **Radius:** cards 20px, header 24px, rows and inputs 12px, inner boxes 16px, buttons and pills fully round.
- **Borders, not shadows.** A 1px `line` border defines a card. The only shadow is on the selected segment of a toggle.
- **Tap targets** are at least 44px tall.

## 5. Page layout

Top to bottom, most important first:

1. **Header**: sunrise gradient, date, theme pill, season tag, greeting, one-line headline, brain-dump box.
2. **Nav chips**: one per band, sticky, in page order.
3. **Bands**: Today, Resets, Learning, Review, Money, Tasks, For you, Reading, Building.
4. **Launchpad**: folded at the bottom.
5. **Footer**: when the data last refreshed and what sends only after approval.

Every band has exactly one `band-label` heading (13px, bold, uppercase, `muted`, one optional emoji). No band uses a bigger or bolder heading style.

## 6. The card header (required on every card)

This replaces the current Hub's mix of header styles and close buttons.

```
[emoji] Card title   [optional pill or toggle]            [action] [×]
Optional one-line takeaway in small, muted text
```

- One row, using flexbox. The title group grows and the right group never wraps under it.
- The × close button is always the last item, top right: a 32px circle, `line` border, aria-label "Close [card title] for today". The tap area is 44px.
- At most one secondary action (for example ↻ Refresh) sits just left of the ×.
- On phones under 400px, the pill or toggle wraps to a second line under the title. The × stays on the first line.
- A closed card folds to its header row only and reopens the next morning.

## 7. Components

Each component lives in its own file in `src/components/`, with a preview story and tests.

| Component | What it is | Key rules |
|---|---|---|
| `Card` | `surface` panel, 1px border, 20px radius | Uses `CardHeader`. Height fits its content: no stretching to match neighbors |
| `CardHeader` | Section 6 | Required on every card |
| `BandLabel` | Uppercase band heading | One per band |
| `NavChips` | Sticky jump links | One chip per band, page order |
| `SunriseHeader` | The hero | One per page |
| `Button` | Pill button | Primary is filled accent, one per card; secondary is outline. Labels are verbs ("Sort it", "Refresh now") |
| `StatusPill` | Word, icon, tinted fill | Variants: good, warn, bad, info, life. The word is required |
| `KpiCard` | One decision metric | Label and status, big number, change vs last period, target bar, source line |
| `ChecklistRow` | Tickable row | 22px box, whole row is the tap target, ticks saved for her |
| `Timeline` | Day and week view | Calls in accent, life events in life color, suggested blocks dashed, a "now" line |
| `EmptyState`, `Skeleton`, `ErrorNote` | The three states | See section 9 |

## 8. Dashboards and metrics

- Every metric maps to a decision. No decision, no metric.
- KPI rows hold 3–5 cards, most important on the left.
- Charts: line for trends, horizontal bars for comparisons, one big number for "right now", and pie only for shares (3–4 slices, never over time).
- Label data directly. If she has to hover to understand it, it fails.
- Every number shows its source and last refresh.

## 9. States

- **Loading:** skeleton blocks in `track` shaped like the final card, with labels ("Loading today's calls…"). Pulse turns off with reduced motion.
- **Empty:** say what will appear and when ("Your events land here each morning").
- **Error:** a `warn-soft` note in plain words plus a retry button. Never "Something went wrong."
- **Stale:** if data is older than its refresh window, show "Last updated [time]" in `warn`.

## 10. Writing

- Plain, warm, direct, second person, short sentences.
- Headlines state the takeaway ("Three calls and a clear afternoon"), not the topic ("Schedule").
- Money on headlines in short form: `$5K`, `$15K`.
- No exclamation-mark hype.

## 11. Icons

Line icons, 18px, 2px stroke, round caps, `currentColor`. One emoji may mark a band or card heading. Emoji never stand in for a status icon.

## 12. Accessibility

- 4.5:1 text contrast and 3:1 for large text and UI parts, in both themes.
- Full keyboard use with a visible 2px accent focus ring.
- Readable at 200% zoom without breaking.
- ARIA labels on every icon-only button.
- Respects reduced motion.

## 13. Done means

- Passes the 5-second test on phone and desktop.
- Uses only tokens, with no hard-coded values.
- Every card uses `Card` and `CardHeader`.
- Loading, empty and error states are built for every card.
