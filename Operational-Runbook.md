---
type: reference
up: "[[Architecture-Overview]]"
related: ["[[Automation]]", "[[Publishing-Model]]", "[[Data-Sources]]"]
tags: [runbook, operations, troubleshooting]
---

# Operational Runbook

Practical procedures for the running system: triggering a rebuild, reading a failure, and knowing where things live.

## Trigger a manual rebuild

The weekly job also has a manual button. On GitHub: **Actions to weekly-update to Run workflow** (the `workflow_dispatch` trigger in `.github/workflows/weekly-update.yml`). This runs the same fetch, build, and publish steps as the scheduled run. Use it after any Google Form edit, after a template or build-script change, or to confirm a fix.

## Where things live

- **Build tools + templates**: `main` branch.
- **Published files**: `gh-pages` branch, served at padproject.info/test_strip_dashboard/. See [Publishing Model](Publishing-Model).
- **`GDRIVE_SA_JSON`**: a GitHub Actions repository secret on `PaperAnalyticalDeviceND/test_strip_dashboard`. It holds the Google Cloud service-account JSON key. It is never on disk in the repo; the workflow writes it to `.secrets/gdrive_sa.json` at run time and wipes it before publish. See [Security Constraints](Security-Constraints).
- **Sheet IDs and photo columns**: hardcoded in the workflow's fetch steps and mirrored in [Data Sources](Data-Sources).

## Reading a failed run

Check which step failed in the Actions log:

- **`Fetch ... from Google Drive`** — usually a permissions problem. Confirm the service-account email still has read access to that target's response sheet and photo folder. `fetch_drive.py` also exits with an explicit error if `--photo-column` exceeds the header width, which points at a form/column change.
- **`Build ...`** — check the printed record/lot count. A count of 0 or a handful (vs the usual FTS ~30-40 lots / ~90-110 submissions) means the fetch or the column mapping broke silently; do not treat a low count as a valid rebuild. A `RuntimeError` about "all photos failed to process" means no working image tool, not per-photo corruption.
- **`Build hub`** — a missing-placeholder `RuntimeError` means the hub template and `build_hub.py` disagree on placeholder names.
- **Publish step** — logs "no changes to publish" when the rebuild is byte-identical; that is normal, not a failure.

## Silent-failure watch item

Automation can succeed while producing wrong data if a Google Form's question order changed and the hardcoded columns were not re-verified. A "green" run is not proof the data is right after any form edit. Re-verify columns against a fresh header row. See [Build Pipeline](Build-Pipeline).

## Legacy automation (do not rely on)

The cloud `RemoteTrigger` routines and the local `launchd` path are superseded by GitHub Actions and are not the mechanism to reach for. See [Automation](Automation) for their status and the routine IDs recorded in the Design Notes.

## See also

- [Automation](Automation) — schedule, service account, and the superseded paths
- [Publishing Model](Publishing-Model) — where a successful run publishes to
- [Data Sources](Data-Sources) — sheet IDs, photo columns, sharing model
- [Handoff to Marya's Claude](Handoff-to-Maryas-Claude) — operator-facing summary
