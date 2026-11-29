# Plan: flat, sectioned reviews (canvas “Notebook tools – screens”, v19)

Source of truth: the canvas screens Reviews · Morning, Evening, Week, Month, Chapter and Cheat sheet.
All texts below are final and ready to paste. Only `reviews/index.html` and `reviews/README.md` change.

## Principles (apply everywhere)
- Every review is split into sections (`phase: ['A', '…']`), steps are flat: **no `sub: true`**, **no `s:`** (secondary grey line) on any step.
- One-line description `d` per step. Extra info only as collapsible extras (closed by default: no `open: true` anywhere).
- Notes (`notes`) only where listed below.

## 1. Renderer: several extras per step (`renderReview`, ~line 628)
`it.extra` may now be a string **or an array** of extra ids. Render one toggle per extra, in order.
- `const exs = [].concat(it.extra || []).filter(x => EXTRAS[x]);`
- Key per extra: first one keeps today’s key `${r.id}:${k}`, the next ones `${r.id}:${k}:${x}` (so existing saved open-state keeps working).
- Each renders exactly like today’s single extra block (`<div class="extra"><button class="toggle" data-act="extra" data-x=… data-default=…>…</button>${open ? EXTRAS[x]() : ''}</div>`).
- Keep `link` rendering as is (before the extras).
- Leave the `sub` support and its CSS in place (unused now, harmless).

## 2. New extras (`EXTRAS`, ~line 621) and strings (`T`)
- `T.extras`: add `signals: 'What to look for'`, `whynot: 'Why didn’t it get done?'`.
- `T.signals` = rows `[q, s]`:
  - `['<strong>Lots of tasks in one area of life</strong>', 'Something is going on there. Give it more attention this week.']`
  - `['<strong>Sadness keeps coming up</strong>', 'Look for where it comes from.']`
  - `['<strong>Day pages are missing</strong>', 'You have too much on your plate. Make room this week.']`
- `T.whynot` = rows:
  - `['<strong>Too big?</strong>', 'Split it into smaller steps.']`
  - `['<strong>Can’t see the point?</strong>', 'Find one, or let it go. Maybe it doesn’t have to be you, or now.']`
  - `['<strong>Too much at once?</strong>', 'You’re taking on more than you have time for.']`
- `T.whynotVerdict = 'Ask why instead of blaming yourself.'`
- `EXTRAS.signals = () => <ol class="steps"> rows as <li>${q} <span>${s}</span></li> </ol>` (same markup as `filterHtml`, no verdict).
- `EXTRAS.whynot` = same list from `T.whynot` + `<p class="steps-verdict">${T.whynotVerdict}</p>`.
- `T.spread` (week spread layout) becomes:
  `[['Left · coming week', 'tasks · focus at the bottom'], ['Right · seven days', 'what’s planned for each day']]`
- `C.monthQs`: change `'How well did my actions match my weekly intentions?'` → `'How well did my actions match my weekly focus?'`.

## 3. Content: replace `C.reviews` entries (keep `id`, `group`, `title`, `when`, `time` as they are)
`{x}` = glyph syntax already used in the file. `FILTER` is the existing constant.

### morning
```js
sections: [
  { phase: ['A', 'New page'], items: [
    { t: 'Yesterday', d: 'Add anything missing from yesterday, on its page and on the monthly calendar.' },
    { t: 'New day page', d: 'Date, day of the week, page number.' },
    { t: 'Affirmations', d: 'Below the date: a few lines tied to the big goal you’re working toward.' },
    { t: 'Brain dump', d: 'Whatever has been on your mind since you woke up.' },
  ]},
  { phase: ['B', 'Recent days'], items: [
    { t: 'Notes {–}', d: 'Done with it? Leave it. Keeps coming back? Change it to {+} for the weekly review.' },
    { t: 'Open tasks {•}', d: 'For each one: do it, hand it off or let it go.' },
  ]},
  { phase: ['C', 'Today’s tasks'], items: [
    { t: 'From the week', d: 'Take the next {*} task from the weekly list. Mark it {>} there.' },
    { t: 'From the month', d: 'Entries dated today go onto today’s page. Mark the originals {>}.', extra: FILTER },
    { t: 'Goals', d: 'Make sure one of today’s tasks moves a goal forward.', link: ['../goals/index.html', 'Open Goals'] },
    { t: 'Three priorities', d: 'At most three, marked {*}. Pick what serves this week’s focus.', key: true, link: ['../start/index.html', 'Stuck on one? Open Start'] },
  ]},
],
```
(no notes)

