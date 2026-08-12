---
type: index
up: "[[Home_test_strip_dashboard]]"
---

# Log — test_strip_dashboard

Chronological record of wiki activity.

## [2026-08-12] ingest | GoatCounter usage stats now pulled into git history
- by: MaryaLieberman via claude-code
- Marya asked whether GoatCounter usage data could be pulled into the git record without waiting for self-hosting; confirmed yes, the API works the same on the hosted tier
- Walked Marya through creating a `GOATCOUNTER_API_TOKEN` repo secret (GitHub Settings > Secrets and variables > Actions), never handled or seen by the assistant directly
- Wrote `analytics/goatcounter/pull_stats.py` (stdlib-only) and a new weekly workflow, `.github/workflows/goatcounter-snapshot.yml`, that pulls totals and per-page/per-event hit counts and commits them to `analytics/goatcounter/snapshot.json`, overwritten each run so git history is the historical record
- First live run failed with an unexplained `HTTP 404` on a route confirmed to exist in GoatCounter's own source; diagnosed by ruling out endpoint path and token permissions, then finding the real cause (default urllib User-Agent likely blocked by hosting-level bot protection) — see [Operational-Runbook](Operational-Runbook) for the full debugging note
- Fixed and reran; confirmed real data landed correctly (10 total pageviews, 3 events, per-page breakdown matching hub/fts.html/xts.html plus the fts/xts view-switch events) in commit `12d443d` on `main`
- Documented the workflow and the debugging gotcha in [Operational-Runbook](Operational-Runbook); updated [Security-Constraints](Security-Constraints) to reflect the working pull script alongside the still-unused self-host scaffolding

