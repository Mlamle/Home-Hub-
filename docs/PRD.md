# Home Hub: Product Requirements

Status: draft 1 · Owner: Meghan · Last updated: 2026-12-29

## 1. What it is

Home Hub is the front page of Meghan OS: one place that shows what today and this week need, filled in automatically every morning by Claude skills and scheduled tasks. It replaces the current single-file Home Hub artifact, which grew feature by feature and now has no shared structure underneath.

**Primary user:** Meghan. She checks it on her phone between calls and on her laptop at her desk. She reads fast and a lot.

**Later user:** people who install the Meghan OS starter kit. Their version contains the core, the life systems and the mind layer, but no work or sales features.

## 2. The problem

The current Hub is one 210 KB HTML page:

- Every card was added on its own, so layout, headers and close buttons are inconsistent.
- Data is spread across 13 database collections. One of them, an action log, holds about 97% of all records.
- Skills and scheduled tasks each write to the page in their own way. There is no single data contract.
- Some database writes fail in the real viewer and needed workarounds.
- Each fix adds another patch.

## 3. Product principles

These apply to every feature, in priority order.

1. **It updates itself or it doesn't ship.** Nothing asks Meghan to type in numbers to keep it current. Every number says where it came from and when it last refreshed.
2. **Approve before anything leaves.** The app proposes. It never sends a message, buys, books, or changes another system without an explicit yes.
3. **Clarity over cleverness.** Every metric answers "what will I do differently because of this?" If nothing, it goes. Summary first, detail on demand.
4. **Calm by default, loud only on purpose.** Bright status color appears only when something needs her.
5. **Work and life look different.** Work items and life items are visibly separate (see the design system).
6. **Less is the default.** Before adding a section, check it can't be folded into an existing one.

## 4. Success measures

| Measure | Target |
|---|---|
| 5-second test: purpose and the most important item obvious at a glance | Passes on phone and desktop |
| Manual upkeep Meghan does to keep data current | Zero |
| Morning data ready | By 6:00 am Mountain time every day |
| Cards showing broken, stale or loading-forever states | None for 2 weeks running |
| Time to change or add a card | One file per card, under an hour |
| Sections nobody opens for 30 days | Flagged by the monthly review for cut or merge |

## 5. Sections

Each section is a module with its own data, its own card component and its own tests. "Source" is the system that fills it; "Actions" is what Meghan can do there.

### 5.1 Header (always on top)
- **Shows:** date, today's theme pill (for example "Pipeline day"), the season tag, greeting, a one-line headline for the day, and the brain-dump capture box.
- **Source:** morning refresh.
- **Actions:** type a brain dump and tap **Sort it**. Claude files each line into the right list (Sorted inbox, Life tasks, Reading and so on).

### 5.2 Today
- **At a glance:** a day and week timeline of calls, events and suggested work blocks, with call intel for each call. Source: Google Calendar and Calendly through the morning refresh.
- **Wellness phase card (optional module):** current phase with one line of guidance. Source: the wellness log. Action: mark the phase start.

### 5.3 Daily resets
- **Shows:** Morning, Midday and End of day checklists, plus the weekend version on days off. Only the current block opens by default.
- **Actions:** tick items (they clear each morning), add an item to a block, skip a block, dismiss a block when it's done, and flag an item to send to ClickUp.

### 5.4 Learning
- **Math refresher:** today's lesson and the current unit. Source: the study plan. Khan Academy and IXL track progress themselves.
- **Courses:** courses with a +1 per finished lesson.

### 5.5 Review queue
- **Shows:** Gmail drafts waiting for approval, debrief questions, anything broken in the system.
- **Actions:** ✓ sends a draft only after a confirm step. − clears an item without changing anything else.

### 5.6 Weekly reset (Sundays and days off)
- **Shows:** plan the week, how last week went, the reset routine, heads-up items, appointments, car maintenance, workouts, meal prep, restocks, decisions waiting, and one goal per area.
- **Source:** the weekly-reset skill.
- **Actions:** answer quick questions, pick one goal per area, update the workout schedule, and add restocks.

