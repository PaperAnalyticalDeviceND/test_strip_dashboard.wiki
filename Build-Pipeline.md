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
  - `process_photo()` resizes a photo to ~640px JPEG and returns base64. It tries macOS `sips`, then ImageMagick (`magick`/`convert`), then Pillow, in that order, so the same code runs on a Mac and on a Linux CI runner.
  - `embed_json_in_script()` and `inject_into_template()` embed the data/photo JSON into the template's `<script>` safely. See [Security Constraints](Security-Constraints).
  - `fix_numeric_id()` strips a trailing `.0` that Sheets adds when a lot number is stored as a number.
- **`build_fts.py`** — fentanyl target. Columns, substance list, and result classification are FTS-specific.
- **`build_xts.py`** — xylazine target. The more general of the two; the recommended starting point for a new target. See [Target Extension Recipe](Target-Extension-Recipe).
- **`build_xts_from_csv.py`** — CSV fallback. Reuses `build_xts.py`'s `parse_records` / `build_dashboard_data` / `build_photos_by_lot` unchanged; it only converts a CSV text timestamp back to an Excel serial so the shared parser needs no changes. Used when a sheet is small enough that the `.xlsx` export returns inline rather than saving to a file.
- **`build_hub.py`** — reads each finished dashboard's embedded `const DATA = {...}` blob, extracts `overall`, and fills the hub template's stat placeholders (`__FTS_LOTS__`, `__FTS_SUBS__`, `__FTS_RATE__`, `__XTS_LOTS__`, `__XTS_SUBS__`, `__XTS_DI_RATE__`, `__XTS_TAP_RATE__`). Hub numbers are therefore always exactly what the dashboards say. It hard-fails if any placeholder is missing from the template.

## Two invariants worth protecting

**Compute from raw responses, never from summary tabs.** Every number is recomputed from individual submissions on each build. The original fentanyl sheet's hand-maintained "Summary" tabs had drifted out of sync with the raw responses, so nothing is trusted from a spreadsheet's own aggregate tabs.

**Column positions are hardcoded, not inferred from header text.** Both build scripts hold a `COL = dict(...)` of 0-indexed positions near the top, verified against the live sheet as of 2026-08. Inferring structure from header strings is fragile against typos and form reordering, both of which have already happened. If a form's question order changes, these indices go stale *silently* (wrong data in the right shape, not a crash). Re-verify against a fresh header row after any form edit.

## Running a build standalone

```
python3 build_fts.py <responses.xlsx> <photos_dir> <output.html>
python3 build_xts.py <responses.xlsx> <photos_dir> <output.html>
python3 build_hub.py <fts.html> <xts.html> templates/hub_template.html <index.html>
```

Each build script prints the record and lot count it parsed. Sanity ranges (from `prompt_fts.md` and the code): FTS around 30-40 lots and 90-110 submissions. A wildly different count (0, or 3) means something upstream broke silently; stop rather than publish. A build that processes photos but ends with zero successful photos raises `RuntimeError` rather than publishing an empty gallery, to distinguish "no working image tool" from "one corrupt file."

## Hub content structure

`templates/hub_template.html` is hand-edited copy plus `build_hub.py`'s stat placeholders; unlike the dashboards, its layout is an editorial choice, not something derived from the data. As of 2026-08-11, the target cards ("Choose a target") sit directly under the intro paragraph, above the "Why we test" / "What we test" / "A note on terms" copy, so a visitor reaches the FTS/XTS links without scrolling. An earlier "Anatomy of a test strip" figure + heading was removed from the hub for the same reason (it pushed the cards down); Marya's intent is a possible separate deep-dive page for that kind of explainer content later, not necessarily back on the hub.

## See also

- [Architecture Overview](Architecture-Overview) — where this stage sits in the whole system
- [Result Reading Logic](Result-Reading-Logic) — why FTS and XTS classify results differently
- [Security Constraints](Security-Constraints) — the escaping the templates and `common.py` enforce
- [Design Notes](website) — historical rationale for the static, compute-from-raw design