## [2026-08-12] ingest | Added privacy-respecting analytics (GoatCounter)
- by: MaryaLieberman via claude-code
- Marya asked about tracking usage of the hub/FTS/XTS pages; discussed options (GitHub's built-in repo Traffic tab vs. a small analytics script) and recommended a cookieless, non-identifying tool over Google Analytics given the site's audience
- Marya chose to self-host GoatCounter; since that needs a persistent server this project doesn't have, asked her to check with Chris Sweet about existing infrastructure, and prepared deployment scaffolding (`analytics/goatcounter/docker-compose.yml`) in the meantime
- Marya opted to start on GoatCounter's hosted free tier now (account `liebermandashboards.goatcounter.com`) and migrate to self-hosting later; confirmed migration is supported (export/import) as long as "Individual pageviews" is enabled from the start, which it is, along with non-expiring data retention, specifically so the later migration won't lose history
- Added the tracking script to all three pages (hub, FTS, XTS) and a custom event fired on each in-page view switch (Lots overview / Interference matrix / Submission log) on FTS and XTS, so usage data covers which view is popular, not just page loads
- Verified locally (script loads, `window.goatcounter.count()` fires without error on each view switch) before pushing
- Documented this as a deliberate, scoped exception to the project's "no render-time network calls" static-page design in [Security-Constraints](Security-Constraints)
- Pushed to `main` (d87dd43), triggered `weekly-update` via `workflow_dispatch` for a full live rebuild (run 31609089902), and verified the tracking script is present in the published `gh-pages` output for all three pages
- Noted: a second GoatCounter site for `drug_trash_dashboard` is planned once that project has pages to track; not set up yet since nothing exists there to instrument

## [2026-08-11] query + ingest | Scanned for lot-number and brand-name typos
- by: MaryaLieberman via claude-code
- Marya asked to extend the typo review to lot numbers and brand names after the DIAB/DOAB finding
- Scanned both dashboards' actual lot lists for near-duplicates (normalized edit distance), then cross-checked each candidate against tester/date/expiration overlap before calling it likely vs. unlikely — lot numbers alone being close is weak evidence, since sequential/date-coded numbering is normal for this data
- Found 3 high-confidence same-lot pairs (matching tester, day, and expiration or near-identical string) and 1 high-confidence brand-name typo ("Topaz Diagnostic" vs "Topaz Diagnostics"); also a lower-priority "worth a look" group with a plausible alternate explanation
- Added to the same open item in [Data-Sources](Data-Sources#known-data-quality-issue-possible-lot-number-and-brand-name-typos-open-tracked), still tracked toward the 2026-08-18 check-in

## [2026-08-11] ingest | Filed the expiration-date typo cleanup as a tracked to-do
- by: MaryaLieberman via claude-code
- Marya confirmed the newly-readable expiration dates include real tester typos, not just the display bug, and asked for a to-do list to track manual correction in the source sheets, with a check-in around next week
- Generated the concrete list from actual current data (not projected): FTS has 6 lots with more than one recorded expiration across submissions, XTS has 2; distinguished likely typos (single outliers, plausible digit transpositions) from probably-correct-but-old dates (identical value entered independently by multiple testers, e.g. Rapid Response D805010's `5/12/2020` from 5 different people)
- Filed as an open item in [Data-Sources](Data-Sources#known-data-quality-issue-mistyped-expiration-dates-open-tracked) with the full per-lot list, rather than a vague reminder — cross-linked from [Build-Pipeline](Build-Pipeline)'s date-handling section
- Also flagged a likely lot-number typo (`DIAB24070801` vs `DOAB24070801`, Rapid Response) spotted during the same review, separate from the expiration issue
- Nothing pending on the code/build side; this is purely a source-sheet data-entry cleanup. Next check-in target: 2026-08-18

## [2026-08-11] fix + ingest | Expiration dates were raw serial numbers; fixed, added post-expiration flag
- by: MaryaLieberman via claude-code
- Found that the `expiration` column was carried through as the raw Excel serial string and rendered as-is (e.g. `exp. 46298.0`) — only the timestamp column was ever run through `excel_serial_to_dt()`. Fixed in both `build_fts.py` and `build_xts.py`: parse at record-parsing time, format as `M/D/YYYY` for display, sort by the parsed date (not the formatted string, which sorts wrong lexicographically)
- Added a `post_exp` flag per submission (that submission's own test date vs. its own recorded expiration date, not a lot-level consensus, since testers occasionally mistype it and different submissions for the same lot can disagree) — flagged rows show in the drawer's submission table in the crit color with a small "POST EXP" tag and a tooltip stating the expiration compared against. 14 of 96 real FTS submissions are currently flagged
- Documented the bug and the general lesson (any date-like column needs the same conversion, not just the timestamp) in [Build-Pipeline](Build-Pipeline); added a checklist item to [Target-Extension-Recipe](Target-Extension-Recipe)
- Pushed to `main` (d80c7a6), triggered `weekly-update` via `workflow_dispatch` for a full live rebuild (run 31556147188), and verified the fix and flag are present in the published `gh-pages` output

## [2026-08-11] fix + ingest | Mobile rendering was broken; fixed and documented
- by: MaryaLieberman via claude-code
- Found, while checking the dashboards on a real mobile viewport at Marya's request, that `fts_template.html` and `xts_template.html` had no `<!doctype>`/`<head>`/`<body>` wrapper, no `<meta charset>`, no `<meta name="viewport">`, and no `<title>` at all — just a bare `<style>` block. Browsers silently patched this into a document, so it looked fine on desktop; without the viewport meta tag, mobile browsers defaulted to a virtual ~980px viewport and rendered the page zoomed out
- Added the correct doctype/head/body skeleton (matching what `hub_template.html` already had) to both templates; verified mobile (375px) now renders as a real single-column layout and desktop (1280px) is pixel-identical to before
- Documented the requirement and the correct verification method (actual mobile-width viewport, not a narrowed desktop window) in [Build-Pipeline](Build-Pipeline); added a checklist item to [Target-Extension-Recipe](Target-Extension-Recipe) so a new target inherits the fix rather than re-introducing the gap
- Pushed to `main` (ecf26ae), triggered `weekly-update` via `workflow_dispatch` for a full live rebuild (run 31555169814), and verified `viewport`/`title` tags are present in the published `gh-pages` output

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