### evening
```js
sections: [
  { phase: ['A', 'Look back'], items: [
    { t: 'What happened today?', d: 'The important events, on today’s page and on the monthly calendar.' },
    { t: 'Empty your head', d: 'Whatever is still going round: thoughts, ideas, anything worth noting.' },
  ]},
  { phase: ['B', 'Task list'], items: [
    { t: 'Tick off what’s done', d: '{×} on everything finished. Did something you never wrote down? Add it and tick it.', key: true },
    { t: 'Dates', d: 'Tied to a date this month → the monthly list {>}. Later → the future log {<}.' },
    { t: 'Filter', d: 'Run the rest through the filter. Can’t say why you’re doing it? Cross it out.', key: true, extra: FILTER },
  ]},
  { phase: ['C', 'Close the day'], items: [
    { t: 'One win', d: 'One thing that went well today, however small.', link: ['../reset/index.html', 'Something went wrong? Open Reset'] },
    { t: 'Headline', d: 'Next to the date: the one event that best sums up the day.' },
  ]},
],
```
(no notes)

### week
```js
sections: [
  { phase: ['A', 'Set up'], items: [
    { t: 'Reflection pages', d: 'One or two empty pages. Title: the dates of the past week.' },
    { t: 'New weekly spread', d: 'Left page: tasks for the coming week. Right page: the seven days with what’s planned.', extra: 'spread' },
  ], notes: [['Month ends this week?', 'Skip step 2. Set up the spread after the monthly review.']] },
  { phase: ['B', 'Look back'], items: [
    { t: 'Quick thoughts', d: 'A few lines straight away, before you look anything up.' },
    { t: 'Flip through the week', d: 'Last week’s day pages and spread. Watch for {+} notes and tasks that keep coming back.' },
    { t: 'Longer reflection', d: 'The week as a whole: what happened, how you felt, what you take from it.', key: true },
    { t: 'Read what you wrote', d: 'Notice the tone. What mood comes through?', key: true, extra: 'signals' },
  ]},
  { phase: ['C', 'Look ahead'], items: [
    { t: 'From the reflection', d: 'Turn what you learned into tasks and put them on the list first. Ideas for later go on a day page or into a collection.', key: true },
    { t: 'Last week’s tasks', d: '{×} what’s done. Carry over only the most important open tasks and mark the originals {>}.', extra: FILTER },
    { t: 'Monthly tasks', d: 'Take what belongs to this week and mark it {>} on the monthly list. Anything with a day goes into the grid.' },
    { t: 'Goals', d: 'Look at your goals pages. Add this week’s step for each goal to the task list.', link: ['../goals/index.html', 'Open Goals'] },
    { t: 'Focus', d: 'At the bottom of the task page: one sentence on what this week is about. Then mark with {*} the tasks that serve it.', key: true },
  ]},
],
```

