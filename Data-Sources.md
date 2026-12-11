---
type: entity
up: "[[Architecture-Overview]]"
related: ["[[Automation]]", "[[Build-Pipeline]]", "[[Security-Constraints]]", "[[Lot-Checking-Progress-Tracker]]"]
tags: [google-drive, sheets, service-account, data]
---

# Data Sources

The Google Sheets and photo folders each dashboard is built from, and how the pipeline reaches them.

## The response sheets

Lab members and outside labs log lot-testing results through Google Forms; each form backs one response sheet. Values are computed from the raw `Responses` data, never from hand-maintained summary tabs (see [Build Pipeline](Build-Pipeline)).

| Target | Sheet ID | Photo columns (0-indexed) | Column letters |
|---|---|---|---|
| FTS (fentanyl) | `1Rlj5yWXoaa18aLsdI3L0Hri6RAq6MRvl6Rmxjycuo2Y` | 12, 51 | M (product/packaging), AZ (strips) |
| XTS (xylazine) | `1tNFIoefrNyWtAOhKNQEQJYEibgKOS5oxHGzYBnxPKZw` (2026 form, from 2026-12-11; the 2025 sheet `1qYtKDqcohHx9rJ3bx4wJ6injxoIY592twVzGwKtEzg4` is superseded) | 11, 59, 85, 111, 145, 146 | L (packaging), BH, CH, DH, EP, EQ (the five strip photos) |
| MTS (medetomidine) | `1koQILquq7Wv_JxY2u-FDOSajGvdroeBv1NNXitGvaCo` | 11, 59, 85, 111 | L (packaging), BH, CH, DH (strips) |

