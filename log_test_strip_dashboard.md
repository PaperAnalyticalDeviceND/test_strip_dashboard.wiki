---
type: index
up: "[[Home_test_strip_dashboard]]"
---

# Log — test_strip_dashboard

Chronological record of wiki activity.

## [2026-08-13] update | Topaz and Rapid Response date fixes confirmed; lot-number provenance flagged
- by: MaryaLieberman via claude-code
- Marya made further minor spreadsheet edits after the previous pass and reported two more fixes directly (not independently re-verified against a fresh sheet fetch in this update, since the next scheduled/triggered rebuild will pick them up): the "Topaz Diagnostic"/"Topaz Diagnostics" brand-name split is corrected, and XTS `Rapid Response` `DOAB24030002`/`DOAB24030003`'s previously day/month-swapped-looking expirations are confirmed correct as recorded (not a typo after all)
- New open item, a different failure mode than the typo-scanning used so far: Marya noted the `DOAB24030002`/`DOAB24030003` **lot numbers** themselves were transcribed from Anita's handwritten lab notes rather than typed directly by the tester, so whether these are genuinely two distinct lots (vs. a transcription split of one) still needs checking against the handwritten source — a correct transcription of ambiguous handwriting can still not match the strip's real lot number
- Updated [Data-Sources](Data-Sources#known-data-quality-issue-possible-lot-number-and-brand-name-typos-partly-fixed-2026-08-13-some-still-open) to move these two items from "still open" to "fixed," and added the handwritten-provenance caveat as its own open item

## [2026-08-13] ingest | Lot summaries, high-volume highlight, second photo column, dedup, size fix
- by: MaryaLieberman via claude-code
- Marya asked for five changes: investigate a "night mode" hard-to-read report, add a ≤50-word lot summary to each drawer, highlight lots with ≥25 strips tested, move the interference-matrix legend above the table, and rename FTS's "Fentanyl detection"/"True negative" labels to "True positive 200 ng/mL fentanyl"/"True negative DI water" for parallelism
- **Dark mode**: computed real WCAG 2.x contrast ratios for the whole dark palette in Python — every text pair passes AA (4.87-15.81:1); only a decorative border color fails, which is expected for a non-text element. Concluded this is not a contrast bug; the near-black `--bg` (`#0f1315` XTS, `#101512` FTS) is the more likely source of the "hard to read" report (perceived glare, not measurable contrast failure). Reported the finding and a softening option to Marya; she has not asked for the palette change, so it was left as-is
- Built the other four changes in both `fts_template.html`/`xts_template.html`: `lotSummary(l)` in each drawer, a `.high-volume` CSS class + badge on cards/drawers gated by a new `totalStripsTested(l)` helper, the matrix-legend `<div>` moved above `<table id="matrixTable">` in the static skeleton, and the two FTS label strings changed in both the card metric row and the drawer stat row
- Mid-session, Marya added five more requests, all implemented: pull XTS column BT and FTS column AZ (both "photos of the strips") into the same photo gallery as the existing product/packaging column; hash-dedupe identical-content photo uploads within a lot (SHA-256, added after Marya asked whether duplicate uploads could be detected); fold notable tester notes (faint lines, mismatches, etc., filtered by keyword, routine notes excluded) into the lot summary as "Testers comment that..."; replace percentages in the summary with plain-language ratios ("all 25 samples", "about 2 out of ten samples") since the summary is meant for someone who doesn't want to parse numbers; and add a caveat when an FTS lot detected zero fentanyl, since a visible test line — however faint — is scored Negative, not a strip failure
- Found and fixed a real bug surfaced by Marya spot-checking the preview: a lot's "8 photos" badge showed only 1 photo in its gallery. Root cause was two things at once — 7 of the 8 referenced strip photos simply hadn't been downloaded to the local test folder yet (column BT was never fetched before this session), and separately, the badge itself was counting raw sheet references rather than what the gallery would actually show after missing-file filtering and dedup. Fixed the second (real, production-relevant) issue with `common.reconcile_photo_counts()`, wired into all three build entry points (`build_fts.py`, `build_xts.py`, `build_xts_from_csv.py`)
- Wired the second photo column into `scripts/gha/fetch_drive.py` (made `--photo-column` repeatable) and `.github/workflows/weekly-update.yml`, and updated the manual/cloud-fallback prompt docs (`scripts/weekly_update/prompt_{fts,xts}{,_cloud}.md`) to match
- Pushed to `main` (a8508cd), triggered `weekly-update` via `workflow_dispatch` (run 31663854471, 5m42s), and verified all of the above live on `gh-pages` by diffing byte counts and grepping for the new markers directly in the published HTML
- Marya noticed the live pages had grown substantially (`fts.html` 4.4MB→8.7MB, `xts.html` 1.0MB→3.5MB) now that twice as many photos are embedded per page; asked whether the site was "getting unwieldy." Presented options and she chose shrinking photos further: lowered `common.process_photo()`'s defaults from 640px/quality 60 to 480px/quality 45, roughly halving embedded photo size. Pushed (1233dc2), triggered another rebuild (run 31664434649), and confirmed via `git cat-file -s` on `gh-pages` blobs (bypassing CDN cache, which was still serving the previous version) that both pages landed close to their pre-strip-photo baseline (`fts.html`≈5.8MB, `xts.html`≈2.3MB) with the same, now much larger, photo counts (135 and 56 embedded photos respectively) intact
- Marya mentioned she'd manually fixed the bad dates and some other typos in both source sheets directly (not a code change, not done by Claude), and asked to flag anything still inconsistent. Checked each specific lot flagged in [Data-Sources](Data-Sources#known-data-quality-issue-mistyped-expiration-dates-mostly-fixed-2026-08-13)'s 2026-08-11 entry against the freshly-rebuilt live pages: all 8 flagged expiration-date conflicts are now resolved to a single value each (one, `Rapid Response` DOAB24070801, landed on a third value distinct from both old typos — the actual correct date, not just a pick between the two mistakes). Of the lot-number/brand-name typos, the two high-confidence pairs are now merged (`DIAB24070801`→`DOAB24070801`, and the Topaz `FYL 241002-s`/`FYL2410002-s` split); the "Topaz Diagnostic" vs "Topaz Diagnostics" brand-spelling split and the XTS WHPM `F080230116`/`F0808230116` and Rapid Response `DOAB24030002`/`DOAB24030003` pairs are still open — recorded in Data-Sources for a future pass
- Updated [Build-Pipeline](Build-Pipeline) (two new sections: the merged photo columns, and the lot-summary feature), [Data-Sources](Data-Sources) (photo column table now lists both columns per target, plus dedup/reconciliation/page-size notes, plus the expiration/lot-number fix-status update above), and [Security-Constraints](Security-Constraints) (cross-referenced the lot-summary notes as a fresh example of the escaping rule)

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
