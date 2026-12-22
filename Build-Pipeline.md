---
type: concept
up: "[[Architecture-Overview]]"
related: ["[[Result-Reading-Logic]]", "[[Security-Constraints]]", "[[Data-Sources]]"]
tags: [build, python, pipeline]
---

# Build Pipeline

The network-free Python that turns a downloaded `.xlsx` and a folder of raw photos into a finished dashboard HTML file. Everything here runs offline; fetching the sheet and photos happens first (see [Data Sources](Data-Sources)) and publishing happens after (see [Publishing Model](Publishing-Model)).

## Modules

- **`common.py`** — shared, network-free utilities:
  - `parse_xlsx_sheet()` parses `.xlsx` with the stdlib only (no `openpyxl`/`pandas`). It reads shared strings and cells directly from the zip. It returns `(header_row, data_rows)`, assumes a single header row, and drops rows with an empty first cell.
  - `prepare_photo()` (v1.6) writes each photo once as a 1200 px q70 JPEG into `photos/v1/<sha256(driveId)[:24]>.jpg` (metadata stripped, via `.part.jpg` then rename) and returns the file name plus a 320 px q50 base64 thumbnail made from it. `build_photos_by_lot()` dedupes by hash of the processed file and aborts if every available original fails. Change size or quality by bumping the folder (`v1` to `v2`); old files are not pruned (orphans are harmless, about 3 MB at launch).
  - `process_photo()` resizes a photo to a JPEG and returns base64 (the processing step `prepare_photo()` uses).  It tries macOS `sips`, then ImageMagick (`magick`/`convert`), then Pillow, in that order, so the same code runs on a Mac and on a Linux CI runner.
  - `embed_json_in_script()` and `inject_into_template()` embed the data/photo JSON into the template's `<script>` safely. See [Security Constraints](Security-Constraints).
  - `fix_numeric_id()` strips a trailing `.0` that Sheets adds when a lot number is stored as a number.
- **`build_fts.py`** — fentanyl target. Columns, substance list, and result classification are FTS-specific.
- **`build_xts.py`** — xylazine target. The more general of the two; the recommended starting point for a new target. See [Target Extension Recipe](Target-Extension-Recipe).
- **`build_xts_from_csv.py`** — CSV fallback. Reuses `build_xts.py`'s `parse_records` / `build_dashboard_data` / `build_photos_by_lot` unchanged; it only converts a CSV text timestamp back to an Excel serial so the shared parser needs no changes. Used when a sheet is small enough that the `.xlsx` export returns inline rather than saving to a file.
- **`build_hub.py`** — reads each finished dashboard's (FTS/XTS/progress tracker's) embedded `const DATA = {...}` blob, extracts `overall`, and fills the hub template's stat placeholders (`__FTS_LOTS__`, `__FTS_SUBS__`, `__FTS_RATE__`, `__XTS_LOTS__`, `__XTS_SUBS__`, `__XTS_DI_RATE__`, `__XTS_TAP_RATE__`, `__PROGRESS_LOTS__`, `__PROGRESS_COMPLETE__`, `__PROGRESS_BOLO__`, `__HUB_VERSION_NOTE__`). Hub numbers are therefore always exactly what the dashboards say. It hard-fails if any placeholder is missing from the template. Since 2026-09-05 it also writes `methodology.html` from `templates/methodology_template.html` — a second, purely static output (no dashboard data of its own, just the shared `__HUB_VERSION_NOTE__` footer) — see "Hub content structure" below.

## Two invariants worth protecting

**Compute from raw responses, never from summary tabs.** Every number is recomputed from individual submissions on each build. The original fentanyl sheet's hand-maintained "Summary" tabs had drifted out of sync with the raw responses, so nothing is trusted from a spreadsheet's own aggregate tabs.

**Update 2026-12-11:** `build_xts.py` and `build_mts.py` now find their columns by header text (`find_columns`) and stop with an error if a block has the wrong size, so a reordered form no longer silently misaligns them; `build_fts.py` is still positional. The rest of this paragraph describes the FTS approach and the original XTS one.

**Column positions are hardcoded, not inferred from header text.** Both build scripts hold a `COL = dict(...)` of 0-indexed positions near the top, verified against the live sheet as of 2026-08. Inferring structure from header strings is fragile against typos and form reordering, both of which have already happened. If a form's question order changes, these indices go stale *silently* (wrong data in the right shape, not a crash). Re-verify against a fresh header row after any form edit.

