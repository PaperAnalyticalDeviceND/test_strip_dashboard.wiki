---
type: index
up: "[[Home_test_strip_dashboard]]"
---

# Log — test_strip_dashboard

Chronological record of wiki activity.

## [2026-08-11] update | Matrix row headers link to the lot drawer
- by: MaryaLieberman via claude-code
- Made the brand/lot cell in each interference-matrix row clickable, opening the same detail drawer as clicking the lot's card in Lots overview (reuses the existing `openDrawer(brand||lot)` key); scoped to the row-header cell only so the interference data cells stay non-interactive
- Applied identically to both `fts_template.html` and `xts_template.html`
- Updated [Interference-Matrix-Sort](Interference-Matrix-Sort) with a new section documenting this
- Pushed to `main` (7020482), triggered `weekly-update` via `workflow_dispatch` for a full live rebuild (run 31553325280), and verified the change on the published `gh-pages` output

## [2026-08-11] ingest | Per-molecule interference sort + hub layout simplification
- by: MaryaLieberman via claude-code
- Replaced the whole-header click-to-sort on the interference matrix with two small ▲/▼ buttons under each substance (sorts lots by strength of interference from that specific molecule; strongest first on ▲, untested lots always last), after Marya found the header-click version unintuitive and it risked shadowing the existing Wikipedia structure links in the same cell
- Shortened the ketamine interference-panel description ("A sedative and dissociative drug") and changed "often mixed into street drugs" to "sometimes" across affected substances on both dashboards
- Removed the "Only lots with no known interferents" checkbox/chip and its filtering logic from both dashboards (kept the dropdown's "fewest interferences flagged" sort option, which does the same job as a sort rather than a filter)
- Reordered the hub page: target cards now sit directly under the intro paragraph; removed the "Anatomy of a test strip" heading/figure (Marya may build a separate deep-dive page for that content later)
- Filed new page [Interference-Matrix-Sort](Interference-Matrix-Sort); cross-linked from Result-Reading-Logic and Target-Extension-Recipe; noted the hub layout decision in Build-Pipeline
- Pushed templates to `main` (202717f), triggered `weekly-update` via `workflow_dispatch` for a full live rebuild (run 31552446184), and verified the changes on the published `gh-pages` output

## [2026-08-10] ingest | Bootstrap wiki from current source and live site
- by: Chris Sweet via claude-code
- Added 10 content pages: Architecture-Overview, Build-Pipeline, Result-Reading-Logic, Data-Sources, Automation, Publishing-Model, Operational-Runbook, Handoff-to-Maryas-Claude, Security-Constraints, Target-Extension-Recipe
- Reconciled against README, SETUP, common.py, build_{fts,xts,hub}.py, weekly-update.yml, fetch_drive.py, and the live site padproject.info/test_strip_dashboard/
- Flagged website.md (design notes) as a historical snapshot; its Live-pages links and §5-6 automation are superseded by GitHub Pages publishing and GitHub Actions automation
- Wired Home categories and the Index catalog; added frontmatter to website.md

## [2026-08-10] create | Wiki initialized
- by: Chris Sweet
- Created wiki structure with namespaced navigation files
- Ready for first ingest
