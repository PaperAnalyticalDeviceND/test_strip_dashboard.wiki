---
type: entity
up: "[[Architecture-Overview]]"
related: ["[[Automation]]", "[[Build-Pipeline]]", "[[Security-Constraints]]"]
tags: [google-drive, sheets, service-account, data]
---

# Data Sources

The Google Sheets and photo folders each dashboard is built from, and how the pipeline reaches them.

## The response sheets

Lab members and outside labs log lot-testing results through Google Forms; each form backs one response sheet. Values are computed from the raw `Responses` data, never from hand-maintained summary tabs (see [Build Pipeline](Build-Pipeline)).

| Target | Sheet ID | Photo column (0-indexed) | Column letter |
|---|---|---|---|
| FTS (fentanyl) | `1Rlj5yWXoaa18aLsdI3L0Hri6RAq6MRvl6Rmxjycuo2Y` | 12 | M |
| XTS (xylazine) | `1qYtKDqcohHx9rJ3bx4wJ6injxoIY592twVzGwKtEzg4` | 10 | K |

These IDs and photo columns are the arguments passed to `scripts/gha/fetch_drive.py` in `.github/workflows/weekly-update.yml`. The photo column holds comma-separated Drive URLs/IDs; `fetch_drive.py` dedupes them and downloads each referenced image.

## How the pipeline authenticates

Two access paths exist for the same data:

- **Service account (current)** — `fetch_drive.py` exports the sheet as `.xlsx` via `drive.files().export_media(...)` and downloads each photo by file ID, using a service-account key with `drive.readonly` scope. The account must be shared into each sheet and photo folder. The key lives only as the `GDRIVE_SA_JSON` GitHub secret. See [Automation](Automation).
- **Claude MCP Drive connector (legacy)** — the `scripts/weekly_update/prompt_*.md` flow has an agent download the same files interactively. Kept as a documented fallback.

## Known data-quality issue: mistyped expiration dates (open, tracked)

**Status as of 2026-08-11: open. Marya is manually correcting entries directly in the source Google Form response sheets. Check in on progress around 2026-08-18.** Nothing on the build/publish side is blocked by this — once a sheet cell is corrected, the next rebuild (scheduled or manual) picks it up automatically, since everything is recomputed from raw responses (see [Build Pipeline](Build-Pipeline)).