## Flag unrecognized wording when the sheet is ingested (requirement, noted 2026-12-22)

**Every build that reads a response sheet must flag any result wording it does not recognize.** A tester or the PI can type into a cell instead of picking the form's option, and an unread cell must never pass quietly as "not tested" or "negative".

Why this was noted: three xylazine interferent cells typed as `Faint test line` (without "intensity = 1, 2, or 3") were dropped, so the live page showed them as not tested. The build stayed green with no warning.

**Implemented and live, 2026-12-22.** `build_fts.py`, `build_xts.py` and `build_mts.py` each list unreadable cells (cell name, lot, typed text) with `common.report_unrecognized`. The workflow's last step fails the run when there are any, after the dashboards have published. After every rebuild, check the run result and report any listed cells.

**Contradicting answers are flagged too** (`common.contradictory_cells`, live 2026-12-22): a follow-up reading "Negative at 2.0 mg/mL" when the 2.0 mg/mL cell is not a negative, and a clear positive at a lower concentration when a higher one reads negative.

A blank or "did not test" cell means the strip was not run. It is never flagged by itself. The xylazine page says when a follow-up to a positive or faint strip was not tested.

**Photos:** the build server's ImageMagick could not decode some iPhone HEIC uploads (33 fentanyl photos were missing, in runs back to early October); `pillow-heif` now decodes HEIC.

## Every date-like column needs `excel_serial_to_dt()`, not just the timestamp

Google Sheets stores dates as a numeric serial (days since 1899-12-30), not text. `parse_records()` always ran the submission timestamp column through `excel_serial_to_dt()`, but the `expiration` column was carried through as the *raw* cell string and rendered as-is — until 2026-08-11, the lot drawer showed `exp. 46298.0` instead of a real date. The bug was silent because it didn't crash or even look obviously wrong at a glance (a big number in a date-ish spot); it took someone actually reading the drawer to notice.

The fix, and the pattern for any future date-like field: convert with `excel_serial_to_dt()` in `parse_records()` (giving a real `datetime`/`None`, not a string), keep the parsed value through `build_dashboard_data()`, and only format to a display string (`strftime('%-m/%-d/%Y')`) at the point of building the output dict. **Sort by the parsed date, not the formatted string** — lexicographic sort of `M/D/YYYY` strings does not match chronological order (e.g. `"10/1/2025"` sorts before `"9/1/2025"` as strings, but October is after September).

**`excel_serial_to_dt()` itself could crash the whole build on a malformed cell (fixed 2026-08-24).** `float(s)` parses `"inf"`/`"Infinity"`/`"nan"`/an absurdly large number without raising, but the `datetime + timedelta` arithmetic that follows can't represent any of those (`OverflowError`/`ValueError`) — and that line sat outside the function's own `try`/`except`, so one bad cell anywhere in the sheet took down the entire weekly build, not just the row it was in. Found while hardening the [Lot Checking Progress Tracker](Lot-Checking-Progress-Tracker)'s intake parsing against adversarial spreadsheet entries, but the function is shared by every build script (FTS, XTS, intake) — this was a latent gap in the whole pipeline, not something new to that feature. Now returns `None` for anything unparseable/out-of-range, same as its existing `TypeError`/`ValueError` handling for non-numeric cells.

When adding a new target or a new column to an existing one: any column that is a date in the sheet — expiration, a second timestamp, anything with "date" in its label — needs this same treatment. Don't assume a column already looks like a usable date just because it displays as a number; verify what actually renders in the built HTML, not just that the build script ran without error.

