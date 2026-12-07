---
type: reference
up: "[[Target-Extension-Recipe]]"
related: ["[[Medetomidine-Dashboard-Plan]]", "[[Lot-Checking-Progress-Tracker]]"]
tags: [xylazine, xts, photo-sheets, tester-materials]
---

# Xylazine Tester Photo Sheets

Printable Word template (and PDF) for the students who run the xylazine lot-characteristics form. It follows the medetomidine sheets (see [Medetomidine Dashboard Plan](Medetomidine-Dashboard-Plan)), which the students liked: all the strips for one photo question go on one page, and they photograph the page and upload it. Designed 2026-12-04.

## Files (main repo)

- `docs/xts_strip_photo_sheets.docx`: the editable template.
- `docs/xts_strip_photo_sheets.pdf`: the same, exported through Word (5 pages, US Letter landscape).
- `scripts/make_xts_photo_sheets.py`: the generator (python-docx). **Edit the script and regenerate rather than editing the .docx by hand**, so the two stay in step: `python3 scripts/make_xts_photo_sheets.py docs/xts_strip_photo_sheets.docx`. The medetomidine sheets have no kept generator; this one does. The PDF is exported from the .docx in Word.

## Pages

| Page | Contents | Positions |
|---|---|---|
| 1 | 2500 ng/mL xylazine in DI water | 25 strips |
| 2 | 2500 ng/mL xylazine in hard tap water | 25 strips |
| 3 | 1000 ng/mL xylazine in DI water | 25 strips |
| 4 | 3 DI water blanks, then 10 interferents at 2.0 mg/mL | 13 |
| 5 | The 10 interferents at 0.7 mg/mL, then at 0.2 mg/mL (follow-up only) | 20 |

Interferent panel (the new form's, in its order): APRACLONI, CETIRI, CLONI, DIPHEN, *KETA, LIDO, *METH, PROMETH, ROMI, TIZA. Asterisks mark controlled substances. MDMA was dropped from the panel because it never interfered on any strip; cetirizine, which did, stays. The 2025 form and the current XTS dashboard (`completion_rules.py`, `build_xts.py`) still have the older eleven-substance panel with MDMA, so they need updating when the new sheet is connected.

## Layout

Same look as the medetomidine sheets: a header on every page with boxes for brand, lot number, expiration date, date tested and tester; one column per position with a shaded dashed tape box 4.0 in tall (strips are at most 4 in long); an empty box for the test line intensity; tick boxes Inv (invalid, control line did not develop) and Neg (negative). Pages 1-3 use 25 equal columns. Pages 4 and 5 use the same full width with fewer, wider columns and vertical substance labels. Instructions (and, on pages 4 and 5, the substance key) are printed in the 1.0 in bottom margin.

## To confirm against the form

- **Intensity scale.** The sheets say "0 to 10; 0 = no test line" as on the medetomidine sheets. The 2025 xylazine form scored a flat "Positive" or a 1-10 intensity, so check the new form's wording and edit `GENERAL` in the script if it differs.
- **Follow-up rule.** Page 5 tells testers to run a substance at 0.7 and 0.2 mg/mL only if it was positive or faint at 2.0 mg/mL, matching `follow_up_mgs` for XTS in `completion_rules.py`.
- **Strip numbering.** Pages 1-3 assume the form numbers 25 strips per condition.
- **Photo question wording.** The new form's 2.0 mg/mL photo question says "the ten 2.0 mg/mL interference strips", which matches page 4.
- The new form's questions were not readable through Drive, so the panel came from Marya directly. Its response sheet is not yet connected, and `build_xts.py` has not been updated for it.
