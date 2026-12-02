---
type: reference
up: "[[Target-Extension-Recipe]]"
related: ["[[Result-Reading-Logic]]", "[[Build-Pipeline]]", "[[Lot-Checking-Progress-Tracker]]", "[[Benzodiazepine-Dashboard-Plan]]"]
tags: [medetomidine, mts, new-target, data-source, open-questions]
---

# Medetomidine Dashboard (MTS) Plan

Status 2026-12-01: a **draft dashboard is built and live** (watermarked DRAFT, labeled "under construction", linked from the hub), built from the first test submission plus the 7 published 2025 lots. See [Draft dashboard](#draft-dashboard-built-2026-12-01) below. Earlier status (2026-11-13): sheet reviewed, published 2025 data transcribed, first twelve questions answered, racemic target and citation-as-submitter decided. Modeled on the xylazine dashboard (`build_xts.py`, `templates/xts_template.html`), per [Target Extension Recipe](Target-Extension-Recipe).

## Draft dashboard (built 2026-12-01)

Live at https://padproject.info/test_strip_dashboard/mts.html as a **DRAFT**: a diagonal DRAFT watermark and a "Draft, under construction" banner are on the page, the page asks search engines not to index it, and the hub card for Medetomidine links to it but is labeled "Under construction". These marks stay until Marya approves the dashboard.

### What was built

- **`build_mts.py`**: finds the form's columns by header text (`find_columns`) and stops with an error if a block has the wrong size (25 strips at 500 and at 1000 ng/mL, 3 water blanks, 11 interferents at 2.0 and at 0.2 mg/mL). It never reads the email and shared-password columns. The photo columns are 11, 59, 85 and 111; the build prints them, and the workflow's `--photo-column` values must match.
- **`templates/mts_template.html`**: generated once from the XTS template and then edited by hand (the generating script was not kept, so edit the template directly). Two detection panels (500 and 1000 ng/mL, DI water), no tap-water comparison, no 0.7 mg/mL level, a "still to do" list per lot, and the published-study lots.
- **`completion_rules.py`**: an `MTS` entry (25 strips at each concentration, at least 3 water blanks, the 11 interferents, 2.0 mg/mL with a 0.2 mg/mL follow-up).
- **Workflow** (`weekly-update.yml`): fetch and build steps for the medetomidine sheet, and `git add mts.html` in the publish step.
- **Hub**: the Medetomidine card is now a link (badge "Under construction", button "Dashboard under construction (draft)").

### How results are read

- The form's cells are phrases: "Positive (test line intensity = 0)" and "Negative (intensity 4-10)" (the interferent blocks write "intensity = 4-10"). The parser takes the lowest number in a cell: 0 is a positive with no test line (detected), 1-3 a faint line (inconclusive), 4 and above a miss or negative. A cell with only the word "Negative" is a clear negative; "Invalid" and "Did not run" are excluded. The wording for faint and invalid choices has not been seen yet; the build prints a WARNING listing any wording it does not recognize.
- For interference, a faint line still counts as a flagged result (as in XTS).
- **"Not tested" is never worded as "no false positive."** Each lot summary says which concentrations were actually run for each substance, and substances never run are listed as not tested. Per lot, "still to do" lists a substance with no 2.0 mg/mL result, and a substance that was positive or faint at 2.0 mg/mL with no 0.2 mg/mL follow-up. A clean result at 2.0 mg/mL needs no follow-up.

### Published 2025 lots (racemic medetomidine only)

The 7 lots from Amate and Lieberman (Harm Reduct J 2025) appear as "Published study" lots, with the article as submitter, and are kept out of the pooled rates and the summary band. Marya's rule (2026-12-01): only racemic medetomidine at the dashboard's own conditions, 500 and 1000 ng/mL in DI water; nothing for pure dexmedetomidine or levomedetomidine, tap water, temperature or 2500 ng/mL. The data are in `historical/mts_hrj_2025.json`.

- **Interference:** the 2 mg/mL results for the 8 panel substances the article tested (not caffeine, methamphetamine or quinine; those show as not tested). Only detomidine was tested lower: 0.2 mg/mL on DOAB24080502, DOAB24100900 and DOAB24100902 (SI Table S2), positive on all three. Every other substance was run once at 2 mg/mL, so nothing below 2 mg/mL is known for them.
- **Detection:** shown for the four lots sold as "Medetomidine" only. The limit of detection (LOD, lowest concentration at which all 3 replicate strips read positive; SI Table S1) in DI water is 1200 ng/mL for DOAB24080502, 2000 for DOAB24100900, 700 for MTM25050002 and 1000 for MTM24120002. At 1000 ng/mL that gives "all 3 detected" for MTM25050002 and MTM24120002 and "not all 3 detected" for the other two. At 500 ng/mL only MTM25050002 has a data point in Figure 2 (0% positive, read by eye from the figure, so check it against the authors' raw data before quoting); the other three show "not reported".
- **Not shown:** the three lots labeled "Dexmedetomidine" (DOAB24100902, DOAB25060002, DOAB25040024), because their LODs were measured with pure dexmedetomidine. They carry interference results only.

### Photos and Drive access

The service account `id-dashboard-drive-reader` must be able to read the form's upload folders, not just the sheet. Sharing the response sheet alone, or one question's subfolder, left every photo as "not found" (404). Sharing the parent folder "Medetomidine Lot Testing 2026 (File responses)" with the account as a Viewer (2026-12-01) fixed it and covers future uploads.

### Draft flag and how to release it

- `common.MTS_DRAFT = True` keeps the progress tracker from linking to the page. `build_progress.py` accepts the built `mts.html` as an optional sixth argument, but the workflow does not pass it yet, so medetomidine lots still show as "testing status not yet supported" in the tracker.
- To release: remove the DRAFT watermark, banner, CSS block and the noindex tag from `templates/mts_template.html`; turn the hub card into a live card with stats (`__MTS_*__` placeholders in `build_hub.py`); pass `mts.html` to `build_progress.py` in the workflow; set `MTS_DRAFT = False`; push and rebuild.
- The only submission so far is a test entry (Instanosis lot MEDCK3, entered 2026-12-01). It shows on the live draft until real submissions arrive.

## Source

- **Current sheet (from 2026-11-13 17:01):** "Medetomidine Lot Testing 2026 (Responses)", ID `1koQILquq7Wv_JxY2u-FDOSajGvdroeBv1NNXitGvaCo` (owner mlieberm@nd.edu). The form was re-linked to this new sheet, and the build's service account `id-dashboard-drive-reader` is already a Reader on it. The weekly workflow now fetches it (first run 2026-12-01). Superseded sheets with the same title, ignore: `1GpXdtvpK6ZtG_naGTwsMNUzsAJFoxXjhIda6j532ZlQ` (the first one, 114 columns, still lists cetirizine), `17d502wXRFGIsjHfuJjXEM1r9wzPXa3cjN6tfnQiRLEg`, and `1QfOc3mbVpTx8lPY1fx9qOQvfND2C7W6pxEb6Fq7AFi4` (trash). The CI secret/config that will point at the sheet must use the current ID.
- Form: "Medetomidine Lot Testing 2026", ID `1yn8-w2z1D-CzAec0dsbZI8pdgwdQqb9XN22CV6wNHhE` (the Drive connector cannot read form definitions, so answer choices are unknown).
- As of 2026-11-13 the sheet had a header row and **no responses**; the first test submission arrived 2026-12-01 and confirmed this layout: 113 columns, **levamisole present (`LEVAM`) and cetirizine gone** (checked 2026-11-13, the panel is the 11 substances listed under Decisions). Detomidine now sits in alphabetical order within the interferent block instead of being appended after the notes, and the three extra packaging features moved up into the packaging block, so the layout is contiguous. The form can still change, so the MTS builder should find columns by their header label (the text inside `[...]`, e.g. `DETOM 2 mg/mL`) instead of fixed positions; the 25 strip columns in each true-positive block are labeled only `Strip 1`..`Strip 25`, so those two blocks must be told apart by position (500 ng/mL block first, then the photo column, then 1000 ng/mL). Column 1 is the tester's email address and must never be published.

## Column layout (0-indexed, from the 2026-11-13 17:01 header)

| Columns | Content |
|---|---|
| 0-10 | Timestamp, email (private), password (private), name, affiliation, two Funding/COI questions, brand, lot, expiration, how obtained (same as XTS) |
| 11 | Packaging photos (up to 5 files) |
| 12-24 | Packaging features present (brand, manufacturer, identified as medetomidine, limit of detection stated, lot, expiration, desiccant, scoop, water tool, storage temperature, strip labeled MED/MTO, which end to dip, max dip line) |
| 25-33 | Directions for use (foil directions, QR code, sample prep, dip time, earliest and latest read time, reading guide orientation, positive/negative/invalid shown, faint line shown) |
| 34-58 | True positive, **500 ng/mL** medetomidine HCl, **25 strips**, intensity 0-10 |
| 59 | Photo, 500 ng/mL results |
| 60-84 | True positive, **1000 ng/mL**, **25 strips** |
| 85 | Photo, 1000 ng/mL results |
| 86-88 | True negative in DI water, **3 strips** |
| 89-99 | Interferents at **2.0 mg/mL**, one strip each: caffeine, diphenhydramine, detomidine, *ketamine, levamisole, lidocaine, *methamphetamine, promethazine, quinine, romifidine, tizanidine (11) |
| 100-110 | Same eleven at **0.2 mg/mL**, only for any substance positive or faint at 2.0 |
| 111 | Photo, DI water and interference strips |
| 112 | Notes |

## Differences from XTS that drive the design

| | XTS (xylazine) | MTS (medetomidine) |
|---|---|---|
| True-positive conditions | 3 (2500 DI, 2500 hard tap, 1000 DI), 5 strips each per submission | **2 (500 DI, 1000 DI), 25 strips each per submission**; all DI water, no tap comparison |
| True negative | 1 strip, water | **3 strips**, DI water |
| Interferents | 11 at 3 levels (2.0, 0.7, 0.2 mg/mL) | **11 at 2 levels (2.0, and 0.2 only as follow-up)**; no 0.7 level; caffeine, quinine and detomidine are new, MDMA, clonidine and apraclonidine are gone |
| Photo columns | 2 (10, 71) | **4 (11, 59, 85, 111)** |
| Packaging/directions checklists | not read by the build | present in the form (cols 12-33) |

## Build plan (done 2026-12-01; see Draft dashboard above)

1. **`build_mts.py`** copied from `build_xts.py`: new `COL`, panels `TP_500_DI = 32..56`, `TP_1000_DI = 58..82`, `TN_WATER = 84..86`, 10-substance `SUBSTANCES`/`SUB_LABEL` (11 substances; DETOM last), explicit `HI`/`LO` column lists because DETOM is not contiguous (drop `MED`), 4 photo columns. Reuse `parse_result()` once the cell encoding is confirmed. Run every date column through `excel_serial_to_dt()`.
2. **`templates/mts_template.html`** copied from the XTS template: two detection conditions instead of three, drop the hard-tap comparison and the 0.7 mg/mL level from the matrix and lot drawers, the v1.7 summary rules (verdict, detection "500 and 1000 ng/mL in DI water", water false positive as a serious flaw, interferents below 2 mg/mL, expiration last; tester sentences addressed to Claude), structure thumbnails for caffeine and quinine, a medetomidine faint-line example photo for the popover, an "at a glance" band with its own thresholds.
3. **`completion_rules.py`**: add an `MTS` entry (targets 500 and 1000 DI, true negative, 11 interferents, `hi_mg` 2.0, `follow_up_mgs` [0.2]); `build_progress.py` then computes status for the 7 MTS lots now shown as "testing status not yet supported" (AllTest x3, BTNX, Wisebatch, plus rows entered with brand "Afton Mosley" and "Medetomidine").
4. **Hub**: promote the existing "Medetomidine (Planned)" card to a live card, add `__MTS_*__` placeholders and a line in the landing-page story; methodology page note.
5. **Workflow**: fetch step with the sheet ID and `--photo-column 11 59 85 111` (the earlier 57/83/107 was a miscount), build step before the hub step; extend `build_hub.py` and `build_progress.py` arguments.
6. **Verify** with a test submission, then a dry run, then live. The parser cannot be tested without at least one response row.

## Published 2025 data (Harm Reduction Journal)

Marya supplied the open-access article (Amate and Lieberman, "Chiral sensitivity of medetomidine lateral flow immunoassay test strips", HRJ 2025, doi 10.1186/s12954-025-01387-6) and asked for its lot data to be imported. Transcribed to `historical/mts_hrj_2025.json` in the repo (commit `a215df0` on the unpushed branch `mts-plan`): the 7 lots (Table 1), the per-lot results for 16 substances at 2 mg/mL (Table 2, 112 cells), and the per-lot enantiomer response (Figure 4, read from the dot grid).

- **Lots:** BTNX (sold as Rapid Response) DOAB24080502, DOAB24100900 (early lots), DOAB24100902, DOAB25060002, DOAB25040024 (redesigned, labeled "dexmedetomidine"); WiseBatch (made by W.H.P.M.) MTM25050002 and MTM24120002. Four of them are already in the lot-intake tracker, under inconsistent brands: DOAB24080502 as "BTNX", DOAB24100900 as "Medetomidine", MTM24120002 under a tester's name, MTM25050002 as "Wisebatch".
- **What it confirms about scoring:** the article's "Neg-N" notation is the XTS convention: a visible line of intensity N (1-10) is a negative; Neg-1 to Neg-3 is a faint line that "might be misread as a false positive"; Pos is no line. Per the manufacturers' directions any visible line, however faint, counts as negative.
- **Results worth showing:** detomidine reads positive on all 7 lots at 2 mg/mL (and still positive at 0.07 mg/mL on the three tested BTNX lots; gone at 0.02); levamisole gives faint lines (Neg-2 to Neg-4) on all 7; every other substance reads a clear negative (Neg-4 or stronger), water Neg-9 on all lots. Detomidine is a different molecule from medetomidine, so these are observed results, not a design property (Marya, 2026-11-13); it is an ordinary interferent in the dashboard.
- **New lot-level fact: chiral response.** Early BTNX lots need both enantiomers present (negative for pure dex or pure levo); the redesigned BTNX "dexmedetomidine" lots respond to dex; the WiseBatch lots respond to dex and are negative to pure levo. Nothing in the 2026 form records this, so it would be a per-lot tag on the dashboard.
- **Not in the article's tables (plotted only or in the SI):** per-lot limits of detection in DI and tap water and at 5 and 38 °C (Figures 2 and 3; range 500-2000 ng/mL in DI water), detomidine lowest-positive concentrations (SI Table S2), the full dex:levo grid (SI Table 4). Not transcribed from graphs. The SI is `Supplemental Information MTS chiral sensitivity.docx` in the paper's Documents folder.
- **Discrepancy:** the Methods paragraph says WiseBatch lot "MTM24100902"; Table 1, Table 2 and the figures say MTM24120002. The file uses MTM24120002.
- **Submitter:** each published lot carries the article citation as its submitter; merging with 2026 results for the same lot comes later.
- **Different protocol from the 2026 form:** one strip per substance at 2 mg/mL, no 25-strip detection runs, no 0.2 mg/mL follow-up, so these lots would carry a "published study" label and stay out of the fit score (the 25-strip rule already excludes them).

## Decisions (Marya, 2026-11-13)

1. **Cell values.** A strip cell can hold 0-10, "Negative", "Invalid" or "Did not run". The parser must treat "Negative" as a clear negative with no intensity, "Invalid" as excluded from counts, "Did not run" as not run. The exact strings should be checked against a real response row.
2. **Direction and thresholds.** Same as XTS: 0 or no line = detected, 1-3 = inconclusive (faint), higher = negative. Confirmed by the 2025 article's "Neg-N" convention.
3. **Asterisks** on ketamine and methamphetamine mean the substance is a controlled substance, which affects handling in the lab only. Not relevant to the dashboard (drop the `*` from labels).
4. **Interference follow-up.** The missing 0.7 mg/mL level is intentional: a substance negative at 2.0 mg/mL is not rerun at a lower concentration. Blanks must be told apart: (a) blank at 0.2 because the 2.0 result was clean is complete; (b) a substance positive or faint at 2.0 with no 0.2 result is a **follow-up still to do**; (c) a substance blank or "Did not run" at 2.0 (for example unavailable for testing) is **still to be tested**. The lot tracking dashboard should list (b) and (c) per lot as "still needs to be tested".
5. **25 strips.** One submission holds all 25 strips at each concentration; completion target stays 25 per concentration. Pooling testers per lot is fine.
6. **True negatives.** 3 per submission; the tracker's minimum drops from 5 to 3. A positive in water is still a "serious flaw" in the summary.
7. **Dual strips.** `DSG Fentanyl/Medetomidine` (D2507259) will be retested for this dashboard, reporting only the medetomidine line. A later dashboard will link the data for dual and multi-strip products.
8. **2025 data.** Import where possible (done as `historical/mts_hrj_2025.json`).
9. **Packaging and directions.** Show the packaging and directions checklists as their own lot-drawer section (separate from the performance summary), and add filters for "good" versus "bad" packaging and directions.
10. **Palette and glance cutoffs.** Reuse the XTS colours for positive, inconclusive and negative, and the XTS at-a-glance band.
11. **Name, URL and photo columns:** to be decided once real data is in the sheet.
12. **Intake sheet** brand cleanup (a tester's name and the generic "Medetomidine" as brands): Marya will look at it.
13. **Interferent panel (revised).** Cetirizine removed and levamisole added to the form; planned panel: caffeine, diphenhydramine, ketamine, lidocaine, methamphetamine, promethazine, quinine, romifidine, tizanidine, detomidine, levamisole (11). Detomidine is an ordinary interferent (no special treatment).
14. **Racemic target.** The dashboard tests racemic medetomidine HCl (500 and 1000 ng/mL in DI water) and must say so on the page and in the summary wording; the article's enantiomer findings apply to the 7 published lots.
15. **Packaging and directions quality:** deferred ("we'll deal with it later"); decision 9's section and filters wait for a definition of good and bad.
16. **Published lots:** the article citation is the submitter; merge with 2026 data for the same lot later.

### What the decisions change in the build

- Parser: `parse_result()` gains a `negative` kind (reads as a clear negative); everything else follows XTS. HI and LO column lists are explicit (DETOM is columns 112 and 113).
- `completion_rules.py` MTS entry: targets 500 and 1000 DI (25 each), true negative min 3. The current rule only asks for a follow-up when a substance was positive at `hi_mg`; MTS also needs "every substance has a 2.0 mg/mL result". Decide whether that stricter rule applies to FTS and XTS too (it would change their completion counts).
- Progress tracker and dashboard: a per-lot "still to test" list (cases b and c above).
- Lot drawer: new Packaging and directions section, plus two filters on the lot list. The filters need a definition of "good" and "bad" (see questions below).
- Controlled-substance asterisks stripped from the 2.0 and 0.2 labels in the header-to-key mapping.

## Tester photo sheets

A three-page Word template, `docs/mts_strip_photo_sheets.docx`, committed on the `mts-plan` branch of the main repo (`b8b432a`, pushed). Testers tape the strips onto it and photograph the whole page for the form's photo upload fields (500 ng/mL, 1000 ng/mL, and the DI water + interference photo).

- **Page 1:** 25 strips at 500 ng/mL racemic medetomidine HCl in DI water, positions numbered 1-25 (match `Strip 1`..`Strip 25` in the form). **Page 2:** the same at 1000 ng/mL. **Page 3:** 3 DI water blanks, then 11 interferences at 2.0 mg/mL, then the same 11 at 0.20 mg/mL (marked follow-up only), in the form's order: CAFFEINE, DIPHEN, DETOM, *KETA, LEVAM, LIDO, *METH, PROMETH, QUININE, ROMI, TIZA. That is 25 positions per page.
- **Header on every page:** "MEDETOMIDINE test strips" plus boxes for brand, lot number, expiration date, date tested, tester name or initials.
- **Per position:** label, shaded dashed tape box 4.0 in tall (strips are at most 4 in long, 3-5 mm wide), an empty box for the test line intensity (0-10), and tick boxes Inv (invalid, control line did not develop) and Neg (negative).
- **Print layout:** US Letter landscape; 0.5 in margins on the two short sides and on the top, 1.0 in on the bottom. The instructions (and, on page 3, the substance key) are printed in the footer, inside the 1.0 in margin.
- **Assumptions to revisit:** the instructions say to tape strips "dip end down" (my assumption, not a lab rule); the 1.0 in margin is on the bottom (could be the top). If the form's interferent panel changes, page 3 labels and key must be edited by hand, since the template is not generated from the sheet.
- Built with python-docx and checked by opening it in Word and exporting to PDF (3 pages). The generator script was in a temporary scratchpad and is not kept; edit the .docx directly.

## Still open

Resolved 2026-12-01: **brand** is used exactly as testers enter it (a published lot keeps "BTNX (Rapid Response)" or "WiseBatch" unless a form lot has the same lot number, in which case the form's brand wins); **substances only in the article** are left out; the **chiral-response tag** is dropped (racemic only); the **page** is `mts.html` with photo columns 11, 59, 85, 111; the strict completion rule (every substance needs a 2.0 mg/mL result) is already how `completion_rules.py` works for every strip type.

1. **Faint-line, invalid and did-not-run wording:** only "Positive (0)" and "Negative (4-10)" have been seen. Check the parser against the first real submission that uses the others.
2. **The test row:** hide or replace it before release.
3. **Tracker:** pass `mts.html` to the progress tracker when the dashboard is released.
4. **Hub card:** live stats and a line in the landing-page story at release.
5. **Display extras:** structure thumbnails for caffeine, detomidine and quinine, and a medetomidine example photo for the faint-line popover (it currently shows a xylazine strip and says so).
6. **Packaging and directions quality:** deferred, with the lot-drawer section and filters (decision 9).
7. **Multi-strip note** on the DSG fentanyl/medetomidine strip: only the medetomidine line is reported here.
8. **SI Tables S3 and S4** (enantiomer mixtures) are not used, by the racemic-only rule.

## See also

- [Target Extension Recipe](Target-Extension-Recipe), [Result Reading Logic](Result-Reading-Logic), [Lot Checking Progress Tracker](Lot-Checking-Progress-Tracker), [Benzodiazepine Dashboard Plan](Benzodiazepine-Dashboard-Plan)
