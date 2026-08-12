---
type: concept
up: "[[Build-Pipeline]]"
related: ["[[Target-Extension-Recipe]]"]
tags: [classification, fts, xts, results]
---

# Result Reading Logic

Result classification differs by target, and that difference is intentional, not a bug. It is the main reason `build_xts.py` is not just `build_fts.py` with different column numbers.

## FTS (fentanyl): binary

Fentanyl strips report a clean categorical result per cell: `Positive`, `Negative`, or `Did not run this` (also `Not sure`). `build_fts.py` counts runs and positives directly, treating `Did not run this` and blank as "not run." The fentanyl detection panel and the water-blank panel are read the same simple way.

## XTS (xylazine): 1-10 intensity, with a conservative floor

Xylazine strips instead score line visibility on a 1-10 intensity scale, sometimes given as a range (`"5-10"`) or a comma list (`"2, 3"`) in a single cell. `build_xts.py`'s `parse_result()` handles this:

- A cell may be blank / `did not run` (ignored), `invalid` (excluded from run counts), a `positive` word, or one or more numbers.
- Where a cell holds a range or list, the **lowest** number present is used, the most conservative reading.
- **Per lab guidance, an intensity of 1-3 is treated as effectively unreadable** and counted the same as a flat `Positive` for both detection *and* interference purposes. A real viewer in imperfect lighting is likely to miss a line that faint, in either direction: missing a true detection, or missing a genuine interferent's line and wrongly calling a lot clean.

`reads_positive` is therefore true when `min_intensity <= 3` or a positive word is present. This flows into three true-positive panels (2500 ng/mL DI water, 2500 ng/mL hard tap water, 1000 ng/mL DI water) and a water-blank specificity count.

## Why this matters for new targets

Detection thresholds are not comparable across targets (200 ng/mL for fentanyl vs 2500/1000 ng/mL for xylazine are set by each product's own clinical/forensic relevance). A class-of-analogs target (benzodiazepines, nitazenes) will need several model molecules as a panel rather than one headline rate. So a new target starts by copying this classification logic and adjusting it, not by reusing it unchanged. See [Target Extension Recipe](Target-Extension-Recipe).

## See also

- [Build Pipeline](Build-Pipeline) — where `parse_result()` and the panels are consumed
- [Target Extension Recipe](Target-Extension-Recipe) — adapting classification for a new target
- [Interference Matrix Sort](Interference-Matrix-Sort) — the per-substance sort UI built on top of `min_mg`/`hits`
- [Design Notes](website) — the original lab-guidance discussion behind the 1-3 rule
