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

## GoatCounter snapshot workflow: real intermittent upstream flakiness (found 2026-08-24)

A separate `.github/workflows/goatcounter-snapshot.yml` (Saturdays 30 min after the dashboard rebuild, plus manual dispatch) pulls usage stats via `analytics/goatcounter/pull_stats.py` into `analytics/goatcounter/snapshot.json`. Marya noticed the snapshot hadn't updated since 2026-08-12 and asked why. Checked the actual run history rather than guessing: 4 of the 6 real attempts between 2026-08-12 and 2026-08-24 (both scheduled Saturday runs, plus one of two manual runs on 2026-08-24) failed with a bare `404 {"error":"not found"}` from GoatCounter's own `/api/v0/stats/total` — but a second manual run on 2026-08-24, identical code and token, succeeded immediately after. Confirmed against GoatCounter's own API docs that `/stats/total` is in fact the documented endpoint, so this isn't a wrong-URL bug in the script — it's real, repeated flakiness on GoatCounter's own service, not something fixable by changing what's requested.

`pull_stats.py`'s `api_get()` now retries up to 4 times with backoff (3s/6s/9s) before giving up, rather than failing the whole snapshot on what's usually transient. Verified both the recovery path and the exhausted-retries path against a mocked `urlopen`. Not yet observed against another real failure (the fix is new as of this entry) — worth checking the next couple of scheduled Saturday runs actually succeed on the first attempt or recover via retry, rather than assuming the fix works from the mock alone.

## Usage-stats page: a Claude Artifact, not a `gh-pages` page — and its build files were never committed until now (2026-08-24)

