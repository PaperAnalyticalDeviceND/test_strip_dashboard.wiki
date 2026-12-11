---
type: index
up: "[[Home_test_strip_dashboard]]"
---

# Index — test_strip_dashboard

Catalog of all wiki pages, organized by category.

## Overview
- [Home](Home_test_strip_dashboard) — Project summary and navigation
- [Architecture Overview](Architecture-Overview) — Operational map of the whole build-to-publish system

## Build pipeline
- [Build Pipeline](Build-Pipeline) — The network-free Python: common.py, build_fts/xts/hub, invariants
- [Result Reading Logic](Result-Reading-Logic) — Why FTS (binary) and XTS (1-10 intensity) classify results differently
- [Interference Matrix Sort](Interference-Matrix-Sort) — Per-substance ▲/▼ sort buttons on the interference matrix, and why not a clickable header
- [Data Sources](Data-Sources) — The two response sheets, photo columns, and service-account access

## Operations
- [Automation](Automation) — The weekly GitHub Actions rebuild (supersedes cloud-routine/launchd)
- [Publishing Model](Publishing-Model) — GitHub Pages at padproject.info (supersedes the Artifact URLs)
- [Operational Runbook](Operational-Runbook) — Manual runs, failure triage, secret location
- [Handoff to Marya's Claude](Handoff-to-Maryas-Claude) — Operator-facing orientation

## Security
- [Security Constraints](Security-Constraints) — XSS/escaping rules, CSP, secret handling

## Extending
- [Target Extension Recipe](Target-Extension-Recipe) — Adding medetomidine / benzodiazepines / nitazenes; open design questions (bar colours, faint-line scoring) for the next target

- [Benzodiazepine Dashboard Plan](Benzodiazepine-Dashboard-Plan) — Source sheet layout, service-account sharing, and open questions for the students
- [Medetomidine Dashboard Plan](Medetomidine-Dashboard-Plan) — the live DRAFT medetomidine dashboard (what was built, published-lot rules, release checklist), MTS sheet layout, differences from XTS, tester photo sheets, and open questions
- [Xylazine Dashboard 2026 Form](Xylazine-Dashboard-2026-Form) — builder switched to the new xylazine form (header-based columns, 10-interferent panel, 25-strip panels), DRAFT page and release checklist
- [Xylazine Tester Photo Sheets](Xylazine-Tester-Photo-Sheets) — five-page printable sheets for the new xylazine form (three detection pages, blanks plus 2.0 mg/mL interferents, 0.7 and 0.2 mg/mL follow-ups), generator script, items to confirm against the form
- [Carfentanil Dashboard Plan](Carfentanil-Dashboard-Plan) — Planned carfentanil dashboard; how the FTS dashboard treats carfentanil strips until then (banner, not ranked, excluded from pooled rates)

- [Data Use Statement and AI-Crawler Opt-Out](Data-Use-Statement-and-Robots) — Live data use statement page (footer button on every page, AI opt-out meta tags) and why the root robots.txt is on hold

## Features
- [Lot Checking Progress Tracker](Lot-Checking-Progress-Tracker) — Per-strip-type completion checklist page, fed by a new lot-intake Google Form; also carries the "be on the lookout" list

## Design narrative (historical)
- [Design Notes](website) — Original rationale snapshot; parts superseded by Automation and Publishing Model
