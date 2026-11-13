---
type: reference
up: "[[Target-Extension-Recipe]]"
related: ["[[Result-Reading-Logic]]", "[[Build-Pipeline]]", "[[Lot-Checking-Progress-Tracker]]", "[[Benzodiazepine-Dashboard-Plan]]"]
tags: [medetomidine, mts, new-target, data-source, open-questions]
---

# Medetomidine Dashboard (MTS) Plan

Status 2026-11-13: sheet reviewed (re-checked the same day after detomidine was added), published 2025 data transcribed, plan drafted, questions open. Nothing built. Modeled on the xylazine dashboard (`build_xts.py`, `templates/xts_template.html`), per [Target Extension Recipe](Target-Extension-Recipe).

## Source

- Sheet: "Medetomidine Lot Testing 2026 (Responses)", ID `1GpXdtvpK6ZtG_naGTwsMNUzsAJFoxXjhIda6j532ZlQ` (owner mlieberm@nd.edu, created 2026-11-13). The build's service account is already a Reader (checked in the permission list; no CI fetch run yet). A second sheet with the same title (`1QfOc3mbVpTx8lPY1fx9qOQvfND2C7W6pxEb6Fq7AFi4`) is in the trash; ignore it.
- Form: "Medetomidine Lot Testing 2026", ID `1yn8-w2z1D-CzAec0dsbZI8pdgwdQqb9XN22CV6wNHhE` (the Drive connector cannot read form definitions, so answer choices are unknown).
- The sheet had a header row and **no responses** at review time: 114 columns (112, plus `DETOM 2 mg/mL` and `DETOM 0.2 mg/mL` that Marya added later the same day). Every column index below comes from that header and must be re-checked against a real response row.

## Column layout (0-indexed, from the header)

| Columns | Content |
|---|---|
| 0-10 | Timestamp, email, password, name, affiliation, two Funding/COI questions, brand, lot, expiration, how obtained (same as XTS) |
| 11 | Packaging photos (up to 5 files) |
| 12-21 | Packaging features present (brand, manufacturer, labeled medetomidine, limit of detection stated, lot, expiration, desiccant, scoop, water tool, storage temperature) |
| 22-31 | Directions for use (foil directions, QR code, sample prep, 1-2 mg/mL range, dip time, earliest and latest read time, reading guide orientation, positive/negative/invalid shown, faint line shown) |
| 32-56 | True positive, **500 ng/mL** medetomidine HCl, **25 strips**, intensity 0-10 |
| 57 | Photo, 500 ng/mL results |
| 58-82 | True positive, **1000 ng/mL**, **25 strips** |
| 83 | Photo, 1000 ng/mL results |
| 84-86 | True negative in DI water, **3 strips** |
| 87-96 | Interferents at **2.0 mg/mL**, one strip each: caffeine, cetirizine, diphenhydramine, *ketamine, lidocaine, *methamphetamine, promethazine, quinine, romifidine, tizanidine |
| 97-106 | Same ten at **0.2 mg/mL**, only for any substance positive or faint at 2.0 |
| 112, 113 | **Detomidine** (DETOM) at 2.0 and at 0.2 mg/mL, appended after the packaging columns, so the interferent column lists are not contiguous (`HI = 87-96 + 112`, `LO = 97-106 + 113`) |
| 107 | Photo, DI water and interference strips |
| 108 | Notes |
| 109-111 | Three packaging features added after the notes column: labeled as medetomidine, indicates which end to dip, max dip line present |

## Differences from XTS that drive the design

| | XTS (xylazine) | MTS (medetomidine) |
|---|---|---|
| True-positive conditions | 3 (2500 DI, 2500 hard tap, 1000 DI), 5 strips each per submission | **2 (500 DI, 1000 DI), 25 strips each per submission**; all DI water, no tap comparison |
| True negative | 1 strip, water | **3 strips**, DI water |
| Interferents | 11 at 3 levels (2.0, 0.7, 0.2 mg/mL) | **11 at 2 levels (2.0, and 0.2 only as follow-up)**; no 0.7 level; caffeine, quinine and detomidine are new, MDMA, clonidine and apraclonidine are gone |
| Photo columns | 2 (10, 71) | **4 (11, 57, 83, 107)** |
| Packaging/directions checklists | not read by the build | present in the form (cols 12-31, 109-111) |

