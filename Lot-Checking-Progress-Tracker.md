---
type: decision
up: "[[Architecture-Overview]]"
extends: "[[Build-Pipeline]]"
related: ["[[Data-Sources]]", "[[Automation]]", "[[Target-Extension-Recipe]]", "[[Security-Constraints]]"]
decided_at: 2026-08-23
tags: [progress-tracker, lot-intake, bolo, new-feature]
---

# Lot Checking Progress Tracker

A new page (`progress.html`, not yet published) that lets Marya's students see which test-strip lots are in the lab and how much testing each one still needs against a per-strip-type completion checklist, fed by a new "lot intake" Google Form that also carries a "be on the lookout" (BOLO) request branch.

## Question

Marya asked for a page listing lots in the lab and their testing progress, filterable/sortable by brand, lot, and completion status, where "complete" means &ge;25 target-detection runs, &ge;5 true-negative-with-water runs, every listed interference cleared at 2&nbsp;mg/mL (with a lower-concentration follow-up run if positive there), and &ge;1 packaging photo plus &ge;1 strip photo &mdash; criteria that vary by strip type since benzo/nitazene strips test several target molecules and each strip type has its own interference panel. Also wanted: a password-protected intake form for students to log new lots, and a BOLO list of requested-but-not-yet-purchased products. Mid-request, she asked the page split into one section per strip type (FTS/XTS/BTS/...) rather than one mixed list, since each type's checklist differs.

## Options considered

**Where does "in the lab" data come from?** The existing FTS/XTS pipeline only knows about lots with &ge;1 test submission (`lots` is derived entirely from `records` in `build_dashboard_data()` &mdash; see [Build Pipeline](Build-Pipeline)); there's no existing concept of physical inventory. Confirmed via `grep` across both repos: no prior "inventory," "in the lab," or "physical stock" concept anywhere. A lot received but never tested is genuinely invisible to the current data model. Chose a **new intake Google Form/Sheet**, not a field bolted onto the existing FTS/XTS forms &mdash; those are result-submission forms filled out by anyone (including outside labs), not lab-inventory logs, and conflating the two would mean re-verifying two forms' worth of column positions every extension instead of one.

**Re-parse the raw FTS/XTS sheets a second time, or read the already-built dashboards?** Chose reading `fts.html`/`xts.html`'s own embedded `DATA` blob (via a new `common.extract_dashboard_data()`, generalized from `build_hub.py`'s existing `extract_overall()`) rather than a second independent parser. A second `COL` map parsing the same raw sheet is a second place that can silently drift from the real one &mdash; exactly the failure mode [Build Pipeline](Build-Pipeline) already warns about for hardcoded column positions. `build_hub.py` already established this pattern for the hub's stat cards; this reuses it rather than inventing a second way to read a dashboard's own output.

**Generic config-driven completion rules, or hardcoded per strip type?** Followed [Target Extension Recipe](Target-Extension-Recipe)'s existing stance (a generic parser is deliberately deferred until there are enough real examples to generalize safely) rather than introducing a new config paradigm. New `completion_rules.py` is a hardcoded `STRIP_TYPES` dict, same idiom as `COL`/`SUBSTANCES`/`LEVEL_MG` in `build_fts.py`/`build_xts.py`.

**One mixed lot grid, or one section per strip type?** Started with a single grid (status/strip-type shown as a footer line per card); Marya asked mid-build for it to split by strip type instead, since each type's own checklist means a lot's completion isn't comparable across types the way a flat sort/filter implies. Rebuilt as dynamically-generated tabs (one per strip type actually present in the data, plus "Be on the lookout"), reusing the existing FTS/XTS dashboards' `.views`-button tab-switching pattern rather than a new UI idiom.