### 5.7 Money
- **Shows:** cash collected and spending against budget by category (top 5).
- **Source:** Copilot through the morning refresh. Read-only, never moves money.

### 5.8 Tasks
- **Luxury Beauty:** the setter's task list and leads needing action. Source: the Luxuri app connector.
- **Life tasks:** now and this week. Source: ClickUp.
- **Sorted inbox:** brain-dump items waiting to be handled, with their ClickUp status.

### 5.9 For you
- **Anti-brain-rot stack:** a few good things to do today, matched to energy, each with ✓ done and ✗ skip, plus "suggest a new one."

### 5.10 Reading, listening and news
- **Reading and inspo:** what she's reading, a next pick, a quote. Books read outside Kindle can be added and marked finished; this syncs to Reading HQ.
- **News in a minute:** six headlines (two world, two industry, two local).
- **Listen and watch:** one interview, one podcast and one YouTube pick, a "Completed" button, and quick buttons for favorite creators.

### 5.11 Building your system
- **Six-month build:** the current month, its gate, and this month's checklist from the roadmap doc.
- **OS playbook:** the setup checklist.

### 5.12 Launchpad
- Links to every other Meghan OS artifact and doc, grouped by area. Folded at the bottom.

### 5.13 Planned (not in the current Hub)
- **Receipts:** wins collected automatically from what the system already sees (books finished, lessons done, bookings, debt paid down), plus one "add a win" box.
- **Returns and RSVPs:** return-by dates and invite reply-by dates found in Gmail, with drafted replies for approval.
- **Quarterly reset:** a 90-day look back and three milestones forward.

## 6. Navigation

- Sticky chips at the top jump to each band: Today, Resets, Learning, Review, Money, Tasks, For you, Reading, Building, Launchpad. One chip per band, always in the same order as the page.
- Any card can be closed for the day with a × at the far right of its header. Closed cards fold to their header and reopen the next morning.
- Weekly reset shows on Sundays and days off in place of the daily layout.

## 7. Connections

| System | Used for | Direction |
|---|---|---|
| Google Calendar, Calendly | Timeline, call intel | Read |
| Gmail | Review-queue drafts; later returns and RSVPs | Read; send only after confirm |
| ClickUp | Life tasks, routine adds, inbox items | Read and write (task creation after approval) |
| Copilot | Spending vs budget | Read |
| Luxuri app | Luxury Beauty tasks and leads | Read |
| Instacart | Meal-prep cart and restocks | Build a cart only; never check out |
| Readwise, Reading HQ | Reading card, books-elsewhere sync | Read and write |
| Claude skills and scheduled tasks | Morning refresh, weekly reset, brain-dump sort, suggestions | Write the day's and week's data |

The app gets its own API and connector, so every skill reads and writes one place through one contract (see `ARCHITECTURE.md`).

## 8. What it won't do

- Send, buy, book, pay or move money without an explicit yes in the app or in chat.
- Text clients, or send test messages to anyone.
- Ask Meghan to keep any number current by hand.
- Show work or sales features in the starter-kit build.
- Store passwords, account numbers or government ID numbers anywhere.

## 9. Priorities

| Must have (v1) | Should have (v1.1) | Later |
|---|---|---|
| Header and brain dump | Weekly reset | Receipts |
| Today timeline | Learning (math, courses) | Returns and RSVPs |
| Daily resets | Reading, listening and news | Quarterly reset |
| Review queue | For you | Starter-kit build |
| Tasks (Luxury Beauty, Life, Inbox) | Building | Wellness phase card |
| Money | Launchpad | |

## 10. Open questions

1. Should the repo be private? It's public today, and the app will handle personal data (see `SECURITY.md`).
2. Where will the app be hosted? Vercel is connected and is the working assumption.
3. Should the Home Hub artifact stay live in read-only mode during the move, or be switched off once v1 ships?
4. The action log (`queueActs`, about 9,200 records): keep 90 days and archive the rest?
5. Which sections stay out of the starter kit beyond work and sales (for example the wellness card)?