`build_stats.py` + `templates/stats_template.html` build a small usage-stats page from `analytics/goatcounter/snapshot.json`, but it isn't published to `gh-pages` at all — it's a **Claude Artifact** (`https://claude.ai/code/artifact/ed692ea8-1af0-46ef-b907-c7be0a11fc5e`, private, owned by the account this session runs under), published by hand from a Claude session, not by any GitHub Actions workflow (an Artifact can't be published from CI — it requires an active Claude session). Both files existed only in an earlier session's local working tree, never `git add`ed — so the repo's checked-in "source of truth" for this page didn't actually match what was live, and had been silently diverging since 2026-08-12.

Found by reading the live artifact back before touching it (the Artifact tool requires this before any update, precisely to catch drift like this): two real improvements existed live that were never carried back into the committed files (explicit `data-theme="dark"`/`"light"` CSS blocks for the artifact viewer's manual theme toggle, on top of the `prefers-color-scheme` media query; better subhead/footer copy explaining where the numbers come from and how to get a fresher pull). And one real regression: the live version interpolated GoatCounter page-path/title values straight into `innerHTML` with **no escaping at all**, while the committed template already had a proper `esc()` step. A GoatCounter-recorded path reflects whatever a visitor's browser actually requested, not just real site paths, so unescaped interpolation is a real stored-XSS-shaped gap — exactly the caution `build_stats.py`'s own docstring already states for the JSON-embedding step ("even though this payload is our own GoatCounter data, not attacker-controlled sheet data") but which the live page's DOM-insertion code didn't actually follow.

**Resolved, not just diagnosed**: merged forward rather than blindly overwriting in either direction — kept the committed template's `esc()` calls (closing the real gap), pulled in the live version's `data-theme` CSS and copy improvements. Rebuilt with the fresh 2026-08-24 snapshot (115 pageviews, up from 10 on the stale 2026-08-12 pull) and republished to the same artifact URL. `build_stats.py` and `templates/stats_template.html` are now committed to `main` for the first time (`f71f9bd`), so this can't silently re-diverge the same way.

**Operational note for future sessions**: refreshing this page is not automated. After `pull_stats.py` updates `snapshot.json` (weekly, or via manual `gh workflow run goatcounter-snapshot`), someone still has to run `python3 build_stats.py analytics/goatcounter/snapshot.json templates/stats_template.html <out>`, strip the `<!doctype>`/`<html>`/`<head>`/`<body>` wrapper tags (Artifact content rules forbid them — the tool wraps the content itself), and republish via the Artifact tool with `url` set to the existing artifact URL above (never omit `url`, or it creates a duplicate artifact instead of updating this one). Read the live artifact back first if picking this up in a new session, in case it's drifted again.

## Deferred: live "refresh" button on the usage-stats page (2026-08-24)

Marya asked for a refresh button on the usage-stats page that pulls fresh GoatCounter data on click, rate-limited so it can't be spammed. Flagged rather than built: this site's pages make no live API calls and hold no secrets client-side (see [Security Constraints](Security-Constraints#static-pages-strict-csp--one-deliberate-exception-as-of-2026-08-12)) — the same reason the Google service-account key never reaches `gh-pages`. A button that calls GoatCounter's API directly, or triggers the GitHub Actions workflow via the GitHub API, would need to expose the `GOATCOUNTER_API_TOKEN` (or a GitHub token) in public page JS, which anyone could extract and reuse. Marya's decision: leave it for now, record the real options here rather than build something that looks like a safe refresh button but isn't.

**Two real options, not yet chosen between:**
1. **Link to GitHub's own "Run workflow" button** — the page's "Refresh" control just links to the `goatcounter-snapshot` workflow's Actions page; whoever's signed into GitHub with repo access clicks "Run workflow" there. Zero new infrastructure, and inherently rate-limited since only people with real repo access can trigger it — but it's a two-click flow through GitHub's UI, not a button on the page itself, and doesn't work for a student just browsing the page with no GitHub access.
2. **A small serverless proxy** (e.g. a Cloudflare Worker) holding the token server-side, exposing a public rate-limited endpoint (e.g. one real pull per hour via a KV-backed cooldown) that the page's button calls. Gives a real one-click browser button for anyone, but is genuine new infrastructure — a new hosting account/secret to set up and maintain, not just a code change to this repo.

## GitHub Actions billing block (2026-08-24, ongoing) and the test-harness cost it exposed

Every workflow run on the account &mdash; `weekly-update`, `goatcounter-snapshot`, `test-harness`, across both `test_strip_dashboard` and (once anything there triggers again) `drug_trash_dashboard` &mdash; started failing to even start around 2026-08-24 12:58 UTC (last success was 12:03 UTC), with:

> "The job was not started because recent account payments have failed or your spending limit needs to be increased. Please check the 'Billing & plans' section in your settings."

**Marya does not control billing for the `PaperAnalyticalDeviceND` org.** She asked for a summary to pass to Chris Sweet (who set up the original GitHub Actions automation, per [Automation](Automation)'s "Why this replaced the earlier approaches" section, and appears to be the account's actual admin) rather than attempting to fix it here &mdash; nothing in this repo can resolve an account-level payment/spending-limit block. Retried both `weekly-update` and `goatcounter-snapshot` manually multiple times through the day; identical error every time, confirming it's a standing block, not a transient blip. **Status as of this writing: still blocked**, not yet confirmed resolved.

**Investigated whether GoatCounter itself was the cause, since it was the most recently-added workflow.** It wasn't &mdash; that job runs in ~10 seconds, negligible cost. The real, evidence-backed contributor: **`test-harness.yml`**, an unrelated workflow (tests the `llm-wiki-memory-template` tooling in `scripts/`, has nothing to do with the dashboards) that ran **9 times on 2026-08-24 alone**, each firing a 7-job matrix with 2 macOS jobs &mdash; macOS runners are billed at **10x** a Linux minute. Every one of those 9 runs was triggered by a dashboard-only commit (`build_fts.py`, templates, other workflow files) that couldn't affect anything the harness actually tests, because its trigger was `on: push: branches: ["**"]` with no path filter at all.

**First fix (superseded same day, see below)**: added a `paths-ignore` list scoping `test-harness` to only the files it can actually affect (an exclude list, not an include list, on purpose &mdash; missing something from an include list silently drops real coverage, missing something from an exclude list just costs an occasional unnecessary run), and a `concurrency` group with `cancel-in-progress: true` so a burst of rapid pushes to the same branch only pays for the latest one. Verified the new YAML was valid by pushing it: GitHub correctly parsed and scheduled all 7 jobs (still blocked by the same billing error, not a config error).

**Superseding fix, per James (CRC programmer)**: reviewing commits, James found no evidence `test-harness` had ever caught anything useful in this repo and suggested deleting the workflow outright rather than just scoping it. Checked the actual numbers before agreeing to anything, across **both** dashboard repos: the wiki-bootstrap tooling this harness tests (`scripts/lib`, `scripts/test`, `scripts/*.sh`, `llm-wiki.md`) has been touched **exactly once** in each repo's entire history &mdash; the initial vendoring/setup commit, never modified since &mdash; while the automatic trigger had fired the workflow **23 times in each repo**. James's read was correct and, once checked, understated if anything.

Kept the file rather than deleting it outright, but changed the trigger to `workflow_dispatch` only &mdash; zero automatic runs, zero ongoing cost, same practical effect as deletion, but the harness stays available to run by hand in the one scenario where it would actually matter: right before ever invoking `scripts/update-from-template.sh` again to pull in template updates. This makes the `paths-ignore`/`concurrency` scoping from the first fix moot (nothing to scope when nothing triggers automatically), so that configuration was removed rather than left as dead YAML. Applied identically to `drug_trash_dashboard` the same day.

## Revisit triggers

- **GitHub Actions billing block, still open.** See the section above. Nothing to do here until Chris Sweet (or whoever holds org billing) resolves it; then re-verify `weekly-update` and `goatcounter-snapshot` both actually publish, not just report success.
- **`test-harness` is manual-only now (`workflow_dispatch`).** If `scripts/update-from-template.sh` is ever run again in this repo to pull in template updates, run this harness by hand first (Actions tab &rarr; test-harness &rarr; Run workflow) — that's the whole reason it wasn't deleted outright.
- ~~Lot Checking Progress Tracker's fetch+build step is not wired in yet.~~ **Resolved 2026-08-24**: wired in and live (`build_progress.py` runs between "Build XTS" and "Build hub," `build_hub.py` now requires `progress.html`). See [Lot Checking Progress Tracker](Lot-Checking-Progress-Tracker).
- If a third target is added, mirror the fetch+build steps in the workflow (see [Target Extension Recipe](Target-Extension-Recipe)).
- If the service account loses sheet/photo access, fetch fails at step `Fetch ... from Google Drive`. See [Operational Runbook](Operational-Runbook).
- If the Google Form question order changes, the hardcoded columns go stale silently even though automation still "succeeds." See [Build Pipeline](Build-Pipeline).

## See also

- [Publishing Model](Publishing-Model) — the gh-pages / padproject.info publish target
- [Operational Runbook](Operational-Runbook) — manual runs, secret location, failure triage
- [Data Sources](Data-Sources) — sheets, photo columns, service-account sharing
- [Design Notes](website) — the superseded cloud-routine and launchd narrative