Each sheet has two photo-upload questions — one for product/packaging, one for the strips themselves — merged into the same per-lot gallery at build time (`build_fts.py`/`build_xts.py`, see [Build Pipeline](Build-Pipeline#two-photo-columns-per-target-merged-into-one-gallery)). As of 2026-08-12, `--photo-column` on `scripts/gha/fetch_drive.py` is repeatable, and `.github/workflows/weekly-update.yml` passes both columns for each target. The photo columns hold comma-separated Drive URLs/IDs; `fetch_drive.py` dedupes IDs across all specified columns before downloading.

## Planned third sheet: lot intake (not yet created)

A new "lot intake" Google Form/Sheet is planned for the [Lot Checking Progress Tracker](Lot-Checking-Progress-Tracker) (2026-08-23) — students log a lot when it's received in the lab, or request a brand/lot to purchase. Not yet created; no sheet ID exists to record here yet. When it is, it should reuse the **existing** service account (share the new sheet with the same `...@<project>.iam.gserviceaccount.com` address already granted on the FTS/XTS sheets/folders below) rather than provisioning a new one — same lab, same kind of data, no reason for a second identity to manage. Unlike FTS/XTS, this sheet has no photo columns (`--photo-column` on `fetch_drive.py` is optional as of the progress-tracker change, specifically for this case).

## How the pipeline authenticates

Two access paths exist for the same data:

- **Service account (current)** — `fetch_drive.py` exports the sheet as `.xlsx` via `drive.files().export_media(...)` and downloads each photo by file ID, using a service-account key with `drive.readonly` scope. The account must be shared into each sheet and photo folder. The key lives only as the `GDRIVE_SA_JSON` GitHub secret. See [Automation](Automation).
- **Claude MCP Drive connector (legacy)** — the `scripts/weekly_update/prompt_*.md` flow has an agent download the same files interactively. Kept as a documented fallback.

## Known data-quality issue: mistyped expiration dates (mostly fixed 2026-08-13)

**Status as of 2026-08-13: the specific lots flagged below on 2026-08-11 are now fixed.** Marya corrected the entries by hand directly in the source Google Form response sheets (not a code change, and not done by Claude) sometime before 2026-08-13. Confirmed by diffing each flagged lot's `expirations` array in the freshly-rebuilt live pages (run 31664434649) against what was recorded on 2026-08-11:

- FTS `TN Scientific` TN202408 → now a single `8/1/2026`
- FTS `WiseBatch` W2308010 → now a single `8/10/2025`
- FTS `Rapid Response` DOA2211008 → now a single `11/2/2024`
- FTS `TN Scientific` TN202410 → now a single `10/1/2026`
- FTS `Advin Biotech` FYL2404003-S → now a single `4/26/2028`
- FTS `Rapid Response` DOAB24070801 → now a single `7/19/2026` — notably a *third* value, different from both previously-conflicting entries (`1/23/2025` / `1/23/2026`), i.e. corrected to the actual real date rather than just picking one of the two typos
- XTS `WiseBatch` XYL25050005 → now a single `4/1/2027`
- XTS `Rapid Response` DOAB25050009 → now a single `4/16/2028`

Nothing on the build/publish side was ever blocked by this — once a sheet cell is corrected, the next rebuild (scheduled or manual) picks it up automatically, since everything is recomputed from raw responses (see [Build Pipeline](Build-Pipeline)).

**Not re-checked / still worth a look**: `Rapid Response` D805010's identical-across-five-testers `5/12/2020` expiration (assessed 2026-08-11 as probably a genuinely old, correctly-recorded date rather than a shared typo) — this was a judgment call, not a flagged error, so it wasn't re-verified here.

After fixing the serial-number display bug (see [Build Pipeline](Build-Pipeline#every-date-like-column-needs-excel_serial_to_dt-not-just-the-timestamp)), the now-readable dates surfaced likely tester mistypes. Two real signals, both derived from actual sheet data (not projected):

**Same lot, different recorded expiration dates across submissions** — a real lot has exactly one true expiration, so any lot with more than one distinct value here has at least one typo somewhere:

- FTS: `TN Scientific` TN202408 (`10/2/2025` vs `8/1/2026`); `WiseBatch` W2308010 (`10/8/2015` vs `8/10/2025` vs `10/8/2025` — the 2015 value is very likely `10/8/2025` with a transposed digit); `Rapid Response` DOA2211008 (`2/11/2024` vs `11/2/2024` — looks like swapped month/day); `TN Scientific` TN202410 (`10/1/2026` vs `10/10/2026`); `Advin Biotech` FYL2404003-S (`4/28/2026` vs `4/26/2028`); `Rapid Response` DOAB24070801 (`1/23/2025` vs `1/23/2026`)
- XTS: `WiseBatch` XYL25050005 (`4/1/2027` vs `4/15/2027`); `Rapid Response` DOAB25050009 (`4/16/2025` vs `4/16/2028`)

**Submissions where the test date is after that submission's own recorded expiration** (the `post_exp` flag shown in each dashboard's drawer) — not all of these are typos. `Rapid Response` D805010 has the identical expiration `5/12/2020` entered independently by five different testers across five separate submissions in 2023-2024; that consistency across independent people makes it far more likely a genuinely old, correctly-recorded expiration (strips tested well past expiry) than a shared typo. Treat repeated-identical-value cases as probably-correct-but-old, and single-occurrence outliers (especially near a plausible transposition, like `WiseBatch` W2308010's `10/8/2015`) as the typo candidates worth prioritizing.

## Known data-quality issue: possible lot-number and brand-name typos (partly fixed 2026-08-13, some still open)

**Status as of 2026-08-13.** Found 2026-08-11 by scanning for near-duplicate lot numbers within a brand and near-duplicate brand spellings, using edit distance after normalizing whitespace/punctuation/case. Marya has since corrected some of these by hand directly in the source sheets (not a code change, not done by Claude). Re-checked each flagged pair against the freshly-rebuilt live pages (run 31664434649) on 2026-08-13:

**Fixed** — the two high-confidence lot-number pairs are now merged into one lot each, so their submission counts are no longer undercounted as two separate lots:

- FTS, Rapid Response: `DIAB24070801` / `DOAB24070801` → `DIAB24070801` no longer appears; all its submissions now land under `DOAB24070801`.
- FTS, Topaz Diagnostic(s): `FYL 241002-s` / `FYL2410002-s` → both now consolidated under `FYL2410002-S`, with 5 submissions (up from the previous split).

**Also fixed, per Marya directly (2026-08-13, after minor spreadsheet edits she made following the pass above)**:

- FTS brand name: **"Topaz Diagnostic" vs "Topaz Diagnostics"** — corrected in the source sheet.
- XTS, Rapid Response: `DOAB24030002` / `DOAB24030003` — the previously day/month-swapped-looking expirations (`3/10/2026` vs `10/3/2026`) are now correct; Marya confirmed these are not a date typo after all.

**Still open**:

- XTS, WHPM: `F080230116` / `F0808230116` — still two separate lots (1 and 3 submissions respectively as of 2026-08-13), neither with a recorded expiration to cross-check. Same tester, same day, near-identical string — still the strongest untouched candidate.
- XTS, Rapid Response: `DOAB24030002` / `DOAB24030003` **lot numbers** (as opposed to their now-fixed expirations, above) — Marya's note: these were transcribed from Anita's handwritten lab notes, not typed directly by the tester, so the lot-number field itself (whether these are really two distinct lots or a transcription split of one) still needs independent verification against the handwritten source. Different failure mode than the typo-scanning above — a correct transcription of an ambiguous or unclear handwritten lot number can still be "wrong" relative to the physical strip's real lot number.

**Not re-checked / likely fine as-is** (lower-priority, plausibly-genuine-different-lots candidates from 2026-08-11, not re-verified in this pass): FTS Safe Strips `A221240501`/`A221240901`; FTS TN Scientific `TN202410`/`TN202408` (each individually now has one consistent expiration, see above — this pair is about whether the two are secretly the same lot, a separate question); XTS Rapid Response `DOAB25050010`/`DOAB25050012` (still share the identical `5/13/2028` expiration, unchanged).

## Photo handling notes

- Photos are downloaded as raw bytes named `<file_id>.<ext>`, where the extension is guessed from the reported MIME type (falling back to the original filename's extension, then `.bin`). `common.process_photo()` sniffs the actual bytes, so a wrong extension is tolerated.
- Missing photos never fail the build: `fetch_drive.py` returns success even with per-photo download errors, and the build scripts skip photos absent from the folder with a warning.
- **Duplicate-content uploads are deduped per lot, not just per file ID** (added 2026-08-12). A tester can accidentally upload the same physical photo twice — different Drive file IDs, identical bytes (real example: "I submitted the pictures of the strips for both this response and the response prior to this on this form!"). `build_photos_by_lot()` in both `build_fts.py`/`build_xts.py` hashes each photo's raw bytes (SHA-256) and skips adding a second copy to the same lot's gallery if the hash was already seen for that lot. The skip count is logged (`INFO: skipped N duplicate photo upload(s)...`).
- **The lot-card/drawer "N photos" badge is reconciled against the real gallery, not the raw sheet reference count** (added 2026-08-12, via `common.reconcile_photo_counts()`). `build_dashboard_data()` counts every photo URL referenced in the sheet; `build_photos_by_lot()` then drops missing files and collapses duplicates. Without reconciling the two, the badge could promise more photos than the gallery actually shows when clicked — this is exactly what surfaced the dedup need above: a lot's badge said "8 photos" while the gallery showed 1, which turned out to be 7 of the 8 references simply not yet downloaded locally, not duplicate content, but the mismatch itself was real and worth fixing either way.
- Photos are resized to 480px max dimension at JPEG quality 45 before base64-embedding (`common.process_photo()`, lowered from 640px/q60 on 2026-08-13 — see below).
- **Photo metadata is now stripped (found 2026-09-25, fixed 2026-10-02):** re-encoding alone left EXIF, including GPS, in place; `common.process_photo()` now strips it. See [Security Constraints](Security-Constraints#strip-metadata-from-every-photo-before-it-goes-on-a-page-2026-09-25).
- Every free-text field in these sheets is attacker-controllable and must be escaped before it reaches a page. See [Security Constraints](Security-Constraints).

## Page size: two photo columns roughly doubled the embedded pages (2026-08-12/13)

Since every photo is base64-embedded directly in the static HTML (see [Security Constraints](Security-Constraints#static-pages-strict-csp--one-deliberate-exception-as-of-2026-08-12) for why), adding a second photo column per target measurably grew both pages: `fts.html` 4.4MB → 8.7MB, `xts.html` 1.0MB → 3.5MB. Lowering `process_photo()`'s resize/quality defaults (640px/q60 → 480px/q45) cut embedded photo size by roughly half, landing both pages back close to their pre-strip-photo size (`fts.html` ≈ 5.8MB, `xts.html` ≈ 2.3MB) despite carrying several times more photos than before. If a target's page keeps growing as more testers upload strip photos, the next lever (not yet needed) would be capping photos shown per lot rather than shrinking every photo further.

## See also

- [Automation](Automation) — the workflow that fetches and rebuilds from these sheets
- [Build Pipeline](Build-Pipeline) — how the downloaded `.xlsx` and photos are parsed
- [Security Constraints](Security-Constraints) — why the sheet's free text is treated as hostile