## Build plan

1. **`build_mts.py`** copied from `build_xts.py`: new `COL`, panels `TP_500_DI = 32..56`, `TP_1000_DI = 58..82`, `TN_WATER = 84..86`, 10-substance `SUBSTANCES`/`SUB_LABEL` (11 substances; DETOM last), explicit `HI`/`LO` column lists because DETOM is not contiguous (drop `MED`), 4 photo columns. Reuse `parse_result()` once the cell encoding is confirmed. Run every date column through `excel_serial_to_dt()`.
2. **`templates/mts_template.html`** copied from the XTS template: two detection conditions instead of three, drop the hard-tap comparison and the 0.7 mg/mL level from the matrix and lot drawers, the v1.7 summary rules (verdict, detection "500 and 1000 ng/mL in DI water", water false positive as a serious flaw, interferents below 2 mg/mL, expiration last; tester sentences addressed to Claude), structure thumbnails for caffeine and quinine, a medetomidine faint-line example photo for the popover, an "at a glance" band with its own thresholds.
3. **`completion_rules.py`**: add an `MTS` entry (targets 500 and 1000 DI, true negative, 11 interferents, `hi_mg` 2.0, `follow_up_mgs` [0.2]); `build_progress.py` then computes status for the 7 MTS lots now shown as "testing status not yet supported" (AllTest x3, BTNX, Wisebatch, plus rows entered with brand "Afton Mosley" and "Medetomidine").
4. **Hub**: promote the existing "Medetomidine (Planned)" card to a live card, add `__MTS_*__` placeholders and a line in the landing-page story; methodology page note.
5. **Workflow**: fetch step with the sheet ID and `--photo-column 11 57 83 107`, build step before the hub step; extend `build_hub.py` and `build_progress.py` arguments.
6. **Verify** with a test submission, then a dry run, then live. The parser cannot be tested without at least one response row.

## Published 2025 data (Harm Reduction Journal)

Marya supplied the open-access article (Amate and Lieberman, "Chiral sensitivity of medetomidine lateral flow immunoassay test strips", HRJ 2025, doi 10.1186/s12954-025-01387-6) and asked for its lot data to be imported. Transcribed to `historical/mts_hrj_2025.json` in the repo (commit `a215df0` on the unpushed branch `mts-plan`): the 7 lots (Table 1), the per-lot results for 16 substances at 2 mg/mL (Table 2, 112 cells), and the per-lot enantiomer response (Figure 4, read from the dot grid).

- **Lots:** BTNX (sold as Rapid Response) DOAB24080502, DOAB24100900 (early lots), DOAB24100902, DOAB25060002, DOAB25040024 (redesigned, labeled "dexmedetomidine"); WiseBatch (made by W.H.P.M.) MTM25050002 and MTM24120002. Four of them are already in the lot-intake tracker, under inconsistent brands: DOAB24080502 as "BTNX", DOAB24100900 as "Medetomidine", MTM24120002 under a tester's name, MTM25050002 as "Wisebatch".
- **What it confirms about scoring:** the article's "Neg-N" notation is the XTS convention: a visible line of intensity N (1-10) is a negative; Neg-1 to Neg-3 is a faint line that "might be misread as a false positive"; Pos is no line. Per the manufacturers' directions any visible line, however faint, counts as negative.
- **Results worth showing:** detomidine reads positive on all 7 lots at 2 mg/mL (and still positive at 0.07 mg/mL on the three tested BTNX lots; gone at 0.02); levamisole gives faint lines (Neg-2 to Neg-4) on all 7; every other substance reads a clear negative (Neg-4 or stronger), water Neg-9 on all lots.
- **New lot-level fact: chiral response.** Early BTNX lots need both enantiomers present (negative for pure dex or pure levo); the redesigned BTNX "dexmedetomidine" lots respond to dex; the WiseBatch lots respond to dex and are negative to pure levo. Nothing in the 2026 form records this, so it would be a per-lot tag on the dashboard.
- **Not in the article's tables (plotted only or in the SI):** per-lot limits of detection in DI and tap water and at 5 and 38 °C (Figures 2 and 3; range 500-2000 ng/mL in DI water), detomidine lowest-positive concentrations (SI Table S2), the full dex:levo grid (SI Table 4). Not transcribed from graphs. The SI is `Supplemental Information MTS chiral sensitivity.docx` in the paper's Documents folder.
- **Discrepancy:** the Methods paragraph says WiseBatch lot "MTM24100902"; Table 1, Table 2 and the figures say MTM24120002. The file uses MTM24120002.
- **Different protocol from the 2026 form:** one strip per substance at 2 mg/mL, no 25-strip detection runs, no 0.2 mg/mL follow-up, so these lots would carry a "published study" label and stay out of the fit score (the 25-strip rule already excludes them).