Fixing the display surfaced real mistyped expiration values underneath (a lot with two different recorded expirations across submissions can't both be right). That cleanup is tracked in [Data Sources](Data-Sources#known-data-quality-issue-mistyped-expiration-dates-open-tracked) — it needs a human correcting the source sheet, not a code fix.

## Running a build standalone

```
python3 build_fts.py <responses.xlsx> <photos_dir> <output.html> [hosted_dir]
python3 build_xts.py <responses.xlsx> <photos_dir> <output.html> [hosted_dir]
python3 build_hub.py <fts.html> <xts.html> <progress.html> templates/hub_template.html <index.html> templates/methodology_template.html <methodology.html>
```

`hosted_dir` defaults to `photos/v1` next to the output file. In CI the weekly workflow first fetches the published `gh-pages` photos into `_build/photos`, and `scripts/gha/fetch_drive.py --skip-hosted-dir _build/photos/v1` skips any Drive photo whose hosted file already exists, so only new photos are downloaded, processed and uploaded. Run the workflow with the `dry_run` input to build without publishing; it uploads the site as a `built-site` artifact (3-day retention) for review.

```

Each build script prints the record and lot count it parsed. Sanity ranges (from `prompt_fts.md` and the code): FTS around 30-40 lots and 90-110 submissions. A wildly different count (0, or 3) means something upstream broke silently; stop rather than publish. A build that processes photos but ends with zero successful photos raises `RuntimeError` rather than publishing an empty gallery, to distinguish "no working image tool" from "one corrupt file."

## Hub content structure

`templates/hub_template.html` is hand-edited copy plus `build_hub.py`'s stat placeholders; unlike the dashboards, its layout is an editorial choice, not something derived from the data. As of 2026-08-11, the target cards ("Choose a target") sit directly under the intro paragraph, so a visitor reaches the FTS/XTS links without scrolling. An earlier "Anatomy of a test strip" figure + heading was removed from the hub for the same reason (it pushed the cards down).

**The "separate deep-dive page" foreshadowed above happened 2026-09-05.** Test viewers called the hub a "wall of text" — the "Why we test" / "What we test" / "A note on terms" / "Limitations" sections (four dense paragraph blocks) sat right between the target cards and the footer's action sections. Moved verbatim to a new `templates/methodology_template.html` → `methodology.html`, linked from the hub via a single "Methodology & limitations" teaser card in the same spot the full sections used to occupy. The methodology page reuses the hub's CSS custom properties and dark-mode block for visual consistency but is otherwise a standalone document (own `<title>`, its own back-link to `./`). Confirmed the split boundary with Marya before implementing (one `AskUserQuestion`: methodology+limitations only, vs. also moving strip-mailing logistics off the landing page — she chose the narrower, recommended split). She's said graphics for the landing page are a separate, later ask — not part of this split.

## Every template needs a real HTML document skeleton

`fts_template.html` and `xts_template.html` were, until 2026-08-11, just a bare `<style>` block followed by content — no `<!doctype html>`, no `<html>`/`<head>`/`<body>`, no `<meta charset>`, no `<meta name="viewport">`, no `<title>`. Browsers silently patch this into a valid document via HTML5 parse-error recovery (implicitly opening `<html><head><body>`), so it rendered and nothing looked broken in a normal desktop browser window. But **without an explicit `<meta name="viewport" content="width=device-width, initial-scale=1">`, mobile browsers default to a virtual ~980px-wide viewport** and render the page zoomed out, forcing a pinch-to-read layout on an actual phone. `hub_template.html` already had the correct skeleton (it was built later, from scratch); the two dashboard templates did not, and the gap went unnoticed until someone actually checked the site on a phone-width viewport rather than just resizing a desktop browser window.

Any new target template must open with:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title><Target> Lot Characteristics — Lieberman Lab</title>
<style>
  ...
</style>
</head>
<body>
```

and close with `</body>\n</html>` at the end of file, after the closing `</script>`.

**How to actually verify this**, since a maximized desktop browser will not reveal the bug: resize the viewport to a real mobile width (375px is a reasonable phone baseline) and confirm `window.innerWidth` reads that value back, not ~980. Resizing a desktop browser window narrower is not equivalent — that only triggers CSS media queries, it does not test whether the viewport meta tag itself is present and correct.

## Two photo columns per target, merged into one gallery

As of 2026-08-12, both sheets have a second photo-upload question (the strips themselves, not just product/packaging), which testers had been filling in the whole time but the build scripts never read. `build_fts.py` (`COL['strip_photos']=51`, column AZ) and `build_xts.py` (`COL['strip_photos']=71`, column BT) now merge both columns' comma-separated URLs into the same per-record `photos` list in `parse_records()` — everything downstream (`build_photos_by_lot()`, the gallery, hash-based dedup, the reconciled `n_photos` badge) treats the two sources identically. See [Data Sources](Data-Sources#photo-handling-notes) for the dedup/reconciliation details and the page-size consequence of embedding twice as many photos.

## Lot summary: plain-language, notes-aware, word-capped but not note-truncating

Each lot's drawer includes an auto-generated summary sentence (`lotSummary(l)` in both templates), built entirely from already-computed real numbers and — as of 2026-08-12 — real tester free text, never fabricated or LLM-generated at render time:

- **Ratios, not percentages** (`fmtRatioPhrase()`): "all 25 samples" / "none of 5 samples" / "about 2 out of ten samples" instead of "8.0%". Marya's framing: the summary is for someone who doesn't want to parse numbers or jargon — the drawer's own stat panels are right there if someone does want the precise percentage.
- **A negative-fentanyl caveat**: when an FTS lot detected fentanyl in none of its samples, the summary appends "(any visible test line is scored as a negative result)" so a 0% rate doesn't read as a broken strip — it's restating the sheet's own scoring rule (Positive = only control line visible; any visible test line, however faint, is Negative).
- **Notable tester notes, surfaced verbatim**: `notableNotesForLot()` filters each lot's free-text notes (already parsed per submission, see the `notes`/`other_notes` COL entries) against a keyword list (`faint`, `feint` — the common misspelling shows up for real in the sheet — `intensity`, `invalid`, `false positive/negative`, `mismatch`, `double check`, etc.), so routine methodology notes ("used DI water") don't clutter the summary but a tester flagging a faint line or a lot-number mismatch does. Matching notes are deduped (the same sheet has one note copy-pasted across 5 submissions) and prefixed "Testers comment that...". **These are escaped with `esc()`** before going into the summary string, same as every other free-text field — see [Security Constraints](Security-Constraints#every-user-submitted-field-is-hostile).
- **Word cap applies to the computed-stats portion only, not tester notes**: the numeric/interferent sentence is capped at 50 words (truncated with "…" if longer), but a notable tester note is always appended in full afterward, uncapped — Marya's explicit call: a genuinely useful but slightly-long tester comment shouldn't get chopped off mid-sentence just because the stats portion used up the budget.
- **Condensed to one line when every tested condition is 100%** (added 2026-08-13): "This lot performed perfectly across all xylazine detection and true-negative tests" instead of itemizing every concentration/water-type — Marya's reasoning: the per-condition numbers are already in the stat panel directly below the summary, so listing them twice is noise. Any lot with even one imperfect condition still gets the full itemized breakdown; this is all-or-nothing, not a partial condense.
- **Expiration warning, uncapped like notes** (added 2026-08-13): if a lot's most recent recorded expiration date has passed (compared against the viewer's local clock at page-load time, not the build time — this is a static page, so "now" is whenever someone looks at it), the summary appends "This lot's recorded expiration (M/D/YYYY) has passed, so it's probably no longer available for purchase." This was originally placed inside the 50-word-capped portion and got truncated mid-sentence in testing ("...so it's probably no…") — moved to append after the cap, alongside tester notes, so it's never cut off.

## Comparative "fit for use" scoring (added 2026-08-13)

Per Marya: the summary should say not just how a lot did in absolute terms, but how it compares to other lots — "better than most" or "has weaknesses compared to most" — without naming specific competing brands/lots. Implemented entirely client-side in JS (`lotFitForUseScore()`/`lotFitForUseSentence()` in both templates), computed fresh from the already-embedded `lots` array on every render, not baked in at build time.

**What it scores** (Marya's explicit call on what matters and what doesn't):
- **Detection clarity**, not just detection rate. XTS strips report a 1-10 line-intensity scale; a "positive" read of intensity 1-3 is scored as detected per lab convention but is genuinely faint/ambiguous in practice (see [Result Reading Logic](Result-Reading-Logic)). `build_xts.py`'s `panel_stats()` now also tracks `clean_pos` — replicates with *no visible line at all* (`kind='positive'`), as distinct from a faint intensity-based positive — and each lot's `clarity_rate` (`clarity_clean`/`clarity_run`, summed across all three true-positive panels) measures what fraction of replicates were unambiguous. FTS has no equivalent ambiguity (clean categorical Positive/Negative, no intensity scale), so `fen_rate` is used directly as FTS's detection-clarity axis.
- **Interference resistance, weighted by how common each interferent's problem actually is** across the whole lot population — resisting a common interferent (e.g. diphenhydramine, which flags a majority of lots) is worth more than resisting a rare one. `substanceCommonality()` computes, per substance, the fraction of eligible lots flagged by it at any concentration; `interferenceResistanceScore()` credits a lot proportional to that commonality for each substance it wasn't flagged by.
- **True-negative rate is deliberately excluded** — Marya's call: almost every lot reads plain water correctly, so it doesn't distinguish anything.

**Eligibility**: both the lot being scored and its peer comparison pool are restricted to lots with ≥25 total strips tested (reusing `HIGH_VOLUME_THRESHOLD`) — a thin lot never gets a comparative claim built on noisy numbers, and never contributes noise to other lots' comparisons either.

**Scoring mechanics**: each axis (clarity/detection, interference resistance) is converted to a percentile rank against the eligible peer pool, then averaged into one composite percentile. Top ~30% → "performs better than most"; bottom ~30% → "has more weaknesses than most," naming which axis (or both) drove it; the middle 40% stays silent rather than overclaiming a marginal difference.

**A real calibration bug, found and fixed before shipping**: the first version used a naive percentile (fraction of peers strictly below this lot's score). With only ~7-11 substances and one or two dominant ones (e.g. diphenhydramine at ~60% commonality in the FTS test set), the interference-resistance score only takes a handful of distinct values, so most lots land in large tied clusters. Naive percentile ranking puts every tied lot at the *bottom* of its cluster (since "strictly below" doesn't count ties), which meant most lots systematically scored as having "weaknesses" and none scored as "better than most" — a real miscalibration, not a display bug, caught by inspecting actual output before pushing. Fixed with mid-rank tie handling in `percentileRank()`: ties split the difference between the ranks they span, landing a tied lot in the *middle* of its cluster. Confirmed against real FTS/XTS data before and after (see [log entry](log_test_strip_dashboard#2026-08-13-ingest--comparative-fit-for-use-scoring-condensed-summaries-expiration-awareness) for the actual before/after numbers).

## Sorting by overall performance and by expiration date (added 2026-08-13)

Two new options on the existing sort dropdown (both templates), replacing the old "fewest interferences flagged" option — redundant now that there's both the dedicated Interference Matrix view and this new performance sort:

- **"Sort: overall performance"** ranks lots by the composite score above (descending; lots with no score sort last). Each card shows a matching chip: "Better than most" / "Typical performance" / "Has weaknesses compared to most" / "Not enough strips tested for overall performance evaluation."
- **"Sort: expiration date"** puts not-yet-expired lots first (soonest-to-expire on top — these are the ones someone might actually be able to buy right now, and least for long), then lots with no recorded expiration, then expired lots (most-recently-expired first). Each card shows a matching chip: "Expires M/D/YYYY" / "Expired M/D/YYYY" / "Exp date not known."
  - **Implementation note — a real ordering bug, found and fixed before shipping**: the first version used one comparator encoding all three cases (future/past/unknown) with early-return branches. Manual tracing suggested it was a consistent total order, but Marya caught it live: no-expiration lots were "jumping the queue" instead of landing between the future and past groups. Rewritten as three independently-sorted buckets (future ascending, unknown alphabetical, past descending) concatenated together — provably correct by construction, since each bucket only ever compares like-with-like and the concatenation order is fixed. Lesson: a single comparator juggling multiple partition conditions is easy to get subtly wrong even when it looks right on paper; splitting into buckets sidesteps the whole class of bug.

## Highlighting high-volume lots

Lots with ≥25 total strips tested (`HIGH_VOLUME_THRESHOLD` in both templates; XTS sums the three true-positive panels + true-negative runs, FTS sums fentanyl + water runs) get a visibly thicker colored border and a small "N strips" badge on both the lot card and its drawer — a quick visual signal for which lots have enough data to be trustworthy versus which are still thin.

## See also

- [Architecture Overview](Architecture-Overview) — where this stage sits in the whole system
- [Result Reading Logic](Result-Reading-Logic) — why FTS and XTS classify results differently
- [Security Constraints](Security-Constraints) — the escaping the templates and `common.py` enforce
- [Design Notes](website) — historical rationale for the static, compute-from-raw design
- [Lot Checking Progress Tracker](Lot-Checking-Progress-Tracker) — extends this pipeline's output (new `by_level`/photo-`kind` fields) to feed a new page
