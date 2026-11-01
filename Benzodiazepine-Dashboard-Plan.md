---
type: reference
up: "[[Target-Extension-Recipe]]"
related: ["[[Data-Sources]]", "[[Result-Reading-Logic]]", "[[Build-Pipeline]]"]
tags: [benzodiazepine, new-target, data-source, open-questions]
---

# Benzodiazepine Dashboard Plan

Notes for the planned benzodiazepine (BTS) dashboard. Status as of 2026-11-01: **data located and shared with the service account; nothing built yet.** Waiting on answers from the students (open questions below).

## The source sheet

- **Google Sheet "Benzodiazepine data + meta data"**, file ID `1kWht4jpvnkNAitOHxuzRz8EQ9kdopIoZSC-pRiSy8rY`, owner cortizdi@nd.edu, single tab `Sheet1`, range A1:J171 (created 2026-10-29).
- **Shared with the build's service account** `id-dashboard-drive-reader@test-strip-dashboard-505014.iam.gserviceaccount.com` as Reader (confirmed in the sheet's permission list on 2026-11-01). A real fetch from CI has **not** been run yet.
- A related sheet exists, "Iteration Three of New of Benzodiazepine Table" (owner amosley@nd.edu, created 2026-05-26). Not read yet; unknown how it relates.

## What the sheet looks like (first six blocks seen)

This is a lab **summary table**, not a Google Form response log like the FTS/XTS sheets, so the existing `parse_records` pattern does not apply directly.

- One block per benzodiazepine (seen: Alprazolam, Bromazolam, Bromazepam, Clonazepam, Chlordiazepoxide, Clobazam, more below). Each block starts with a header row: drug name in column A, "Brand" in column B, then `100 ng/mL`, `Intensity`, `300 ng/mL`, `Intensity`, `500 ng/mL`, `Intensity`, `1000ng/mL`, `Intensity` (columns C-J).
- Each block lists the same 6 lots: BTNX DOAB25080014, DOAB825100009, DOAB25110011; Tennessee Scientific BZO25050020; WiseBatch FBZO25070002, FBZO25070001. Lot in column A, brand in column B.
- Result cells: `Positive`, or `Negative xN` (N = 1, 2 or 3). Chlordiazepoxide cells are all `Negative x1*` (asterisk unexplained).
- Intensity cells: a number (seen 2, 3, 4), `TBD`, `TBD (not in drive)`, or `N/A` (when the result is Positive). The merged header in rows 2-3 says intensity values will be filled in later.
- No tester, date, expiration, notes or photo columns.
- Column positions are hard-coded in the other builders on purpose (see [[Build-Pipeline]]); the same rule would apply here, re-verified against the header row before each build.

## Open questions (to ask the students)

1. **What does `Negative x3` mean?** Working guess: 3 replicate strips, all read negative; `Negative x1` = 1 of 3 negative and the rest positive. Presumably `Positive` means the test line disappeared, as for FTS/XTS (see [[Result-Reading-Logic]]), and a `Positive` cell means all replicates were positive. Confirm both, and how many replicates each cell stands for.
2. **What is the asterisk in `Negative x1*`** (all Chlordiazepoxide cells)?
3. **Where are lot expirations and strip photos?** Another tab, a Drive folder, or nowhere? Without them the expiration line and photo gallery from the FTS/XTS drawers have nothing to show.
4. **Is this the final layout, or will a Google Form replace it?** And how does the "Iteration Three" sheet relate?
5. **What should the dashboard show first?** Working suggestion: a drug-by-lot sensitivity grid (the lowest concentration at which each strip detects each benzodiazepine), rather than the per-lot summaries used for FTS/XTS, which need data this sheet lacks.
6. **Intensity values:** when will they be filled in, and is the 1-3 "faint" convention from XTS (intensity 1-3 = inconclusive) the same here? Related open design questions (bar colours, faint-line scoring, palette) are listed in [[Target-Extension-Recipe]].
7. **Rows and blocks past the preview:** the preview showed only the first ~40 of 171 rows. Read the full sheet (via the connector or a fetched `.xlsx`) before designing, to count drugs and spot irregular blocks.

## Next steps once answered

Copy `build_xts.py` and its template as the recipe says, but expect a different data model (block parser instead of form rows). Run one CI dry run (`dry_run` input on the weekly workflow) to confirm the service account can export the sheet before building anything on top of it.
