# Budgeting Map

A study map of budgeting: 420 concepts across 6 divisions, from the core vocabulary (budget, surplus, deficit, gross vs net pay, needs vs wants) and the main budgeting methods (50/30/20, envelope, zero-based, Kakeibo, incremental, activity-based, capital budgeting) through income and expenses, saving and debt payoff, tracking tools and review habits, to household, business and public budgets. Every concept has a plain-English definition and a worked example.

Live map: https://frostyqatar.github.io/budgeting-map/

Study deck (all 420 concepts as a scroll-through slide deck, one concept per slide, each with a location graph, definition and worked example): https://frostyqatar.github.io/budgeting-map/slides.html

## Divisions

1. **Budgeting Foundations** (68) — what budgeting is, why people budget, budget types (personal to rolling), components, principles, and money basics (gross/net pay, withholding, inflation, compound interest, purchasing power).
2. **Budgeting Methods** (51) — 50/30/20 and 70/20/10, pay-yourself-first, envelope, zero-based, Kakeibo, bare-bones, priority and value methods; cash-flow, incremental, activity-based, bottom-up/top-down, line-item, performance/outcome and capital budgeting; hybrid, seasonal and variable-income approaches, choosing a method and pitfalls.
3. **Income and Expenses** (87) — income sources and timing, fixed vs variable and discretionary spending, irregular/annual/hidden costs, spending behaviour (impulse buying, mental accounting, present bias, subscription creep) and cost-cutting tactics.
4. **Saving, Debt and Goals** (76) — savings accounts and interest, emergency vs sinking funds, goal setting, big goals (retirement, 401(k), IRA, 529, down payment), debt, APR, credit score, debt snowball and avalanche, consolidation, protecting savings and saving strategies.
5. **Tools, Tracking and Review** (68) — expense tracking, spreadsheets and templates, budgeting apps, bank feeds, reconciliation, budget metrics (variance, spend-to-income, housing cost ratio, spend pace), review habits and security.
6. **Budgets for Life, Business and Public Money** (69) — household types, life events, business budgets (operating, capital, cash, master, sales, payroll, break-even), variances, public and nonprofit budgets, planning and controls.

## Files

- `index.html` — the site (self-contained: inline CSS, JS, data and embedded IBM Plex Sans).
- `Budgeting_Map_Explorer.html` — identical shipped copy of `index.html`.
- `slides.html` — self-contained scroll-snap study deck: 420 slides (one per node, depth-first tree order), per-division colour chapters, location graph on every section/concept slide, print CSS for one 9:16 slide per page.
- `budgeting-map-slides.pdf` — the same deck as a 420-page vector PDF (405 × 720 pt, 9:16), ready for phone reading in Telegram.
- `src/outline.json`, `src/tree.json` — outline and 420-node tree (`id`, `name`, `parent`, `depth`, `children`).
- `src/content-part1.json` … `src/content-part6.json` — 420 `{d, e}` definition + example entries keyed by node id (one part per division).
- `src/build-map.mjs`, `src/build-deck.mjs` — builders for `index.html` and `slides.html`.
- `src/check-content.mjs`, `src/check-map.mjs`, `src/check-deck.mjs` — content, map (49 checks) and deck (28 checks) gates.
- `src/deck-pdf.mjs` — prints `slides.html` to `budgeting-map-slides.pdf` via headless Chrome.
- `assets/fonts/` — `ibm-plex-sans-latin.woff2`, `source-serif-4-latin-wght-normal.woff2`, `source-serif-4-latin-wght-italic.woff2`.

## Rebuild

```powershell
node src/check-content.mjs
node src/build-map.mjs --ship
node src/check-map.mjs --shots
node src/build-deck.mjs
node src/check-deck.mjs --shots
node src/deck-pdf.mjs
```