### month
```js
sections: [
  { phase: ['A', 'Set up'], items: [
    { t: 'Reflection pages', d: 'Two empty pages right after the last day of the month.' },
    { t: 'New monthly spread', d: 'Left page: the calendar, one line per day. Right page: tasks for the month.' },
    { t: 'New weekly spread', d: 'Set up the first week of the new month now. The weekly review fills it in.' },
    { t: 'Index', d: 'Add the new month to the index.' },
  ]},
  { phase: ['B', 'Look back'], items: [
    { t: 'Close the old month', d: 'Check the calendar has every day. Update the task list: {×}, {>}, crossed out.' },
    { t: 'Quick thoughts', d: 'A few lines straight away, before you read anything.' },
    { t: 'Read the month', d: 'Day pages and weekly reflections. Put events next to tasks: what affected what?' },
    { t: 'Longer reflection', d: 'What this month taught you. With curiosity, not judgement.', key: true, extra: ['qs', 'whynot'] },
  ]},
  { phase: ['C', 'Plan the month'], items: [
    { t: 'From the reflection', d: 'Turn what you learned into tasks and put them on the list first.', key: true },
    { t: 'Open tasks', d: 'Run every open {•} from the old month through the filter. Rewrite vague ones clearly. Split those you keep moving.', key: true, extra: FILTER },
    { t: 'Future log', d: 'Bring over whatever is due this month.' },
    { t: 'Goals', d: 'Do the check-in for each goal. Add this month’s steps to the task list.', key: true, link: ['../goals/index.html#/r/checkin', 'Open the goal check-in'] },
    { t: '3 + 3', d: 'Three small steps to shrink what drains you most, and three to spend more time on what interests you most. All six go on the task list.' },
    { t: 'Collections', d: 'Move stray entries into their collections. Leave behind the ones you no longer use.' },
    { t: 'Focus', d: 'At the bottom of the task page: one sentence on what this month is about.', key: true },
  ], notes: [['Weekly review next', 'The weekly spread is ready. Start the weekly review from B.']] },
],
```

### chapter
```js
sections: [
  { phase: ['A', 'Set up'], items: [
    { t: 'Chapter log', d: 'The spread you reserved at the end. None? The last free one at the back. Title: the dates it covers. Four boxes.', extra: 'quad' },
    { t: 'Reflection pages', d: 'The second reserved spread, or the next free one, for the longer reflection.' },
  ]},
  { phase: ['B', 'Look back'], items: [
    { t: 'Quick thoughts', d: 'What was this notebook about? A few lines before you read anything.' },
    { t: 'Read the notebook', d: 'Cover to cover. Fill in the four boxes as you go.', key: true },
    { t: 'Longer reflection', d: 'Pull the four boxes together: the main lessons of this chapter.', key: true },
  ]},
  { phase: ['C', 'New notebook'], items: [
    { t: 'Index', d: 'Put a {•} next to every collection. Still useful: leave it open. Not needed: {×}. Ask why for both.', key: true },
    { t: 'Core collections', d: 'Index, future log and the new monthly spread. Copy over future log entries still ahead.' },
    { t: 'Reserve the end', d: 'Title the last two spreads “Chapter log” and “Chapter reflection”, so they stay free.' },
    { t: 'Open tasks', d: 'As in the monthly review. This month’s tasks go onto the new monthly list.', extra: FILTER },
    { t: 'Collections', d: 'One at a time: improve the layout first, then copy over only what still matters.' },
    { t: 'Goals', d: 'Carry over the goals that are still yours, each with its next step.', link: ['../goals/index.html', 'Open Goals'] },
    { t: 'Focus', d: 'On the first page: the intention for this notebook. Keep the last one if it still fits.', key: true },
  ], notes: [['Month ends too?', 'Do the monthly look back in the old notebook. Set up and plan the new month in the new one.']] },
],
```

## 4. Cheat sheet
- `C.legendMine`: append `['♡', 'Time with significant other', 'an idea for something to do together']`.
- `T.core`:
  - Monthly log → `'Left page: the calendar, filled in every day. Right page: tasks for the month, with its focus at the bottom.'`
  - Weekly log → `'One or two pages of reflection on the past week. Then a spread: tasks on the left, the seven days on the right, the week’s focus at the bottom of the tasks.'`

## 5. `reviews/README.md` table (lines ~28–32)
- Morning: `10 steps · new page, recent days, today’s tasks and three priorities`
- Evening: `7 steps · what happened, <code>×</code> on what's done, dates, the filter, one win, a headline`
- Week: `11 steps · reflection pages, a new weekly spread, quick and longer reflection, migration, focus`
- Month: `15 steps · set up first, reflection with prompts, migration, goals, 3 + 3, focus`
- Chapter: `12 steps · chapter log with four boxes, a new notebook with its end reserved for the next chapter`

## 6. Check
- `node` parse check of the inline script; step counts: morning 10, evening 7, week 11, month 15, chapter 12.
- No `sub:`, no ` s: ` and no `open: true` left in `C.reviews`.