**Form access control**: Google's native, real server-side auth, not a client-side password box &mdash; the sibling `drug_trash_dashboard` project's [Publishing-Model](https://github.com/PaperAnalyticalDeviceND/drug_trash_dashboard/wiki/Publishing-Model) has direct prior art on why a JS "enter a password" check on a static page is fake security (the whole page, including any embedded data, downloads before such a check could run). Two Google-native options were considered:

- **"Restrict to users in nd.edu"** (Forms' org-wide setting) &mdash; real auth, but domain-wide, not lab-specific: any signed-in @nd.edu account (any ND student, staff, or faculty) could open and submit the Form, not just Marya's own students. Blocks outsiders, doesn't scope to the lab.
- **An explicit email allow-list, via Drive's normal Share dialog** (share the Form document itself with specific students' addresses, not "anyone in nd.edu" or "anyone with the link") &mdash; **chosen**, once Marya realized the org-wide setting wasn't actually scoped to her lab. Real, server-side, and scoped to exactly the people she adds. The list itself is hers to maintain (add/remove students each term) via Drive's own sharing UI; no code or wiki page holds the list.

## Decision

**Data flow**: new intake Form/Sheet (not yet created &mdash; see Open follow-ups) &rarr; `build_progress.py` reads it plus the already-built `fts.html`/`xts.html` &rarr; merges by `(strip_type, lotkey(brand, lot))` &rarr; `progress.html`. A lot is included if it has an intake row **or** &ge;1 real dashboard submission (`in_lab = has_intake_row OR n_submissions > 0`) &mdash; otherwise every currently-tested lot would wrongly show as "not in lab" on day one, since nobody will retroactively log lots received before the Form existed.

**Completion is testing coverage, not product quality.** A lot with a confirmed, fully-characterized interference (positive at 2&nbsp;mg/mL, followed up at a lower concentration) counts as complete &mdash; the checklist is "have we tested enough," not "did it pass." Stated explicitly in the page's footer so a green "Complete" badge isn't misread as a quality endorsement; kept out of the main subhead (Marya: trim that to just what the page shows) to keep the top of the page short.

**Two additive extensions to `build_fts.py`/`build_xts.py`** were needed because their existing output collapses away exactly what this feature needs:
- `sub_stats[sub]` gains `by_level: {HI: {run, hits}, MED: {...}, LO: {...}}` &mdash; the existing `matrix[sub]` only carried `run`/`hits`/`min_mg` pooled across all three concentrations, not enough to answer "negative at 2&nbsp;mg/mL, and if positive, was a lower concentration also run?"
- Each photo dict gains `kind: 'packaging'|'strip'` (previously merged into one undifferentiated list before `n_photos` was computed); `lot_out` gains `n_photos_packaging`/`n_photos_strip`, reconciled post-dedup the same way `common.reconcile_photo_counts()` already reconciles the combined `n_photos`.

Both verified non-breaking via a full before/after diff of the real `DATA` blob on the same local input (96 records, 34 real FTS lots): zero existing values changed, only the new keys appeared; `by_level` sums exactly matched the existing pooled `run`/`hits` across all 238 real substance entries checked.

**`completion_rules.STRIP_TYPES`** deliberately omits `pass_field`/pass-rate tracking &mdash; Marya's rule is purely about run counts, not detection/false-positive rates (those already live on each dashboard's own page). An early draft of this config carried a `pass_is_failure_count` flag to handle XTS's `tn_pos` counting *failures* while FTS's `wat_true_neg` counts *passes* &mdash; caught during review that the completion logic never actually read `pass_field` at all, so the flag was dead config. Removed rather than left in "for later," per the flag correctly never mattering for a coverage-only check.

**BOLO** rides on the same intake Form as an optional "What are you submitting?" branch (`New lot received` vs. `Request a brand/lot to purchase`), not a separate form &mdash; Marya's call when asked. Rendered as one more tab on `progress.html`, reusing the same tab-switching JS, not a separate template/build step.

**Verified against realistic data, not assumptions.** A synthetic XTS interference fixture initially used the literal string `'Negative'` for a clean reading; running it revealed `parse_result()` silently treats that as `kind='unrecognized'` and skips it (never counted as a run at all), because the real sheet's actual vocabulary (confirmed directly from `responses_xts.csv`) is a 1-10 intensity number for "test line visible" (no interference) and the literal string `'Positive'` for "control line only" (interference detected) &mdash; there is no `'Negative'` value in real data. Fixture corrected to match; re-verified the by-level split, the "positive-then-followed-up" path, and the "positive-with-no-follow-up-yet" path all classify correctly against realistic values.

