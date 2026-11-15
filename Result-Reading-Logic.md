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

## Faint test lines: a third, "inconclusive" result (decided 2026-10-02)

**The problem.** The two dashboards treated the same physical thing, a very faint test line, in opposite ways: FTS scored it as a **fail** (the strip rule is that any visible line is Negative) and XTS scored an intensity of 1-3 as a **pass** (a faint line is too easy to miss, so it counted as detected). Marya was not comfortable with the mismatch, and a faint line is genuinely ambiguous: neither a clean detection nor a clear miss.

**Decision.** Score a faint line (intensity 1-3, or reported as "faint") as a third category, **inconclusive**, and draw each result as a three-part bar: detected / inconclusive / missed.

- **XTS, live since 2026-10-02.** Detected = flat "Positive" (no test line); inconclusive = intensity 1-3; missed = intensity 4+. Colours: a **softened** version of the high-contrast trio, blue `#4F8FC7` (detected), lavender `#C9B9E4` (inconclusive), slate `#6B7782` (missed), with lighter variants in dark mode. They differ in lightness as well as hue (mid / light / dark), so they stay distinct in greyscale and for colour-blind readers; a first version used the saturated trio plus a hatch on the inconclusive segment, which Marya found jarring and asked to soften. The counts are always spelled out in text. Hovering, focusing or tapping the word "inconclusive" shows a metadata-free example photo of a faint test line. Applied to the hero tiles, lot cards, drawers, submission log, "sort by detected" options and lot summaries. The old `*_pos`/`*_rate` fields are kept, so the progress tracker is unaffected. The **hub card** now quotes the clearly-detected share (73% DI, 70% tap) plus the inconclusive share (35% of all detection reads) via `build_hub.py`, instead of the old combined rate. The XTS method footer was rewritten to describe the three groups. Marya chose this palette "for now" and wants to be asked again when dashboards for other drugs are built.
- **Consequence to expect.** On the data at the time, pooled XTS detection moved from "98.6% detected at 1000 ng/mL" to about **50% clearly detected, 48% inconclusive, 1% missed** (184 / 176 / 5 of 365 reads, corrected live data). The honest picture is less flattering than the old headline, which is the point.
- **Interference results are not changed yet.** In the interference matrix a faint line (1-3) still counts as a hit. Whether those should also become inconclusive is open.

**FTS: what intake would need (not built yet).** FTS cells hold only `Positive` / `Negative` / `Did not run this` / `Not sure`; there is no intensity field, and "faint" appears only in testers' free-text notes, so the existing submissions **cannot be re-scored** (only 1 of 448 fentanyl reads was marked "Not sure"). When intensities start being collected:

1. **`build_fts.py` must be updated first, or before the first new-format row arrives.** Today any cell value it does not recognise is counted as a read that was *not* positive: a fentanyl read of "2" or "Faint" would silently count as a **fail**, and in the water panel an unrecognised value counts as a run that is neither a true negative nor a false positive, quietly lowering specificity. No error is raised.
2. **Keep the existing cell values unchanged** and add the intensity in a way the parser can tell apart: either follow XTS's convention (a number 1-10 in the same cell, `Positive` for no line) or add new columns. If new columns are added, Google Forms normally appends them at the right-hand end of the response sheet, but verify against the live header row and update the hard-coded `COL` positions; do not infer them.
3. **Old rows will have no intensity.** A legacy `Negative` means "some line was visible", with the intensity unknown, so it cannot be split into inconclusive vs missed. Show these as their own "negative, intensity not recorded" state rather than counting them as clear misses, and report what share of reads have an intensity.
4. **Decide the scale** (the XTS 1-10 scorecard, or a short "faint / clear" choice) before changing the form, so testers use one definition; the two dashboards should share it.

## Lot summary rules (v1.7, 2026-10-31)

The paragraph at the top of each lot drawer (FTS and XTS) follows fixed rules set by Marya, so a new target's summary should reuse them:

1. **Verdict first:** "Better than most", "About average" or "Worse than average" among well-tested lots (the existing percentile score; lots under 25 strips say there is not enough testing to compare).
2. **Water false positive:** never mention good true-negative results (nearly every strip is perfect), but a positive in plain water is called out as a "Serious flaw".
3. **Target detection:** state the test concentration and matrix (FTS 200 ng/mL; XTS 2500 DI, 2500 hard tap, 1000 DI) and report faint test lines. "Faint test line" is a link (hover/tap popover) to the sample photo.
4. **Interferents:** lead with false positives below 2 mg/mL, with their concentrations, then list those that only fail at 2 mg/mL; report faint lines here too.
5. **Expiration last:** always stated (expires / expired / not recorded).

Faint-line reports come from the data where it records them (XTS detection counts, `faint_hits` on XTS interferents) and from tester notes containing "faint", "feint" or "weak line". A note is counted under interferents if it names an interferent substance, otherwise under detection. FTS reuses the xylazine faint-line example photo for now.

## Tester sentences addressed to Claude (v1.8, 2026-11-03)

A tester can write a sentence for the lot summary itself in any notes field by starting it with "Claude, note this in the summary: ...". At build time `common.split_claude_notes()` splits each submission's notes fields (both FTS fields, XTS notes) into `claude_notes` (the sentences after the address, with the "Claude, ...:" prefix and any "(I attached ...)" aside removed) and `plain_notes` (everything else). The drawer shows the `claude_notes` as written, in a paragraph after the detection sentence (de-duplicated across the lot's submissions). The faint-line counts and "notable notes" read `plain_notes`, so the same words are not counted twice. If a lot has no tests of the primary target but has such a sentence (a carfentanil strip in FTS), the "no fentanyl detection tests recorded yet" line is dropped. The submission log still shows the raw note. Phrasing matters: "Claude please mention X" imports as "please mention X".

## Carfentanil strips on the FTS dashboard (v1.9, 2026-11-15)

Strips sold for carfentanil are not designed to detect fentanyl, so a 0% fentanyl result at 200 ng/mL is not a failure. The build flags any lot whose brand or lot text contains `carfent` (`not_fentanyl_target`). On the FTS dashboard such a lot gets the banner "Carfentanil strips are not designed to detect fentanyl", a neutral fentanyl bar, and is excluded from the pooled rates, the landing-page FTS figures, the peer pool for percentile comparisons, and all ranking (it sorts after ranked lots, chip "Not ranked: carfentanil strip"). A dedicated dashboard is planned: [Carfentanil Dashboard Plan](Carfentanil-Dashboard-Plan).

## Why this matters for new targets

Detection thresholds are not comparable across targets (200 ng/mL for fentanyl vs 2500/1000 ng/mL for xylazine are set by each product's own clinical/forensic relevance). A class-of-analogs target (benzodiazepines, nitazenes) will need several model molecules as a panel rather than one headline rate. So a new target starts by copying this classification logic and adjusting it, not by reusing it unchanged. See [Target Extension Recipe](Target-Extension-Recipe).

## See also

- [Build Pipeline](Build-Pipeline) — where `parse_result()` and the panels are consumed
- [Target Extension Recipe](Target-Extension-Recipe) — adapting classification for a new target
- [Interference Matrix Sort](Interference-Matrix-Sort) — the per-substance sort UI built on top of `min_mg`/`hits`
- [Design Notes](website) — the original lab-guidance discussion behind the 1-3 rule
