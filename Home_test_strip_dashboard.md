---
type: index
up: "[[WIKI-INDEX]]"
---

# test_strip_dashboard

Welcome to the project wiki. This is an LLM-maintained knowledge base that grows as the project evolves.

## Navigation

- **[Index](index_test_strip_dashboard)** — Full catalog of all wiki pages
- **[Log](log_test_strip_dashboard)** — Chronological record of wiki updates

This project builds and publishes the Lieberman Lab's drug-checking test-strip
lot-testing QC dashboards (FTS/fentanyl, XTS/xylazine, and future targets) as
static self-contained pages, served at
[padproject.info/test_strip_dashboard](https://padproject.info/test_strip_dashboard/).
Start with [Architecture Overview](Architecture-Overview) for the map of the running system.

## Categories

### Overview
- [Architecture Overview](Architecture-Overview) — the whole build-to-publish system

### Build pipeline
- [Build Pipeline](Build-Pipeline) — the network-free Python build stage
- [Result Reading Logic](Result-Reading-Logic) — per-target result classification
- [Interference Matrix Sort](Interference-Matrix-Sort) — per-substance sort UI, inherited by future targets

### Operations
- [Automation](Automation) — the weekly GitHub Actions rebuild
- [Publishing Model](Publishing-Model) — GitHub Pages hosting at padproject.info
- [Operational Runbook](Operational-Runbook) — trigger a rebuild, triage a failure

### Security
- [Security Constraints](Security-Constraints) — escaping, CSP, secret handling

### Extending
- [Target Extension Recipe](Target-Extension-Recipe) — adding a new target dashboard

### Features
- [Lot Checking Progress Tracker](Lot-Checking-Progress-Tracker) — per-strip-type completion checklist, lot-intake form, be-on-the-lookout list

See the [Index](index_test_strip_dashboard) for the full catalog and [SCHEMA](SCHEMA_test_strip_dashboard) for wiki conventions.
