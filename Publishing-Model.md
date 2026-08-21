---
type: concept
up: "[[Architecture-Overview]]"
related: ["[[Automation]]", "[[Operational-Runbook]]"]
criticizes: "[[website]]"
tags: [publishing, github-pages, hosting]
---

# Publishing Model

Where the dashboards are served, and the migration that the [Design Notes](website) predate.

## Version tracking (added 2026-08-21)

`DASHBOARD_VERSION` in `common.py` (currently `1.1`), shared by `build_fts.py` and `build_xts.py`. Format `major.minor`, bumped by hand: major for a redesign/new-view/data-model change, minor for a smaller one (filter, sort, copy, bugfix). One number for both FTS and XTS — they're the same project sharing this build module. Displayed as "Dashboard vX.Y" in each page's footer. Deliberately a **separate counter from `drug_trash_dashboard`'s own version** — confirmed explicitly with Marya, not shared even though the two projects are visually related siblings.

## Current model: GitHub Pages

The three built files are published to the `gh-pages` branch of `PaperAnalyticalDeviceND/test_strip_dashboard` and served by GitHub Pages at:

- Hub: https://padproject.info/test_strip_dashboard/ (`index.html`)
- FTS: https://padproject.info/test_strip_dashboard/fts.html
- XTS: https://padproject.info/test_strip_dashboard/xts.html

Each file is still a single self-contained HTML document with all data and photos embedded inline; GitHub Pages just serves it as a static file. The publish step lives at the end of `.github/workflows/weekly-update.yml`: it fetches `gh-pages`, adds a worktree, copies `_build/*.html` in, and commits/pushes only if something changed. See [Automation](Automation).

The padproject.info root was rebuilt around the strip hub's stylesheet as the source of truth, so the hub and the root site now share a visual system. The live hub leads with plain-language copy, a "Why we test / What we test / Limitations" structure, live stat cards, and a test-strip anatomy figure.

## Correction: this supersedes the Design Notes "Live pages"

[Design Notes](website) lists the live pages as three claude.ai Artifact URLs (hub `8ff9d077...`, FTS `bc2b2073...`, XTS `901a2781...`). Those were the publish target under the earlier Artifact-based flow and are **no longer the canonical site**. padproject.info is canonical.

The legacy claude.ai Artifact flow still survives in `scripts/weekly_update/prompt_fts.md` / `prompt_xts.md` and `run_weekly_update.sh`, which publish to the Artifact URLs above. Those prompts are part of the superseded local `launchd` path (see [Automation](Automation)), so if that path is ever run it republishes the old Artifacts, not padproject.info. Treat that as legacy.

`README.md` still describes the dashboards as "published as claude.ai Artifacts" (lines 5 and 23). That phrasing is stale relative to the GitHub Pages reality; the self-contained-HTML mechanics it describes are still accurate.

## See also

- [Automation](Automation) — the workflow that produces and pushes these files
- [Operational Runbook](Operational-Runbook) — triggering and verifying a publish
- [Architecture Overview](Architecture-Overview) — the full build-to-publish flow
- [Design Notes](website) — historical snapshot with the old Artifact URLs