After fixing the serial-number display bug (see [Build Pipeline](Build-Pipeline#every-date-like-column-needs-excel_serial_to_dt-not-just-the-timestamp)), the now-readable dates surfaced likely tester mistypes. Two real signals, both derived from actual sheet data (not projected):

**Same lot, different recorded expiration dates across submissions** — a real lot has exactly one true expiration, so any lot with more than one distinct value here has at least one typo somewhere:

- FTS: `TN Scientific` TN202408 (`10/2/2025` vs `8/1/2026`); `WiseBatch` W2308010 (`10/8/2015` vs `8/10/2025` vs `10/8/2025` — the 2015 value is very likely `10/8/2025` with a transposed digit); `Rapid Response` DOA2211008 (`2/11/2024` vs `11/2/2024` — looks like swapped month/day); `TN Scientific` TN202410 (`10/1/2026` vs `10/10/2026`); `Advin Biotech` FYL2404003-S (`4/28/2026` vs `4/26/2028`); `Rapid Response` DOAB24070801 (`1/23/2025` vs `1/23/2026`)
- XTS: `WiseBatch` XYL25050005 (`4/1/2027` vs `4/15/2027`); `Rapid Response` DOAB25050009 (`4/16/2025` vs `4/16/2028`)

**Submissions where the test date is after that submission's own recorded expiration** (the `post_exp` flag shown in each dashboard's drawer) — not all of these are typos. `Rapid Response` D805010 has the identical expiration `5/12/2020` entered independently by five different testers across five separate submissions in 2023-2024; that consistency across independent people makes it far more likely a genuinely old, correctly-recorded expiration (strips tested well past expiry) than a shared typo. Treat repeated-identical-value cases as probably-correct-but-old, and single-occurrence outliers (especially near a plausible transposition, like `WiseBatch` W2308010's `10/8/2015`) as the typo candidates worth prioritizing.

## Known data-quality issue: possible lot-number and brand-name typos (open, tracked)

**Status as of 2026-08-11: open, same manual-correction pass as the expiration dates above.** Found by scanning for near-duplicate lot numbers within a brand and near-duplicate brand spellings, using edit distance after normalizing whitespace/punctuation/case. Unlike expiration dates, **lot numbers are not expected to be identical** — sequential or date-coded lot numbering is normal, so a small edit distance alone is weak evidence. Each candidate below was cross-checked against tester, submission date, and recorded expiration for corroboration before being called likely vs. unlikely to be a typo.

**High confidence** (same tester, same day, and a matching/overlapping expiration or near-identical string):

- FTS, Rapid Response: `DIAB24070801` and `DOAB24070801` — same tester (Afton Mosley), same day (2026-03-05), `DIAB...`'s expiration (`1/23/2025`) is one of the two conflicting values already recorded for `DOAB...`. Likely an I/O typo (adjacent on a QWERTY keyboard).
- FTS, Topaz Diagnostic(s): `FYL 241002-s` and `FYL2410002-s` — same tester (Afton Mosley), same day (2026-02-20), identical expiration (`10/10/2026`). One is missing a digit and has a stray space.
- XTS, WHPM: `F080230116` and `F0808230116` — same tester (Braden Whitelatch), same day (2025-05-01), near-identical string (one has a repeated digit group). Neither recorded an expiration, so no corroboration from that field, but tester+day match is strong on its own.
- FTS brand name: **"Topaz Diagnostic" vs "Topaz Diagnostics"** — brand names, unlike lot numbers, should be identical for a real brand; this is almost certainly the same company with an inconsistently-typed "s." Four lot entries currently split across the two spellings.

**Worth a look, but plausibly two genuinely different lots** (sequential/date-coded numbering, different testers or dates, or a shared batch expiration) — lower priority than the high-confidence group:

- FTS, Safe Strips: `A221240501` / `A221240901` (same tester, but ~2 months apart and different expirations — `0501`/`0901` reads like month-coded numbering)
- FTS, TN Scientific: `TN202410` / `TN202408` (reads like year+month-coded numbering; different testers, different weeks)
- XTS, Rapid Response: `DOAB24030002` / `DOAB24030003` (their recorded expirations, `3/10/2026` vs `10/3/2026`, look day/month-swapped — worth checking even if the lot numbers turn out to be genuinely different)
- XTS, Rapid Response: `DOAB25050010` / `DOAB25050012` (share the identical expiration `5/13/2028` and the same tester, but 2 weeks apart — could be a shared production-batch expiration rather than one mistyped lot)

If any of the high-confidence pairs are confirmed as the same physical lot, correcting the lot-number field will also merge their submission counts on the dashboard (currently undercounted as two separate lots).

## Photo handling notes

- Photos are downloaded as raw bytes named `<file_id>.<ext>`, where the extension is guessed from the reported MIME type (falling back to the original filename's extension, then `.bin`). `common.process_photo()` sniffs the actual bytes, so a wrong extension is tolerated.
- Missing photos never fail the build: `fetch_drive.py` returns success even with per-photo download errors, and the build scripts skip photos absent from the folder with a warning.
- Every free-text field in these sheets is attacker-controllable and must be escaped before it reaches a page. See [Security Constraints](Security-Constraints).

## See also

- [Automation](Automation) — the workflow that fetches and rebuilds from these sheets
- [Build Pipeline](Build-Pipeline) — how the downloaded `.xlsx` and photos are parsed
- [Security Constraints](Security-Constraints) — why the sheet's free text is treated as hostile
