---
type: reference
up: "[[Target-Extension-Recipe]]"
related: ["[[Result-Reading-Logic]]", "[[Data-Sources]]", "[[Build-Pipeline]]"]
tags: [carfentanil, new-target, planned, fts]
---

# Carfentanil Dashboard Plan

**Status 2026-11-15: planned, not started.** Carfentanil test strips (CTS) currently show up inside the fentanyl (FTS) lot-checking data. A separate carfentanil dashboard is needed so that they can be evaluated against their own target. Requested by Marya on 2026-11-15; no sheet, form, or build exists yet.

## Why this exists

Carfentanil strips are not designed to detect fentanyl. Testers who submitted them through the FTS form ran them in 200 ng/mL fentanyl, so a result of 0 detected was the *expected* outcome, but the FTS dashboard scored it as a failed fentanyl strip. As an interim fix (dashboard v1.9, branch `carfentanil-banner`) the FTS dashboard now:

- recognizes a carfentanil strip by the text `carfent` (any case; carfentanil or carfentanyl) in its **brand or lot** field (`common.is_carfentanil_strip`);
- shows the banner **"Carfentanil strips are not designed to detect fentanyl"** on the lot card and at the top of the lot drawer, and greys out the fentanyl true-positive bar instead of colouring it red;
- leaves these lots out of the pooled fentanyl detection and pooled true-negative figures, the landing-page FTS figures, the "Lots tracked" glance counts, and the peer pool used for percentile comparisons;
- never ranks them: in the "overall performance" sort and both fentanyl-rate sorts they come after every ranked lot, with the chip "Not ranked: carfentanil strip".

Everything else about the lot (photos, submissions, interference matrix row, tester sentences) is still shown. Detection is by name only, so a carfentanil strip entered under a brand and lot with no "carfentanil" in either field will not be caught; the lot checking form should ask testers to include "Carfentanil" in the brand name for these strips.

## What the FTS sheet already holds (as of 2026-11-15)

One lot so far: brand "Survive Sentinel Carfentanil", lot S01C25113 (an earlier lot spelling S01C2513 also appears in older data). Many submissions, mostly by Afton Mosley. Tester notes (kept, shown in the drawer) include:

- Tested in 200 ng/mL fentanyl: negative, "as they are advertised to do" (several submissions).
- A 4-strip panel including a fentanyl strip: at 20 ng/mL carfentanil, 4 of 5 carfentanil strips positive and 1 faint; the fentanyl strip in the panel gave faint lines at 20 ng/mL carfentanil.
- At 500 ng/mL carfentanil 25/25 strips detected carfentanil; at 10 ng/mL 23/25 (the 2 misses were very faint).
- Interference notes, e.g. a false positive for methadone at 2 mg/mL and a faint line for diphenhydramine.

These are carfentanil-detection results, which the FTS data model has no columns for, so they only exist as free-text notes. A real dashboard needs target (carfentanil) true-positive concentrations, a fentanyl cross-reactivity block, and its own interference panel.

## Design questions for later

1. Which concentrations define the true-positive and sensitivity tests (the notes use 500, 20 and 10 ng/mL)?
2. Is fentanyl cross-reactivity (200 ng/mL fentanyl) reported as an informational metric on the carfentanil dashboard? The notes suggest yes ("can distinguish between carfentanil and fentanyl").
3. Multi-strip panels (carfentanil strip plus fentanyl strip in one product): link to the FTS dashboard, same issue as the DSG fentanyl/medetomidine strip in [[Medetomidine-Dashboard-Plan]].
4. Interferent panel for carfentanil, and whether the form is a copy of the FTS or MTS form.
5. Once the dashboard exists, move the existing Survive Sentinel Carfentanil submissions over (or leave them as the seed data) and decide whether the FTS page keeps the banner or hides these lots.

See also [[Result-Reading-Logic]] (carfentanil rule) and [[Target-Extension-Recipe]] (how to add a target).