## Open questions (answer before building)

1. **Cell encoding.** What can a strip cell contain: 0-10 only, or also "Negative", "Invalid", "Did not run"? The form definition is unreadable from here; one test submission (or a screenshot of the form's choices) settles it.
2. **Direction and thresholds.** In XTS a line that is absent or faint counts as detected (0 = clear detection, 1-3 = faint/inconclusive, higher = line present). Does the same hold for the medetomidine strips and the 0-10 scorecard, with the same 1-3 "faint" band?
3. **The asterisks** on `*KETA` and `*METH` in the interference columns: what do they mean, and should the dashboard show anything for them?
4. **0.2 mg/mL follow-up.** Blank at 0.2 means "not run because the 2.0 mg/mL strip was clean". Treat a blank as "not characterized", never as a negative, as XTS does? And is there deliberately no 0.7 mg/mL level?
5. **25 strips per submission.** Is one submission expected to hold all 25 strips per concentration (blank for strips not run), and is 25 per concentration the completion target as in the tracker? Pool several testers' submissions per lot as XTS does, or also show per-tester results?
6. **True negatives.** 3 strips per submission: should the tracker's true-negative minimum change from 5 to 3? A positive on DI water stays a "serious flaw" in the summary?
7. **Dual-analyte strips.** `DSG Fentanyl/Medetomidine` (lot D2507259) is currently in the FTS data. Will it also be tested here, and how should a dual strip appear (XTS notes say "results are described just for the xylazine test line")? Same question for 4-in-1 panels such as Survive Sentinel.
8. **Published 2025 lots (answered: import).** Open details: show them as separate "published study" lots, or merge a lot with its 2026 data when both exist? Should the dashboard use the brand "Rapid Response" (used by XTS and FTS) or "BTNX" (used in the article and the intake tracker) for DOAB lots? Add the SI limit-of-detection and detomidine tables too?
9. **Packaging and directions checklists** (cols 12-31, 109-111). Show them in the lot drawer, summarize them on a card, or only store them? XTS and FTS read none of them.
10. **Palette and cutoffs.** Reuse XTS's three-part colour-blind-safe bars (detected, inconclusive, missed)? Marya asked to be asked about the palette for each new target. Reuse XTS's "at a glance" verdict cutoffs or set new ones?
11. **Naming.** Page name and URL (`mts.html`, "Medetomidine (MTS)"), and which of the four photo columns count as "strip" photos in the gallery.
12. **Detomidine.** It is a designed cross-reactant (positive on every lot at 2 mg/mL; the authors call it "a feature, not a bug"). If it counts as an ordinary interferent it will head every lot's interferent sentence and lower every lot's fit score. Show it separately as an expected cross-reactant? Same for the summary and the interference matrix.
13. **Substances only in the article.** Levamisole (faint lines on every lot), xylazine, clonidine, dextromethorphan, heroin, tar heroin and fentanyl citrate were tested in 2025 but are not in the 2026 panel; caffeine, quinine and methamphetamine are in the form but not the article. Add levamisole to the form? In the dashboard, mark the article-only substances as "published study only" or leave them out of the matrix?
14. **Chiral response tag.** Record dex-selective / needs-both / dex-responsive as a per-lot field (from the article for the 7 lots, entered by hand for new lots)? It matters to programs choosing strips for racemic street supply vs diverted dexmedetomidine.
15. **Housekeeping.** Brand entries in the intake tracker that look wrong (a tester's name as a brand, the generic "Medetomidine"); correct them in the intake sheet before launch.

## See also

- [Target Extension Recipe](Target-Extension-Recipe), [Result Reading Logic](Result-Reading-Logic), [Lot Checking Progress Tracker](Lot-Checking-Progress-Tracker), [Benzodiazepine Dashboard Plan](Benzodiazepine-Dashboard-Plan)
