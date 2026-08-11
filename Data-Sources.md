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

## Photo handling notes

- Photos are downloaded as raw bytes named `<file_id>.<ext>`, where the extension is guessed from the reported MIME type (falling back to the original filename's extension, then `.bin`). `common.process_photo()` sniffs the actual bytes, so a wrong extension is tolerated.
- Missing photos never fail the build: `fetch_drive.py` returns success even with per-photo download errors, and the build scripts skip photos absent from the folder with a warning.
- Every free-text field in these sheets is attacker-controllable and must be escaped before it reaches a page. See [Security Constraints](Security-Constraints).

## See also

- [Automation](Automation) — the workflow that fetches and rebuilds from these sheets
- [Build Pipeline](Build-Pipeline) — how the downloaded `.xlsx` and photos are parsed
- [Security Constraints](Security-Constraints) — why the sheet's free text is treated as hostile
