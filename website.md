---
type: source-summary
up: "[[Architecture-Overview]]"
related: ["[[Automation]]", "[[Publishing-Model]]"]
tags: [design-notes, history, rationale]
---

# Test Strip Lot Testing Dashboards — Design Notes

> **Historical snapshot.** This page is the original design-notes narrative
> (formerly the GitHub wiki `Home.md`), from before the current lab-wide
> setup. Keep it for the "why things are this way" rationale, but trust the
> current source and live site where they disagree. Two sections are
> superseded: the **Live pages** links and §5-6 automation predate the move
> to GitHub Pages (see [Publishing Model](Publishing-Model)) and the move to
> a GitHub Actions weekly rebuild (see [Automation](Automation)). The
> operational map of the running system is [Architecture Overview](Architecture-Overview).

This wiki documents how the FTS (fentanyl) and XTS (xylazine) lot-testing QC
dashboards came to be built the way they are, the decisions behind that
shape, and the open questions for extending this to more test strip targets.
It's written from the build history of this project, not as a spec written
in advance — treat it as "why things are this way," not "how to use the
dashboards" (for that, just open them).

**Live pages:**
- [Program hub](https://claude.ai/code/artifact/8ff9d077-a632-4211-8099-38bfe45aff53) — entry point, links to every target
- [FTS (fentanyl) dashboard](https://claude.ai/code/artifact/bc2b2073-c08d-45c2-93c5-732cc96ec8b8)
- [XTS (xylazine) dashboard](https://claude.ai/code/artifact/901a2781-90ba-452e-8b26-ff5a7636283f)
- [Build pipeline source](https://github.com/PaperAnalyticalDeviceND/test_strip_dashboard) (this repo)

---

## 1. What this is and why it exists

The Lieberman Lab collects lot-testing data for drug-checking test strips
through Google Forms — lab members and outside labs run a batch of strips
against a known positive sample, a water blank, and a panel of likely
interferents, and log the results. That raw data lived only in spreadsheets
with no way to see trends, compare lots, or spot a bad batch at a glance.
The dashboards turn that raw response data into something scannable: which
lots are performing, which substances cause false readings, and — for
xylazine specifically — whether water hardness is suppressing detection.

Each dashboard is a single self-contained HTML file (a claude.ai Artifact):
no server, no database, no external requests at render time. All data and
photos are computed once and embedded directly in the page as JSON and
base64 images. That was a deliberate choice, not a limitation worked around —
see [§2](#2-key-design-decisions).

## 2. Key design decisions

### Static, self-contained pages, not a live web app
Artifacts run under a strict content-security policy that blocks external
requests entirely — no fetching a live API, no loading remote images. Rather
than fight that, the dashboards embrace it: everything (data, photos) is
baked into the HTML at build time. The tradeoff is that "live" means
"as of the last rebuild," not real-time — which is why the [automation
question](#5-automation-cloud-vs-local-and-why-neither-is-fully-solved-yet)
matters.

### Compute from raw responses, not from hand-maintained summary sheets
The original fentanyl spreadsheet had "Summary" and "Summary of unique
brands" tabs the lab maintained partly by hand. Early on we found those tabs
had drifted out of sync with the raw `Responses` data — a real, live example of
exactly the failure mode you'd expect from a hand-maintained aggregate. Every
number on both dashboards is now recomputed directly from individual
submissions on every rebuild. Nothing is trusted from a spreadsheet's own
summary/aggregate tabs.

### Full spreadsheet download + local parsing, not a "read as text" shortcut
The fastest way to pull a Google Sheet's contents is a tool that returns a
natural-language/markdown text representation. It also **silently truncates**
on a large, wide sheet — the first attempt at the fentanyl dashboard used it
and got 28 of 96 real rows back, with no error, no warning, just quietly
wrong. The fix was to download the actual `.xlsx` binary and parse it
directly with `common.py`'s stdlib-only xlsx parser (no `openpyxl`/`pandas`
dependency) — full fidelity, no silent data loss. `text/csv` export is used
as a fallback on sheets small enough that the `.xlsx` export returns inline
rather than auto-saving to a file (see the note on manual-retyping risk in
`prompt_xts.md` in this repo — a real corruption incident, not a
hypothetical one).

### Photos are downloaded, resized, and embedded — not linked
Drive share links can't be used as `<img src>` (CSP blocks it, and they
aren't direct image URLs anyway). Each dashboard downloads every referenced
photo once, shrinks it with macOS `sips` (~640px, moderate JPEG quality) and
embeds it as base64. This keeps files large-ish (the fentanyl dashboard is
several MB) but fully self-contained and fast to view once loaded.

### Every user-submitted field is escaped before it touches the page
This one came from a direct security review, not speculation. Every
free-text field in these forms — brand, lot, tester name, notes — is
attacker-controllable, since anyone who can reach the submission form
controls that text. An early version of both dashboards interpolated these
fields into `innerHTML` completely unescaped: a **confirmed, working stored
XSS vulnerability** (a crafted "Notes" entry would execute in every future
viewer's browser). Fixed by escaping all free-text fields (`esc()` in the
template JS) and hardening the embedded JSON against a `</script>`
tag-breakout. See `common.py`'s `embed_json_in_script()` and the escaping
convention documented in this repo's `README.md`. **Any new field added to a
template must be escaped the same way — this is not optional.**

### One dashboard per target, not one dashboard trying to fit everything
See [§4](#4-extending-to-new-targets) — this was a deliberate, discussed
tradeoff, not an oversight. The public hub page used to state this
reasoning directly in its own footer ("This index links out to each
target's own dashboard rather than merging them into one page, so each
stays independently maintainable while the underlying per-target data
schemas are still settling.") — that sentence was cut from the visible
page on 2026-08-09 as part of a content rewrite (plain-language intro,
Why-we-test/What-we-test/Limitations structure, live stat cards, a test
strip anatomy figure), on the reasoning that a visitor doesn't need the
internal "why this repo is shaped this way" explanation — that's exactly
what this wiki section is for.

### A separate repo, not a folder in `annotated_chemopad`
This work started as `scripts/lot_dashboards/` inside `annotated_chemopad`
(the lab's ChemoPAD ML/PLS project repo). It was moved out into this repo
because it's a genuinely different subject with a different audience — a
subfolder in the same repo still shares history and access with unrelated
ML work, which doesn't actually solve the "these aren't connected" problem,
just organizes around it.

## 3. Result-reading logic differs by target — and that's real, not a bug

The fentanyl strips report a clean binary `Positive`/`Negative`/`Did not run
this`. The xylazine strips instead score line visibility on a 1–10 intensity
scale, sometimes as a range (`"5-10"`) or a comma list (`"2, 3"`) in one
cell. Per lab guidance, **an intensity of 1–3 is treated as effectively
unreadable** and counted the same as a flat "Positive" for both detection
*and* interference purposes — a real viewer in imperfect lighting is likely
to miss a line that faint, in either direction (missing a true detection, or
missing a genuine interferent's line and wrongly calling it clean). Where a
cell holds a range or list, the **lowest** number is used — the most
conservative reading. This logic lives in `build_xts.py`'s `parse_result()`
and is the reason the xylazine build script isn't just a copy of the
fentanyl one with different column numbers.

## 4. Extending to new targets

The lab's broader plan covers fentanyl, xylazine, medetomidine,
benzodiazepines, nitazenes, and multi-target strips (see the hub page's
explainer). Two fentanyl/xylazine builds in, some real structural
differences are now clear enough to generalize from — but we deliberately
haven't built the generic version yet.

**What's genuinely different per target, confirmed from real sheets so far:**
- **Detection threshold isn't comparable across targets.** 200 ng/mL
  (fentanyl) and 2500/1000 ng/mL (xylazine) are set by each product's own
  clinical/forensic relevance, not a shared difficulty scale.
- **Single molecule vs. a class of analogs.** Fentanyl strips test for
  fentanyl. Benzodiazepine and nitazene strips (not yet built) will need to
  test several structurally distinct "model molecules" as a panel, since a
  single headline detection rate for a drug *class* can hide a strip that
  reliably catches some analogs and misses others.
- **Interference panels are chosen per target, not shared.** Xylazine's
  panel is built around other alpha-2 agonists (romifidine, tizanidine,
  clonidine, apraclonidine) because those are what's structurally close to
  xylazine and actually turns up alongside it. Fentanyl's panel is built
  around common cuts/adulterants instead.
- **Result encoding differs by strip brand, not just by target** — see
  [§3](#3-result-reading-logic-differs-by-target--and-thats-real-not-a-bug).
- **Sample conditions tested differ.** Xylazine testing compares DI vs. hard
  tap water; fentanyl testing doesn't (not because it doesn't matter there
  too, but because no one's run that comparison yet).

**Why we haven't built a generic/config-driven parser yet:** with only two
real examples, a "generic" schema risks being generalized from fentanyl's
specific shape and quietly wrong for the third target. The chosen approach —
copy `build_xts.py` (the more general of the two existing scripts, closer to
what a new multi-panel target will need) and its template, adjust the `COL`
mapping, substance list, and result-classification rules for the new
target's sheet — stays deliberately un-clever until a third or fourth real
sheet makes the actual shared pattern obvious. Revisit this once
medetomidine or benzodiazepines are actually being built.

**Column positions are hardcoded, not inferred from header text**, in both
existing build scripts — deliberately, since inferring structure from header
strings is fragile against typos and form-reordering (both of which have
already happened in these real sheets). If a form's question order changes,
these indices go stale *silently* — wrong data in the right shape, not a
crash. Re-verify against a fresh header row before trusting a rebuild after
any form edit.

**Adding a target's card to the hub**: `templates/hub_template.html` +
`build_hub.py` (added 2026-08-09) generate the hub page's live stat chips
by reading `const DATA.overall` back out of each target's *already-built*
dashboard HTML — the same pattern `common.py`'s functions use, extended one
level up. A new target's card starts as one of the `.card.planned` blocks
in the template; promoting it to live means turning it into an `<a
class="card">` linking to `<target>.html`, adding `__<TARGET>_LOTS__` /
`__<TARGET>_SUBS__` / rate-style placeholders to its `.target-stats` row,
and adding the matching `replacements` entries + a `_build/<target>.html`
argument in `build_hub.py`. The GitHub Actions workflow needs a new
fetch+build step for the target mirroring the existing FTS/XTS ones, ahead
of the `Build hub` step (which reads all the just-built dashboards, hub
included last).

## 5. Automation: cloud vs. local

The goal is a weekly rebuild with no manual step. The cloud path looked
blocked for a while, based on a real but incomplete diagnosis — corrected
below once an actual test resolved it.

### Cloud routine (claude.ai scheduled routine) — confirmed working, ambient Drive access
Earlier checks (`list_connectors`, the `/schedule` skill's own connector
check) consistently showed **no Google Drive connector registered** for
cloud `RemoteTrigger` routines, even though the account-level connector
showed as "Connected" in the general claude.ai UI and survived a
disconnect/reconnect. The working theory at the time was that the connector
tool-name prefix seen locally (`mcp__59170adc-5242-42d9-a35c-f748cfef1da1__`)
was scoped to local/chat use only and not attachable to cloud routines via
`mcp_connections`.

That theory was wrong, or at least incomplete. With help from a collaborator
("Chris Sweet's Claude," debugging the same class of problem elsewhere), a
direct test settled it: create a `RemoteTrigger` routine with **no
`mcp_connections` field at all** and see whether Drive access is available
anyway. It was. A diagnostic routine run in the cloud sandbox found 8 tools
under the prefix `mcp__Google_Drive__*` (a human-readable name, not the
UUID-prefixed form seen locally) already present — initially shown as
"still connecting," then loadable via `ToolSearch` with no attachment step —
and a live call to `list_recent_files` succeeded immediately, returning real,
current files from `mlieberm@nd.edu`'s Drive (including the FTS response
sheet itself) with no auth prompt.

**Conclusion: first-party Google Drive access is ambient for cloud
`RemoteTrigger` routines on this account** — no `mcp_connections` entry is
needed, and the two earlier attempts to explicitly attach a `connector_uuid`
were solving a problem that didn't need solving. (A process note: the first
attempt at this diagnostic used `persist_session: false` — the default — so
the routine fired and produced a real answer, but the session transcript
wasn't retrievable afterward and the finding was lost. `persist_session`
needs to be set explicitly at the top level of the trigger body, not nested
under `job_config.ccr`, for a one-time diagnostic routine's output to be
readable after the fact.)

This reopens the cloud path as the likely better long-term automation
choice over local `launchd` (below): no permission-popup problem, no
machine-must-be-awake requirement, and now confirmed to have live data
access without any special connector wiring.

### Cloud routine build-out — code is ready, blocked on GitHub App install
Following up on the ambient-Drive finding above, the real weekly routines
were attempted (not just the diagnostic). Before that, two portability gaps
were fixed in the pipeline itself, since the cloud sandbox is Linux, not
macOS:

- `common.py`'s `process_photo()` previously shelled out to macOS `sips`
  only. It now tries `sips`, then ImageMagick (`magick`/`convert`), then
  Python Pillow, in that order — same behavior locally, now portable to the
  cloud sandbox too.
- `build_fts.py`/`build_xts.py`'s `build_photos_by_lot()` already tolerated
  *individual* photo failures (skip + warn), but a systemic one (e.g. no
  image tool available at all) would have silently produced a "successful"
  build with zero photos in every gallery. Both now hard-fail
  (`RuntimeError`) if every attempted photo fails to process, distinguishing
  "no working image tool" from "one corrupt file."
- `build_xts_from_csv.py` (previously an ad hoc scratch script from the
  manual test run) is now a committed, real part of the pipeline — the CSV
  fallback path documented in `prompt_xts.md`'s gotcha needs it.
- `scripts/weekly_update/` itself had never actually been committed to git
  before this (it existed on disk locally only) — now committed and pushed,
  along with new `prompt_fts_cloud.md`/`prompt_xts_cloud.md` (adapted from
  the local prompts: `mcp__Google_Drive__*` tool names instead of the
  UUID-prefixed local form, plus a `ToolSearch` step since Drive tools start
  deferred in a fresh cloud session).

With that in place, creating the two weekly `RemoteTrigger` routines (cron
`0 0 * * 6` for FTS, `15 0 * * 6` for XTS — Fridays 8pm America/Indianapolis
= 00:00 UTC Saturday while Indianapolis observes EDT; **this drifts an hour
earlier once DST ends around Nov 1, 2026**, since cloud cron is fixed UTC and
doesn't auto-adjust like `launchd`'s local-time scheduling does) failed at
creation with `403: "You don't have access to a repository this routine
uses."` — the cloud environment's GitHub connection can't clone the private
`PaperAnalyticalDeviceND/test_strip_dashboard` repo.

Root cause: GitHub separates **authorization** (OAuth-level, lets an app act
as a user) from **installation** (the app actually granted repo access on a
specific account/org — a separate step). Checking confirmed the "Claude"
GitHub App shows as authorized under the user's personal GitHub account but
**not installed anywhere** — not the personal account, not the org. Only an
org **owner** can install an app on an org (regular members who can create
repos don't have this permission), and Marya is not an owner of
`PaperAnalyticalDeviceND`. Chris Sweet is an owner and has been asked to
install the app on the org and grant it access to `test_strip_dashboard`.

**Status: routines not yet created — blocked on that install.** Once it's
done, creating both routines is the only remaining step (the bodies are
already drafted in this session and just need to be resubmitted).

### Local scheduling (`launchd`) — mechanically works, permission model unresolved, now the fallback
This was built as the fallback while the cloud path looked blocked (see
above — it no longer does, so this is likely not the long-term answer, but
is kept documented since it's the only path proven to fully round-trip a
real rebuild end-to-end so far). The `launchd` LaunchAgent
(`scripts/weekly_update/edu.nd.lieberman.test-strip-weekly-update.plist`,
Fridays 8pm local time — launchd uses the system clock directly, so this
follows DST automatically with no manual UTC conversion, unlike the cloud
cron approach) that runs `run_weekly_update.sh`, which invokes
`claude -p` headlessly once per dashboard using the prompts in
`prompt_fts.md` / `prompt_xts.md`. This part is built, installed, and its
core mechanics (headless MCP tool access, the CSV-fallback data-fetch path,
photo download, build, republish) are **confirmed working end-to-end** by a
real manual test run that rebuilt and republished the live XTS dashboard
correctly.

**What's unresolved is the permission model for unattended runs:**
- `--allowedTools <specific tool names>` (a narrow, scoped allowlist) was
  the first attempt — it did **not** successfully pre-approve the MCP Drive
  tool; the run stalled waiting for an approval that had nowhere to go. The
  exact cause (syntax, or MCP tools needing a different trust mechanism
  entirely) hasn't been root-caused yet.
- `--permission-mode bypassPermissions` **does** work mechanically (this is
  what the successful test run used), but waives *all* permission checks,
  not just the few this task needs — broader than desired for a job with
  real local file/network access, and explicitly rejected as the long-term
  answer.
- **A real "approve via popup once a week" model doesn't exist for this
  invocation shape.** A headless `claude -p` process launched by `launchd`
  has no terminal and no GUI — when it hits a permission gate, there's
  nothing for a human to click. It just stalls. This is worth knowing before
  assuming that option is available.

**Recommended next step (if the cloud path stalls for some other reason):**
debug the narrow-allowlist syntax (why did `--allowedTools` not cover the
specific MCP tool name?) rather than settling for the full bypass — check
whether MCP tool permissions need a different specifier format, or whether
they require a project/global `settings.json` allow-list instead of a CLI
flag. `run_weekly_update.sh` already has the right structure (just needs the
permission flag swapped) and doesn't need to be rebuilt from scratch. But
given §5's finding, try the cloud `RemoteTrigger` route first.

## 6. Open items

- **Cloud automation is set up but not yet proven on its own schedule.**
  Chris Sweet (org owner) installed the GitHub App on `PaperAnalyticalDeviceND`
  with access to `test_strip_dashboard`, which unblocked routine creation.
  Both weekly `RemoteTrigger` routines now exist and are enabled (FTS:
  `trig_01QAco3NRDD9DQNWhtndwoC6`, Fridays 00:05 UTC; XTS:
  `trig_01Pmikmmcg5HiBBqjfcNE3cj`, Fridays 00:15 UTC — see
  [§5](#5-automation-cloud-vs-local)). Neither has fired on its own schedule
  yet (next run ~2026-08-15); the only real-data rebuilds so far were the
  manual ones described in [§7](#7-dashboard-content-and-ui-updates-2026-08-09).
  Worth checking after the first scheduled fire that the Linux
  photo-processing fallback (ImageMagick/Pillow) behaves the same as it did
  in that manual run.
- Medetomidine, benzodiazepine, nitazene, and multi-target dashboards not yet built — no real sheets to build against yet.
- The hub page's "why the numbers aren't comparable" explainer is user-edited copy — check it's still accurate as new targets get added, since it currently only speaks to fentanyl/xylazine specifics.
- If/when a third target sheet exists, that's the right moment to revisit whether `build_fts.py`/`build_xts.py` should be refactored into a shared config-driven parser (see [§4](#4-extending-to-new-targets)) — not before.

## 7. Dashboard content and UI updates (2026-08-09)

A round of content/UX changes, all now live on both dashboards and
committed to `templates/`:

- **Hub navigation.** Both dashboards got a small "← All targets" link back
  to the hub Artifact, so users don't need the browser back button.
- **Interferent filter flipped.** The toggle now reads "Only lots with no
  known interferents" (previously "only lots with a known interferent") —
  people are more often looking for clean lots than flagged ones.
- **XTS-specific: DI-vs-tap de-emphasis.** Removed the "DI vs. tap gap" stat
  card and the tap tile's special highlight color; retitled the water panel
  "Detection of xylazine"; relabeled "tap water" as "hard tap water";
  shortened the explainer paragraph to lab-provided text; replaced the sort
  dropdown's "DI-Tap gap (worst first)" with "less affected by hard water"
  (ascending order — smallest gap first).
- **Interference matrix: structures + plain-language descriptions.** Each
  substance column header now shows a small chemical structure thumbnail
  and a one-line description. Structures are public-domain skeletal
  formulas from Wikimedia Commons (`PD-chem` — verified via two spot-checked
  file pages, consistent with standard practice for this image category),
  embedded as raw inline SVG (no rasterization, no base64 overhead) and
  cited in each dashboard's footer with a link back to the source Wikipedia
  article. One downloaded file (Procaine's) had two malformed
  `<path d="z"/>` elements (empty Illustrator-export artifacts) that threw
  browser console errors; stripped them (zero visual effect, since they were
  `fill:none` no-ops) before embedding.
  Descriptions went through an explicit review pass with the lab and were
  rewritten twice: first from technical language ("alpha-2 adrenergic
  agonist") to plain language, then corrected for accuracy — Procaine *is*
  Novocain, not merely similar to it; Levamisole and Methadone don't have an
  established fentanyl-specific "common cut" association and were reworded
  to drop that claim; Methamphetamine/MDMA on the **FTS** dashboard were
  simplified to just "a stimulant drug" / "a party drug" with no
  drug-supply co-occurrence claim, since that association isn't established
  for fentanyl the way it is for xylazine (XTS's versions of those two keep
  the xylazine co-occurrence text). FTS and XTS now have independently
  authored description sets rather than one shared dict, specifically so
  this kind of per-target accuracy correction is possible without cross-target
  side effects.
- **Both rebuilds used real, fresh data** fetched via the local Google Drive
  connector and built through two background agents (isolated git
  worktrees) rather than in the main session, to avoid pulling ~100+ photo
  downloads through the orchestrating conversation's own context — the same
  reasoning that shaped the original cloud-automation prompt design in
  §5/§7 of this doc. FTS: 96 submissions / 34 lots / 107 photos, zero
  failures. XTS: 72 submissions / 21 lots / 16 photos, zero failures.
  A real coordination bug surfaced during this: the agents' worktrees were
  created *before* the template edits and fresh spreadsheet exports existed
  in the main repo, so they initially had neither — worktree isolation
  means uncommitted changes and gitignored data files don't carry over
  automatically. Fixed by messaging both agents mid-run with explicit `cp`
  instructions. Also, since substance-description wording changed *after*
  the first build+publish for both dashboards, both were built once, then
  had a targeted string-replace patch applied to swap in the finalized
  `SUB_INFO` block and republished — cheaper than re-running the full
  photo-fetch pipeline a second time.
- The hub page's leftover "draft, awaiting edits" flag element had already
  been removed from the visible page in an earlier session; found and
  removed one orphaned unused CSS rule (`.draft-flag`) left behind from that
  cleanup.
