---
type: concept
up: "[[Architecture-Overview]]"
related: ["[[Publishing-Model]]", "[[Operational-Runbook]]", "[[Data-Sources]]", "[[Lot-Checking-Progress-Tracker]]"]
criticizes: "[[website]]"
tags: [automation, github-actions, scheduling]
---

# Automation

How the weekly rebuild runs. The current path is GitHub Actions plus a Google Cloud service account. This supersedes the cloud-`RemoteTrigger`-routine and `launchd` narrative in [Design Notes](website) §5-6.

## Current: GitHub Actions weekly-update

`.github/workflows/weekly-update.yml` rebuilds and republishes both dashboards on GitHub's infrastructure. No laptop needs to be awake, no Claude routine, no MCP connector.

- **Auth**: a Google Cloud service account whose JSON key is stored as the repo secret `GDRIVE_SA_JSON`. The workflow writes it to `.secrets/gdrive_sa.json`, uses it, then wipes it (`if: always()`). The service account must be granted read access to each response sheet and photo folder by sharing with its `...@<project>.iam.gserviceaccount.com` address, the same way any collaborator is added. See [Data Sources](Data-Sources).
- **Steps**: install deps (`scripts/gha/requirements.txt`) and ImageMagick, write the secret, then per target: `scripts/gha/fetch_drive.py` to download the sheet + photos, then `build_fts.py` / `build_xts.py`, then `build_hub.py`, then push `_build/*.html` to `gh-pages`. See [Publishing Model](Publishing-Model).
- **Schedule**: two crons cover the DST offset without any manual adjustment, since cron is UTC-only:
  - `0 1 * * 6` (Sat 01:00 UTC = Fri 20:00 EST, winter)
  - `0 0 * * 6` (Sat 00:00 UTC = Fri 20:00 EDT, summer)
  - Only one produces genuinely new data per week; the other republishes the same content. The publish step is a no-op when nothing changed.
- **Manual trigger**: `workflow_dispatch` (Actions to weekly-update to Run workflow). See [Operational Runbook](Operational-Runbook).

## Why this replaced the earlier approaches

Both earlier automation paths are documented in [Design Notes](website) §5. They are now legacy:

- **Cloud `RemoteTrigger` routines** — the Design Notes §6 records two routines as created and enabled (FTS `trig_01QAco3NRDD9DQNWhtndwoC6`, XTS `trig_01Pmikmmcg5HiBBqjfcNE3cj`), depending on a claude.ai GitHub App install and ambient Drive access. These IDs could not be verified from this repo and their status is unknown; they are not the current mechanism regardless. Do not assume they are firing.
- **Local `launchd`** — `scripts/weekly_update/edu.nd.lieberman.test-strip-weekly-update.plist` plus `run_weekly_update.sh` drive `claude -p` headlessly per target. `SETUP.md` explicitly keeps this "in place as a fallback until the new path is verified live." Its unresolved problem is the permission model for unattended runs (`--allowedTools` did not pre-approve the MCP Drive tool; only `bypassPermissions` worked, which is broader than wanted). It also publishes to the legacy Artifact URLs, not padproject.info.

The GitHub Actions path avoids all of that: no per-run permission popup, no machine-awake requirement, no MCP connector, and a stable static publish target.

## Revisit triggers

- **Lot Checking Progress Tracker's fetch+build step is not wired in yet.** `build_progress.py`/`completion_rules.py` exist and are verified locally (see [Lot Checking Progress Tracker](Lot-Checking-Progress-Tracker)), but adding the step needs a real intake-sheet ID and Form URL that don't exist until Marya creates the Form — wiring it with a placeholder ID now would break this whole workflow's weekly run, not just the new page. Once she does: a fetch step (no `--photo-column`) and a `build_progress.py` call, both after "Build XTS" and before "Build hub."
- If a third target is added, mirror the fetch+build steps in the workflow (see [Target Extension Recipe](Target-Extension-Recipe)).
- If the service account loses sheet/photo access, fetch fails at step `Fetch ... from Google Drive`. See [Operational Runbook](Operational-Runbook).
- If the Google Form question order changes, the hardcoded columns go stale silently even though automation still "succeeds." See [Build Pipeline](Build-Pipeline).

## See also

- [Publishing Model](Publishing-Model) — the gh-pages / padproject.info publish target
- [Operational Runbook](Operational-Runbook) — manual runs, secret location, failure triage
- [Data Sources](Data-Sources) — sheets, photo columns, service-account sharing
- [Design Notes](website) — the superseded cloud-routine and launchd narrative
