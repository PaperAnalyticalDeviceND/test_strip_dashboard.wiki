---
type: synthesis
up: "[[Home_test_strip_dashboard]]"
related: ["[[Build-Pipeline]]", "[[Publishing-Model]]", "[[Automation]]"]
tags: [architecture, pipeline, overview]
---

# Architecture Overview

How the Lieberman Lab's test-strip lot-testing dashboards are built, published, and kept current. This is the operational map of the running system; for the historical "why it is shaped this way" narrative see [Design Notes](website).

## The system in one pass

Each target (FTS/fentanyl, XTS/xylazine, future targets) has one dashboard: a single self-contained HTML file with all data and photos embedded inline as base64, no server and no render-time network calls. A public hub page links to every target's dashboard. All of it is served as static files.

The build has four stages, split by *who can run each*:

1. **Fetch** (needs live Google Drive access) — download the response sheet as `.xlsx` and every referenced photo. Done either by a Google Cloud service account (the current [automation](Automation)) or by a Claude agent with an MCP Drive connector (the legacy path).
2. **Build** (network-free Python) — `build_fts.py` / `build_xts.py` parse the local `.xlsx`, classify results, aggregate per lot, resize photos, and fill `templates/{fts,xts}_template.html`. See [Build Pipeline](Build-Pipeline).
3. **Hub** (network-free Python) — `build_hub.py` reads the two just-built dashboards' embedded `const DATA` blobs and fills `templates/hub_template.html`, so hub stat chips never drift from the dashboards.
4. **Publish** — write `index.html`, `fts.html`, `xts.html` to the `gh-pages` branch. See [Publishing Model](Publishing-Model).

The fetch/build split exists because MCP tool calls (or service-account Drive calls) cannot be made from inside a plain Python script in the same context; stages 1 and 4 are "agent or CI does this," stages 2 and 3 are "script does this."

## Where each piece lives

| Concern | Where | Page |
|---|---|---|
| xlsx parse, photo resize, safe JSON embed | `common.py` | [Build Pipeline](Build-Pipeline) |
| Per-target columns, classification, aggregation | `build_fts.py`, `build_xts.py` | [Build Pipeline](Build-Pipeline), [Result Reading Logic](Result-Reading-Logic) |
| CSV fallback build path | `build_xts_from_csv.py` | [Build Pipeline](Build-Pipeline) |
| Hub stat injection | `build_hub.py` | [Build Pipeline](Build-Pipeline) |
| Weekly rebuild automation | `.github/workflows/weekly-update.yml` | [Automation](Automation) |
| Drive fetch via service account | `scripts/gha/fetch_drive.py` | [Data Sources](Data-Sources) |
| Publish target | `gh-pages` branch, padproject.info | [Publishing Model](Publishing-Model) |
| XSS / escaping / secrets | templates `esc()`, `embed_json_in_script()` | [Security Constraints](Security-Constraints) |
| Adding a new target | copy `build_xts.py` + template | [Target Extension Recipe](Target-Extension-Recipe) |

## What changed since the Design Notes were written

[Design Notes](website) is a historical snapshot from before the current lab-wide setup. Two things it describes are now superseded:

- **Publishing** moved from claude.ai Artifacts to GitHub Pages at padproject.info. See [Publishing Model](Publishing-Model).
- **Automation** moved from cloud `RemoteTrigger` routines plus a `launchd` fallback to a GitHub Actions workflow driven by a Google Cloud service account. See [Automation](Automation).

Trust what is observed in the current source and live site over the Design Notes where they disagree.

## See also

- [Build Pipeline](Build-Pipeline) — the network-free build stage in detail
- [Publishing Model](Publishing-Model) — where dashboards are served and the Artifact-to-Pages migration
- [Automation](Automation) — the weekly GitHub Actions rebuild
- [Operational Runbook](Operational-Runbook) — how to trigger and troubleshoot a rebuild
- [Design Notes](website) — historical design narrative (treat as snapshot)
