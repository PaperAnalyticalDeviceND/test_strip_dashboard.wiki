---
type: reference
up: "[[Target-Extension-Recipe]]"
related: ["[[Xylazine-Tester-Photo-Sheets]]", "[[Medetomidine-Dashboard-Plan]]", "[[Build-Pipeline]]", "[[Data-Sources]]", "[[Lot-Checking-Progress-Tracker]]"]
tags: [xylazine, xts, form-update, draft]
---

# Xylazine Dashboard, 2026 Form

On 2026-12-11 the xylazine (XTS) dashboard was switched from the 2025 data-entry form to the new "Xylazine Lot Characteristics 2026" form, and the page was opened as a DRAFT. Anita Amate is re-entering the validated data through the new form; until she has, the dashboard holds only the first test entry (Topaz lot DOAA2608004).

## Source

- Response sheet `1tNFIoefrNyWtAOhKNQEQJYEibgKOS5oxHGzYBnxPKZw` ("Xylazine Lot Characteristics 2026 (Responses)"), 148 columns. Column 0 is the timestamp, column 1 the email and column 2 the form's shared password; the builder never reads columns 1 and 2.
- Photo uploads land in per-question subfolders of one parent folder, `19wKCrcYNUyeXxf2OzzEdDoOoQgYDJCCsl40wxlAjgnm9_c6UxAELzPpcSBVKTAxT2vlQGnke` (checked 2026-12-11). The service account `id-dashboard-drive-reader` is a reader on that parent, which covers every subfolder. Photo columns fetched: 11 (packaging) and 59, 85, 111, 145, 146 (strips).
- The old 2025 sheet (75 records) is no longer read, so its data do not appear on the dashboard or in the progress tracker's xylazine lots until re-entered. The previous builder is in git history (before commit `743be6c`).

## How the new form differs

| | 2025 form | 2026 form |
|---|---|---|
| Layout | fixed column positions | columns found by header text; the build stops with an error if a block has the wrong size |
| Detection panels | 5 strips each, summed across submissions | 25 strips in one submission: 1000 ng/mL DI, 2500 ng/mL DI, 2500 ng/mL tap (in that order) |
| Water blanks | 1 strip | 3 strips |
| Interferents | 11 including MDMA | 10 (APRACLONI, CETIRI, CLONI, DIPHEN, KETA, LIDO, METH, PREMETH, ROMI, TIZA); MDMA was dropped because it never interfered |
| 0.7 and 0.2 mg/mL | separate blocks | one combined question; "Negative at 2.0 mg/mL" means the lower levels were skipped |
| Result wording | "Positive" or a 1-10 score | "Positive (test line intensity = 0)", "Faint test line (intensity = 1, 2, or 3)", "Negative (intensity 4-10)", "Did not test" |

Scoring is unchanged: no line (0) is detected, a faint line (1-3) reads positive but is counted as inconclusive, 4 or higher is a miss. "Negative at 2.0 mg/mL" and "Did not test" both count as not run, never as a tested negative, so a substance that was never tested shows as "not tested" (the page says, for example, "Not tested: Cetirizine"). The code for promethazine stays `PREMETH` internally (the page template and `completion_rules.py` key on it) although the sheet writes PROMETH.

## What changed in the repo

- `build_xts.py`: header-based `find_columns`, the new `parse_result`, three water blanks per submission, five strip-photo columns merged into the gallery, a warning when result wording is unrecognized.
- `completion_rules.py`: XTS panel of ten, true-negative minimum 3.
- `templates/xts_template.html`: "Not tested" wording for substances with no result (lot summary, lot card chip and drawer). The faint-line example photo that pops up on the word "inconclusive" is unchanged.
- `.github/workflows/weekly-update.yml`: the XTS fetch step uses the new sheet and the six photo columns.

## Draft status and how to release it

- `common.XTS_UNDER_CONSTRUCTION = True` keeps xylazine figures off the hub and the landing-page story and keeps the progress tracker from linking to the page.
- `common.XTS_DRAFT_PAGE = True` (added 2026-12-11) stops the workflow from replacing `xts.html` with the under-construction notice. The full page is published with a DRAFT watermark, a "Draft, under construction" banner and a noindex tag (same markings as `mts.html`), and the hub card links to it with the badge "Under construction". The standalone notice template `templates/xts_under_construction.html` is no longer used while the draft flag is on.
- To release: remove the watermark, banner and noindex from `templates/xts_template.html`; restore the live hub card (the `<!--XTS_LIVE-->` block); set `XTS_UNDER_CONSTRUCTION = False` and delete `XTS_DRAFT_PAGE`; push and rebuild.

## Things to watch

- The tracker's XTS completion rule now needs 25 strips per panel, 3 blanks, and a 2.0 mg/mL result for every one of the ten substances (with 0.7 and 0.2 mg/mL follow-ups only for substances positive or faint at 2.0 mg/mL). Cetirizine in the test entry was "Did not test", so the lot shows as incomplete.
- Intensity 0 now displays as "int. 0" in the lot chips; before, a flat "Positive" showed no intensity.
- `build_xts_from_csv.py` was written for the 2025 layout and is stale.
