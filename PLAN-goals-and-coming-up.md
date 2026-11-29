# Plan: Goals checklists, morning tweak, “Coming up” widget (canvas v23)

Two independent parts, different files. Texts are final, paste verbatim (curly ’ as written). `{x}` = glyph syntax already used in each app.

---

## Part 1 · `goals/index.html` + two small edits in `reviews/index.html`

### 1a. Goals: same principles as the reviews
- No `s:` (grey secondary line) on any step, no `open: true` anywhere (all extras closed by default).
- New extra `reaction` in `C.extras` (format there is `[label, html]`):
  - label: `'What the reaction means'`
  - html: `<ol class="steps"><li><b>A spark</b> <span>It’s yours. Keep going.</span></li><li><b>Nothing</b> <span>Usually too small. Make it bigger.</span></li><li><b>A weight</b> <span>Usually someone else’s goal. Rewrite it as your own, or let it go. Letting go of a goal that no longer fits is a decision, not a failure.</span></li></ol>`
  - Make sure `.extra .steps` styling exists in goals (copy the `.extra .steps …` / `.steps-verdict` rules from `reviews/index.html` CSS if missing).
- `layout` extra html: right cell becomes `goal + date · why · milestones · 30 days · signature`, left cell `the day it’s real · affirmations at the bottom`.

### 1b. `new` (keep id/group/title/when/time)
```js
sections: [
  { phase: ['A', 'Picture it'], items: [
    { t: 'Fresh spread', d: 'Next free spread in your notebook. Title: the goal in a few words. Add it to the index.', extra: 'layout' },
    { t: 'Picture it done', d: 'On the left page, a few lines about the day it’s real. Where are you, what has changed? Don’t edit.' },
  ]},
  { phase: ['B', 'Commit'], items: [
    { t: 'One sentence', d: 'At the top of the right page: the goal in one concrete sentence, with a date.', key: true },
    { t: 'Why it matters', d: 'One line under it: why you want it.' },
    { t: 'Is it yours?', d: 'Say the sentence out loud. Notice the reaction: a spark, nothing, or a weight.', key: true, extra: 'reaction' },
    { t: 'Affirmations', d: 'At the bottom of the left page: two or three sentences in the present tense, as if it’s already true. You’ll write them each morning.' },
  ]},
  { phase: ['C', 'Work it back'], items: [
    { t: 'Milestones', d: 'What has to be true just before the finish, then just before that? Three to five, numbered in order.' },
    { t: 'Next 30 days', d: 'One habit you control for the next 30 days, not a result. Write it with both dates.', key: true },
    { t: 'Sign it', d: 'Date and sign the page. It’s a contract with yourself.' },
    { t: 'Monthly list', d: 'The first steps go on this month’s task list. The goal’s date goes in the future log {<}.' },
    { t: 'Today', d: 'The smallest step towards it today, as a {*} task on today’s page. Then do it.', key: true, link: ['../start/index.html', 'Do it with Start'] },
  ]},
],
```
(11 steps)

### 1c. `checkin` (keep id/group/title/time; change `when`)
- `when: 'In the monthly review, or when the 30 days are up'`
```js
sections: [
  { phase: ['A', 'Look back'], items: [
    { t: 'Reread', d: 'Open the goal’s spread and read all of it, the picture and affirmations too.' },
    { t: 'Still yours?', d: 'Say the goal out loud again. A spark, nothing, or a weight?', key: true, extra: 'reaction' },
    { t: 'Milestones', d: 'Tick off {×} the ones you’ve reached.' },
    { t: 'What moved', d: 'One line under the 30-day habit: what you did this month, not what you didn’t.' },
  ]},
  { phase: ['B', 'Look ahead'], items: [
    { t: 'Next 30 days', d: 'Keep the habit, or change what didn’t work. Write the new block with its dates.', key: true },
    { t: 'Monthly list', d: 'Put the next steps on this month’s task list. Goal changed? Update the affirmations too.' },
  ], notes: [['Reached it?', 'Write the date on the goal’s page and tick it off ({×}) in the index. Then picture the next one.']] },
],
```
(6 steps). Update `goals/README.md` if it lists steps/counts.

### 1d. `reviews/index.html`
- Morning, step `Goals`: `d: 'What can you do today to push your most important goals forward? Add it as a task.'`
- Month, the note `['Weekly review next', …]` text → `'The weekly spread is ready. Already did its look back? Finish with C. Otherwise start it from B.'`