## Rejected alternatives

- **A generic multi-target-panel data model invented now, ahead of any real benzo/nitazene sheet.** Rejected for the same reason [Target Extension Recipe](Target-Extension-Recipe) already gives for not genericizing FTS/XTS's own parsers: with zero real multi-target sheets to generalize from, a schema built now risks being quietly wrong for the third example. `completion_rules.STRIP_TYPES['XTS']['targets']` already has the right *shape* (one entry per target with its own `min_run`) for a future multi-molecule panel to reuse; BTS/MTS/NTS simply have no entry until `build_bts.py`/etc. exist.
- **Re-deriving "in the lab" purely from intake-form rows, ignoring existing dashboard submissions.** Rejected &mdash; would make every one of the ~34 already-tested FTS lots and every XTS lot show as "not in lab" until someone retroactively logs each one, which is neither realistic nor useful on day one.
- **Wiring the new fetch+build step into `weekly-update.yml` now.** Rejected *at the time* (2026-08-23) &mdash; no real intake Sheet ID existed yet. **Done 2026-08-24** once Marya provided it; see the Go-live section below.
- **A live, linked hub card now.** Rejected *at the time* for the same reason. **Done 2026-08-24**, promoted from `card planned` to a real `<a>` link once `progress.html` was actually publishable.

## Reconciled against the real form (2026-08-24)

Marya built the Form and Sheet and asked to confirm access and check for differences. Confirmed access directly (the Drive connector reads the response sheet fine) and pulled the real header row plus the two real test submissions already in it, rather than trusting the draft. Two real discrepancies, both fixed in `build_progress.py`:

- **`BRANCH_BOLO`'s match string was wrong.** The live form's BOLO option reads "Be on the lookout for this brand/lot to purchase," not the drafted "Request a brand/lot to purchase." `parse_intake_rows()` only recognizes exact matches, so every real BOLO submission would have silently fallen through the `# else: blank/unrecognized branch -- skipped` path and never reached the BOLO list at all &mdash; not a crash, just silent data loss, the worse failure mode.
- **One field the draft didn't have.** The real form asks for "Expiration date (month, day, year)" between Lot number and Date received, shifting every column after it by one in `COL`. Fixed the indices and added `expiration` parsing (`group_intake_by_lot`/`merge_lots` now carry it through, most-recent-entry-wins same as `notes`) rather than just re-indexing around a field that's still silently dropped &mdash; the field is real, submitted data, so it shouldn't disappear even though the card UI doesn't display it yet (same as `notes`, which was already data-only before this).

