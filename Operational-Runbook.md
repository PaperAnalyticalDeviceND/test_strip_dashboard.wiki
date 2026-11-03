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

## GoatCounter usage-stats snapshot

A separate weekly workflow, `.github/workflows/goatcounter-snapshot.yml`, pulls page-view and view-switch-event counts from the GoatCounter API (hosted account `liebermandashboards.goatcounter.com`, added 2026-08-12) and commits them to `analytics/goatcounter/snapshot.json` on `main`. It overwrites that one file each run; git history on it is the durable record, independent of GoatCounter's own retention.

**Debugging note (2026-08-12):** the pull script's first live run failed with `HTTP 404` on `/api/v0/stats/total`, even though that route is confirmed to exist in GoatCounter's own source and the identical request succeeded (with a proper `401`) when run from a local machine. Ruled out: wrong endpoint path (confirmed correct against `handlers/api.go`), wrong token (confirmed the token has the `Read statistics` permission). Root cause: Python's default `urllib` User-Agent string (`Python-urllib/3.x`) appears to get blocked by hosting-level bot protection, which returns a generic `404` rather than a `403` that would have pointed at the real cause. Fix: set an explicit, descriptive `User-Agent` header on the request. If any other script in this project starts making outbound HTTP calls from a GitHub Actions runner and gets an unexplained `404` against a route that should exist, check the User-Agent first.

Requires the `GOATCOUNTER_API_TOKEN` repo secret. See [Security Constraints](Security-Constraints) for why the GoatCounter script itself is a deliberate, scoped exception to the no-external-scripts rule.

## Data-entry review before a rebuild

The sheets are free-text forms, and a one-character slip splits a lot or merges two (a lot is Brand + Lot number, and brand text is matched exactly after trimming). Before a rebuild, pull both sheets and scan for (done by script on 2026-11-03):

- brand spelling or spacing variants (`TNScientific` / `TN Scientific`, `Topez` / `Topaz`, `Sentinel Survive` / `Survive Sentinel`) and brand names with trailing text (`TN Scientific  Fent/Xyl`);
- lot numbers within 1-2 characters of each other, including across brands, and letter O vs digit 0 or I/L vs 1 (`FO406230053`, `HO313240024`);
- one lot string under two brands, or a brand that does not fit its lot prefix;
- expiration dates that differ within a lot, equal the test date, or precede it; blank expirations;
- tester name variants across sheets (`Anita` vs `Anita Amate`), blank rows, free text in the lot field;
- notes addressed to "Claude" (see [Result Reading Logic](Result-Reading-Logic)).

Findings go to Marya for manual correction in the sheet; the build does not rewrite data. Still open after the 2026-11-03 fixes: XTS rows 43-47 vs 33-37 (lot XYL25050005 under TN Scientific and WiseBatch), near-duplicate lots (Safe Strips A221240501/A221240901, TN Scientific DOA25060336/7, Rapid Response DOAB2505...), letter-O lots, and many blank XTS expirations. Without a local service-account key the sheets can be read through the Google Drive connector (CSV export, the first tab only).

## See also

- [Automation](Automation) — schedule, service account, and the superseded paths
- [Publishing Model](Publishing-Model) — where a successful run publishes to
- [Data Sources](Data-Sources) — sheet IDs, photo columns, sharing model
- [Handoff to Marya's Claude](Handoff-to-Maryas-Claude) — operator-facing summary
