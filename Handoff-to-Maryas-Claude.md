---
type: reference
up: "[[Architecture-Overview]]"
related: ["[[Operational-Runbook]]", "[[Automation]]", "[[Publishing-Model]]"]
tags: [handoff, operations]
---

# Handoff to Marya's Claude

Operator-facing orientation for the running system. This project is live: both dashboards are built and published. Read this as "how to keep it running," not "how to plan it."

## What is running right now

- Two live dashboards plus a hub, served at padproject.info/test_strip_dashboard/ from the `gh-pages` branch. See [Publishing Model](Publishing-Model).
- A weekly GitHub Actions rebuild (`weekly-update.yml`) that fetches both sheets via a Google Cloud service account, rebuilds, and republishes. See [Automation](Automation).

## The few things that need a human

- **Service-account access**: if a fetch step fails, the service account probably lost read access to a sheet or photo folder. Re-share it (its `...@<project>.iam.gserviceaccount.com` address) with read access. See [Data Sources](Data-Sources).
- **The `GDRIVE_SA_JSON` secret**: lives as a GitHub Actions repo secret. If it is rotated, update it there. Never commit it.
- **Form edits**: any change to a Google Form's question order can silently break the hardcoded column mapping. After any form edit, trigger a manual run and sanity-check the lot/submission counts before trusting it. See [Operational Runbook](Operational-Runbook).

## When adding a target comes up

Follow [Target Extension Recipe](Target-Extension-Recipe): copy `build_xts.py` and its template, adjust columns/substances/classification, wire the hub card, and add fetch+build steps to the workflow ahead of the hub step.

## What not to reach for

The cloud `RemoteTrigger` routines and the local `launchd` job described in [Design Notes](website) are superseded by GitHub Actions. Do not treat them as the live mechanism. See [Automation](Automation).

## See also

- [Operational Runbook](Operational-Runbook) — manual runs, failure triage, secret location
- [Automation](Automation) — the current weekly rebuild
- [Publishing Model](Publishing-Model) — where the live site is served