---

## Part 2 · `index.html` (root home): “Coming up” widget

Placement: directly **under** the `a.card.feature` (Reviews), above “More tools”. Compact card, expandable.

### Markup / look (see canvas artboards Home-Upcoming-*)
- `section.up` (aria-label “Coming up reviews”): border 1px `--line`, radius `--radius`, background `--surface`, padding 12px 14px, margin-top 12px.
- **Strip** of 14 days (grid 14 cols, gap 2px): current week Monday → next week Sunday. Each day: weekday letter (10px, `--faint`), day number (13px, `--muted`, tabular), marker 7×7 below:
  - week review day: round dot `--accent`; month review day: small square `--key`; both: square split half `--accent` / half `--key`; none: empty.
  - today: background `--hover`, number bold `--text`.
  - first day of a month (not first cell): 2px left border `--key` and the month short name (10px, `--key`, 600) floating above the cell.
  - each day `aria-label` like “Sun 29 Nov (today) · week review”.
- **Bar** under the strip (border-top `--line`, padding-top 10px): left text = the next review, right a `.toggle` button (same style as reviews’ toggles: chevron + label) “Details” / “Less”, `aria-expanded`.
  - Next text: `<b>Week review</b> today` / `tomorrow` / `in N days, Sun 13 Dec`. Pill (11px, 600, border + text `--key`, radius 999) when linked: `Month ends tomorrow` / `Month ends Mon 30 Nov`; when same day: title `Month + week review` and pill `Same day`.
- **Expanded**: `ul.up-list` rows, each a link to the review (`reviews/index.html#/r/week` or `#/r/month`; check the real route format in reviews/index.html). Row grid: left 84px date column (`<b>Sun 29 Nov</b>` + `today` / `tomorrow` / `in N days`, 12–13px), middle title (15px, 550) and sub text (13px, `--muted`), right chevron. Under the list a small underlined button “Week on Sundays · Month on the last day” that opens settings.
- Expanded state remembered in localStorage.
- Must work in dark mode (use the existing tokens only) and at 360px width.

### Logic (inline `<script>`, no dependencies)
- Settings in `localStorage['home.v1']` (try/catch around every access): `{ weekday: 0..6 (default 0 = Sunday), monthDay: 'last' | 'first' (default 'last'), open: bool }`.
- Settings UI: inline in the expanded card, two `<select>`s with labels: “Week review on” (Monday…Sunday) and “Month review on” (“the last day” / “the first day”). Change → save → re-render.
- Week review dates: every occurrence of `weekday`. Month review date: last day of the month, or the 1st (of the next month) for `first`.
- Classification of a week review W (W = a week review date):
  - **same day**: a month review M == W → one combined event “Month + week review”.
  - **linked**: a month review M with W < M < W+7 → W is linked to M.
- Events listed (expanded): from today on, the next 2 week reviews and the next month review (even if further than 2 weeks), sorted, combined when same day. Max 4 rows.
- Texts (`{date}` like `Mon 30 Nov`, `{Month}` full month name, `{Next}` next month’s name, en-GB):
  - Week, normal: sub empty for all except the first one: `The usual order: set up, look back, look ahead.`
  - Week, linked: `Month ends {date or “tomorrow”/“today”}. Do A without step 2, then B. Leave C for after the monthly review.`
  - Month (linked): title `Month review`, sub `{Month} → {Next}, with your goal check-ins.` + `<ol><li>Month review, all of it</li><li>Then finish the week review: C</li></ol>`
  - Same day: title `Month + week review`, sub `{Month} → {Next}, with your goal check-ins.` + `<ol><li>Month review, all of it</li><li>Then the week review from B</li></ol>`
  - A normal week following a linked/same-day one: `Back to the usual order.`
  - `{Month}` = the month that ends (for `first`: the month before the 1st).
- When strings: `today`, `tomorrow`, `in N days`.
- Recompute on load and on `visibilitychange` (the date may change while the tab sits open).

### Root README
Add one sentence under the tools table: the home page shows the coming week and month reviews, and how they line up.

---

## Check
- `node --check` on every changed inline script.
- Part 2: run the date logic in node for today = 2026-11-29 (Sunday, weekday Sunday, last day): expect events Sun 29 Nov week (linked, “Month ends tomorrow”), Mon 30 Nov month, Sun 6 Dec week. For 2027-01-28: Sun 31 Jan same day, Sun 7 Feb week.
