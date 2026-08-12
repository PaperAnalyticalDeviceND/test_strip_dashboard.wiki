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

**Bonus finding, not an expiration issue but related data quality**: FTS lot numbers `DIAB24070801` and `DOAB24070801` (Rapid Response) differ by one character (I vs O) and may be the same physical lot split into two dashboard entries by a typo in the lot-number field, not the expiration field. Worth a look during the same manual pass, since it would currently be undercounting that lot's real submission count on the dashboard.

## Photo handling notes

- Photos are downloaded as raw bytes named `<file_id>.<ext>`, where the extension is guessed from the reported MIME type (falling back to the original filename's extension, then `.bin`). `common.process_photo()` sniffs the actual bytes, so a wrong extension is tolerated.
- Missing photos never fail the build: `fetch_drive.py` returns success even with per-photo download errors, and the build scripts skip photos absent from the folder with a warning.
- Every free-text field in these sheets is attacker-controllable and must be escaped before it reaches a page. See [Security Constraints](Security-Constraints).

## See also

- [Automation](Automation) — the workflow that fetches and rebuilds from these sheets
- [Build Pipeline](Build-Pipeline) — how the downloaded `.xlsx` and photos are parsed
- [Security Constraints](Security-Constraints) — why the sheet's free text is treated as hostile
