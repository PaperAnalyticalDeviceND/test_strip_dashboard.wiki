---
type: reference
up: "[[Architecture-Overview]]"
extends: "[[Build-Pipeline]]"
related: ["[[Result-Reading-Logic]]", "[[Security-Constraints]]", "[[Automation]]"]
tags: [extension, new-target, recipe]
---

# Target Extension Recipe

What to copy and change to add a new target dashboard (medetomidine, benzodiazepines, nitazenes, or a multi-target strip). The lab has deliberately *not* built a generic config-driven parser yet: with only two real examples, a "generic" schema risks being generalized from fentanyl's shape and quietly wrong for the third target. Revisit that only once a third or fourth real sheet exists. See [Design Notes](website) §4.

## Start from XTS

Copy `build_xts.py` and `templates/xts_template.html`, not the FTS ones. `build_xts.py` is the more general of the two (multi-panel, intensity-aware) and is closer to what a new multi-panel target needs.

## What to change per target

1. **`COL = dict(...)`** — the 0-indexed column map. Verify every index against a fresh header row from the new sheet; do not assume it matches XTS. Columns are hardcoded on purpose (see [Build Pipeline](Build-Pipeline)).
2. **`SUBSTANCES` and `SUB_LABEL`** — the interference panel. Panels are chosen per target from what is structurally close and actually co-occurs (xylazine's panel is other alpha-2 agonists; fentanyl's is common cuts). Do not reuse another target's panel wholesale.
3. **Result classification** — adapt `parse_result()` / the panel logic to the new strip's encoding. Encoding differs by strip brand, not just by target. A drug *class* (benzos, nitazenes) needs several model molecules as a panel rather than one headline rate. See [Result Reading Logic](Result-Reading-Logic).
4. **Detection thresholds and sample conditions** — set by the product's own clinical/forensic relevance, not a shared scale. XTS compares DI vs hard tap water; a new target may or may not.
5. **Escape any new field** you render. This is mandatory. See [Security Constraints](Security-Constraints).
6. **Keep the HTML document skeleton intact** — `<!doctype html>`/`<head>` with `<meta charset>` and `<meta name="viewport" content="width=device-width, initial-scale=1">`/`<title>`, `<body>`...`</body></html>`. `xts_template.html` has this as of 2026-08-11; verify it's still there after copying, and check the result at an actual mobile width (not just a narrower desktop window) rather than assuming it. See [Build Pipeline](Build-Pipeline#every-template-needs-a-real-html-document-skeleton) — a prior version of both dashboard templates silently lacked this and rendered zoomed-out on phones for some time before it was caught.
7. **Run every date-like column through `excel_serial_to_dt()`**, not just the submission timestamp. The `expiration` column silently displayed as a raw serial number (`exp. 46298.0`) until 2026-08-11 because only the timestamp column was being converted; a new target's sheet may have its own expiration/date fields and the same gap will repeat unless checked. Verify by reading the actual built HTML, not just watching the build script exit cleanly — this class of bug produces a real-looking (if wrong) value, not a crash. See [Build Pipeline](Build-Pipeline#every-date-like-column-needs-excel_serial_to_dt-not-just-the-timestamp).

## Wire it into the hub

`build_hub.py` reads each dashboard's `const DATA.overall` to fill hub stat placeholders. To add a target's card:

- In `templates/hub_template.html`, promote the target's `.card.planned` block to an `<a class="card">` linking to `<target>.html`, and add `__<TARGET>_LOTS__` / `__<TARGET>_SUBS__` / rate placeholders to its stat row.
- In `build_hub.py`, add the matching `replacements` entries and a `_build/<target>.html` argument.

## Wire it into automation

In `.github/workflows/weekly-update.yml`, add a fetch step (`fetch_drive.py` with the new sheet ID and photo column) and a build step for the target, both **before** the `Build hub` step (the hub reads all just-built dashboards and must run last). See [Automation](Automation).

> Benzodiazepine (BTS) specifics and questions for the students: [Benzodiazepine Dashboard Plan](Benzodiazepine-Dashboard-Plan).

## Required on every page: the University disclaimer (2026-11-15)

Every lot checking dashboard page, including every future one (medetomidine, benzodiazepine, nitazene, carfentanil, any new target, tracker or stats page), must carry this note at the bottom, in the footer:

> These results are solely the responsibility of the Lieberman Lab and technical contributors to the lot checking project.  They do not represent the official views of the University of Notre Dame.

It is a bold highlighted box (`<p class="disclaimer" role="note">` with a `.disclaimer` rule in the page's CSS), placed as the last element of the page's footer. It is currently on the hub, FTS, XTS, lot progress tracker, methodology, data use, and stats pages (dashboard v1.10, `templates/*_template.html`). When you copy `templates/xts_template.html` to start a new target, keep the box and its CSS rule; if you add any new standalone page or template, add them there too. Marya asked for this on 2026-11-15; the wording is hers and should not be edited without asking.

## Open design questions for the next target (BTS / MTS)

Decide these with Marya *before* building the third dashboard, not after; each is a place where FTS and XTS currently differ.

- **Bar colours do not match between FTS and XTS (noted 2026-10-02, accepted for now).** FTS bars are a single fill coloured green / amber / red by fixed cutoffs (`FEN_CUTS = [95, 80]`, `WAT_CUTS = [99, 90]` in `fts_template.html`; a legend above the lot cards is generated from them). XTS bars are three-part (detected / inconclusive / missed) in a blue / lavender / slate palette chosen to be colour-blind-safe, with no green/red meaning. A third dashboard forces a choice: keep two visual languages, move FTS to the three-part palette once FTS records faint-line intensity, or define one shared scheme. Marya also asked to be asked about the palette when the next drug is built.
- **How to score faint lines.** FTS records only Positive / Negative (no intensity) and counts any visible line as a negative result; XTS records 1-10 intensity and calls 1-3 "inconclusive". Ask whether the new form collects intensity. The FTS rule is on hold pending Marya's talk with students. See [Result Reading Logic](Result-Reading-Logic).
- **Overview band and landing-page story.** Each dashboard has an "at a glance" band (`renderGlance()`, computed from the page's own `DATA`) with hand-written verdict thresholds and chip wording that differ per target; the hub's "What we've found so far" story (`build_hub.py` placeholders `__STORY_*__`) names FTS and XTS explicitly. A new target needs its own band and a line in the story.
- **Status cutoffs are judgment calls**, not taken from a standard. Say so on the methodology page if they are reused.

## See also

- [Build Pipeline](Build-Pipeline) — the modules and invariants you are extending
- [Result Reading Logic](Result-Reading-Logic) — per-target classification differences
- [Interference Matrix Sort](Interference-Matrix-Sort) — the per-substance sort UI a new target inherits automatically
- [Security Constraints](Security-Constraints) — escaping obligations for new fields
- [Automation](Automation) — adding fetch/build steps to the workflow
- [Design Notes](website) — why the generic parser is deliberately deferred
- [Lot Checking Progress Tracker](Lot-Checking-Progress-Tracker) — reuses this page's hardcoded-per-strip-type convention for its own completion-rules config
