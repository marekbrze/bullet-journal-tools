# Plan: przeniesienie zmian z artefaktu „Notebook tools – screens” do kodu

Źródło: komentarze w artefakcie (Home, Reviews · Morning, Reviews · Evening).
Wszystkie teksty poniżej są gotowe do wklejenia, więc agenci nie muszą czytać artefaktu.

## Części i zależności

| # | Część | Plik | Zależy od |
|---|-------|------|-----------|
| A | Home: Reviews jako duża karta na górze + „More tools” | `index.html` (root) | – |
| B | Renderer: zagnieżdżone kroki (`sub: true`) | `reviews/index.html` (CSS + `renderReview`) | – |
| C | Filtr: prosta lista zamiast boxa + nowe pytanie | `reviews/index.html` (CSS `.filtr`, `filterHtml`, `T.filter`) | – |
| D | Treść: Morning | `reviews/index.html` (`C.reviews` → `morning`) | B (do poprawnego wyglądu) |
| E | Treść: Evening | `reviews/index.html` (`C.reviews` → `evening`) | B, C (pytanie „Anyone else?” przechodzi do filtra) |

B–E dotyczą tego samego pliku, więc robi je **jeden agent po kolei** (B → C → D → E). A jest niezależne i idzie równolegle.

- Agent 1 (A): `index.html`
- Agent 2 (B, C, D, E): `reviews/index.html`

## A. Home (`index.html`)
- Wyjmij kartę Reviews z `<ul class="cards">` i wstaw ją **nad** listą jako `<a class="card feature" href="reviews/index.html">` (ta sama ikona, nazwa i meta).
- Pod nią dodaj `<p class="group-label">More tools</p>`, a niżej `ul.cards` z 4 kartami (Start, Goals, Defuse, Reset). Siatka będzie 2×2, więc reguła „lone last card” przestanie działać.
- CSS (w tym samym pliku, uwzględnij też ciemny motyw, jeśli tokeny go mają):
  - `.card.feature`: grid `56px 1fr`, gap `6px 20px`, padding 28px, `border-color: var(--faint)`, `margin-bottom` 0.
  - `.ic` 56×56 na `grid-row: 1 / span 2`, `.name` 26px, `.meta` 16px.
  - `.group-label`: `margin: 32px 0 12px; font-size: 13px; color: var(--muted)`.
- Wersja mobilna: przy wąskim ekranie karta feature dalej poziomo, a ikona może zejść do 44px.

## B. Zagnieżdżone kroki (renderer)
- Model danych zostaje płaski: element z `sub: true` to podkrok poprzedniego elementu bez `sub`. Klucze `si.ii`, `TOTAL`, klawiatura (X/Z/↑↓) i historia działają bez zmian.
- Numeracja w `renderReview`: krok główny dostaje `++idx`, a podkrok `${idx}.${++subIdx}` (`subIdx` zeruj przy każdym kroku głównym).
- `<li>` podkroku dostaje klasę `sub`. CSS:
  - `.check > li.sub { margin-left: 44px; border-bottom-style: dashed; }`
  - `.check > li.sub .item { padding: 10px 4px; }`
  - Na mobile (blok `@media`, linia ~244) wcięcie 28px.

## C. Filtr (wspólny dla wszystkich przeglądów: Morning, Evening, Week, Month, Chapter)
- `filterHtml()`: zamiast `div.filtr` ze `.step` ma zwracać:
  `<ol class="steps">` z `<li><b>{q}</b> <span>{s}</span></li>`, a za nią `<p class="steps-verdict">{T.verdict}</p>`.
  Pytanie `q` zawiera dziś `<strong>…</strong>` + tekst, więc wstaw je bez dodatkowego `<b>`.
- CSS: usuń reguły `.filtr*` i dodaj:
  - `.steps { margin: 10px 0 0; padding-left: 20px; font-size: 14px; color: var(--muted) }`
  - `.steps li { padding: 4px 0 4px 4px }`
  - `.steps li::marker { color: var(--faint) }`
  - `.steps strong, .steps-verdict b { color: var(--text); font-weight: 550 }`
  - `.steps-verdict { margin: 8px 0 0; font-size: 13px; color: var(--muted) }`
- `T.filter`: wstaw nowe pytanie **przed** „Rewrite it by hand”:
  `['<strong>Could someone else do it?</strong>', 'Yes → hand it off. No → next.']`
  (Werdykt „Three no's” zostaje bez zmian.)
- Etykieta przełącznika `T.extras.filter`: `'Filter questions'`.

## D. Morning (`id: 'morning'`), nowa lista `items`
1. `{ t: 'Yesterday', d: 'Fill in what happened yesterday that isn’t on the page yet. Add those events to the days on the monthly calendar.', s: 'A quick check that nothing is missing before the new day starts.' }`
2. New day page (bez zmian)
3. `{ t: 'Affirmations', d: 'Below the date, write affirmations tied to the big goal you’re working toward.' }`
4. Brain dump (bez zmian)
5. Recent days (bez zmian)
   - Notes {–} (bez zmian, `sub: true`)
   - Tasks {•} (bez zmian, `sub: true`)
6. `{ t: 'Pick today’s tasks', d: 'Choose today’s tasks from three places.', key: true }`
   - Weekly plan (bez zmian, `sub: true`)
   - **Monthly plan**: dawne „Due today”, ten sam `d`, `extra: FILTER`, `sub: true`, bez `key`
   - Goals (bez zmian, z linkiem, `sub: true`)
7. Three priorities (bez zmian)

Notatka „Don’t…” zostaje. Razem 12 kroków.

## E. Evening (`id: 'evening'`), nowa lista `items`
1. `{ t: 'What happened today?', d: 'Write down the important events of the day while you still remember them. Add them to today’s day on the monthly calendar too.', s: 'The monthly calendar should show everything that happened, so nothing is missing at the monthly review.' }` (zastępuje „Screens off”)
2. Empty your head: `d: 'Write down whatever is still going round in your head. Any ideas, or something interesting worth noting? Put it down too. Fill in the gaps in today’s notes.'`
3. `{ t: 'Process the task list', d: 'Go through today’s tasks, one step at a time.', key: true }`
   - Tick off what’s done (bez zmian, `sub: true`)
   - Dates (bez zmian, `sub: true`)
   - Filter (bez zmian, `extra: FILTER, open: true`, `sub: true`)
4. One win (bez zmian)
5. Headline (bez zmian)

„Anyone else?” znika jako krok, bo jest teraz pytaniem w filtrze (C). Razem 8 kroków.

## Uwagi
- Zapisany postęp rozpoczętego dziś Morning/Evening (klucze `0.N`) przesunie się po zmianie kolejności. To akceptowalne, bez migracji.
- Na koniec agent 2 sprawdza grepem, czy `reviews/README.md` lub ściągawka (`renderCheat`) nie odwołują się do usuniętych nazw („Screens off”, „Anyone else?”, „Due today”), i poprawia tylko te miejsca.
- Weryfikacja: `node -e` z wyciętym blokiem `<script>` → `new Function(src)` (tylko sprawdzenie składni). Bez przeglądarki i screenshotów.
- Bez commitów. Commit zrobi główna sesja po przeglądzie diffu.