Verified against the actual submitted rows, not synthetic data: downloaded the real sheet, rebuilt it as a genuine `.xlsx` preserving proper date typing (the CSV export shows display strings; the real pipeline's `fetch_drive.py`/`parse_xlsx_sheet()` reads actual Excel date serials, so the fixture needed real `datetime` objects, not text, to test faithfully), and ran the full pipeline. Both of Marya's test rows parse correctly end to end, including the BOLO row's free-text fields containing embedded commas ("Other (use this for dual/triple strips, carfentanil, etc)") &mdash; confirmed proper CSV quoting handles that correctly.

## Live (2026-08-24)

Marya provided the intake sheet's file ID (`1iy-zC7mB6U6QjqG2jtnHPdQqfV3h7GM1veK3493K4IE`) &mdash; matched what this session had already found independently via the Drive connector, a useful cross-check that the right file was identified. Wired into `.github/workflows/weekly-update.yml`: a fetch step (no `--photo-column`, this sheet has none) and a `build_progress.py` call, both after "Build XTS" and before "Build hub" per the existing ordering rule. `build_hub.py`'s `progress.html` argument is no longer optional.

**Caught before it could bite in production**: the publish step's `git add` list in `weekly-update.yml` is hardcoded per file (`fts.html`/`xts.html`/`index.html`), not a glob follow-through from the `cp _build/*.html` line above it. `progress.html` would have been built and copied into the `gh-pages` worktree but never actually `git add`ed or committed &mdash; silently missing from the live site even though the build itself succeeded and reported no error. Added it to the list before the first real run, not after noticing it missing live.

Promoted the hub's "Lot checking progress tracker" card from the static `card planned` placeholder to a real `<a href="progress.html">` link with live stats (lots tracked / fully tested / on the lookout), matching how every other target card looks once its dashboard exists.

Triggered the real `weekly-update` workflow (needs live Google Sheets access, can't be simulated locally) &mdash; succeeded end to end on the first real run, including the new "Fetch lot-intake response sheet" step, confirming Marya's service-account sharing was already correct. Verified live on both `gh-pages` and the public `padproject.info` URL directly: hub shows "53 lots tracked, 7 fully tested, 1 on the lookout," `progress.html` returns 200 with matching `n_lots`/`n_complete`/`n_bolo` in its own data.

**Still open**: a second hub card/link to the intake Form's own shareable (fill-out) URL &mdash; not yet added, since the file metadata available so far is the Form's *edit* URL (`.../edit?...`), and publishing that would expose edit access to anyone who clicked it. Needs the actual "Send" link from Marya, not a guess.

## Hardened against malformed/adversarial spreadsheet entries (2026-08-24)

Marya asked to check the intake pipeline against malicious code injection via spreadsheet entries &mdash; a reasonable question now that a wider set of people (any allow-listed student, not just Marya) can write into a sheet this pipeline reads. Audited both real injection surfaces:

- **DOM/XSS**: confirmed, not assumed, that `progress_template.html` already runs every free-text field it renders (brand, lot, strip type, BOLO product/reason/requester, etc.) through `esc()` before it reaches `innerHTML`, and that `build_progress.py` already uses `common.embed_json_in_script()` (not raw `json.dumps`) for the `</script>`-breakout-safe embedding step. Both were correct from the original build; re-verified line by line rather than taken on faith.
- **Crash-shaped gap, real and fixed**: `common.excel_serial_to_dt()` crashed the *entire* weekly build (not just the one bad row) on a date-like cell containing `"inf"`, `"Infinity"`, `"nan"`, or an absurdly large number &mdash; `float()` parses all of these without error, but `datetime + timedelta` can't represent them (`OverflowError`/`ValueError`), and that arithmetic sat outside the function's `try`/`except`. This function is shared by every build script (FTS, XTS, now intake), so it was a real availability gap across the whole pipeline already, just never triggered before a form existed that a wider group could type into. Fixed to return `None` for any unparseable/out-of-range value; verified against `inf`/`Infinity`/`nan`/`1e300`/empty/garbage input, and that real dates still parse correctly. `build_progress.py`'s quantity-received parsing had the identical shape and got the identical fix, plus a 0&ndash;100,000 sanity bound so a garbage/joke entry can't silently poison a lot's `total_qty`.

## Revisit triggers
- If a strip type gets multiple targets in practice (benzo/nitazene panels), confirm with Marya whether "&ge;25 strips" applies per model molecule or pooled across all of them before adding that strip type's `completion_rules` entry &mdash; the current XTS-shaped `targets` list assumes per-target, unconfirmed for an actual multi-target case.
- No deep link yet from a progress-tracker card into the matching lot's drawer on `fts.html`/`xts.html` (neither template has URL-addressable drawer state today). Plain links to the dashboard page only.
- If `progress.html` is ever wanted gated instead of public, the sibling `drug_trash_dashboard` project's `Publishing-Model` wiki page already has a researched menu of real options (Cloudflare Access, a separate password-protected host) &mdash; Marya confirmed public (like `fts.html`/`xts.html`) is fine for now.

## See also

- [Build Pipeline](Build-Pipeline) &mdash; the `common.py`/`build_fts.py`/`build_xts.py` invariants this extends
- [Data Sources](Data-Sources) &mdash; existing FTS/XTS sheets and service-account access pattern the new intake sheet will follow
- [Automation](Automation) &mdash; where the deferred fetch+build step will go once wired in
- [Target Extension Recipe](Target-Extension-Recipe) &mdash; the per-strip-type hardcoded-config convention this reuses
- [Security Constraints](Security-Constraints) &mdash; escaping rules `progress_template.html`'s `esc()` follows
