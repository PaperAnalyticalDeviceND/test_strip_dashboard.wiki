---
type: concept
up: "[[Result-Reading-Logic]]"
extends: "[[Result-Reading-Logic]]"
related: ["[[Target-Extension-Recipe]]", "[[Build-Pipeline]]"]
tags: [ui, interference, sorting, fts, xts]
---

# Interference Matrix Sort

Both dashboards' Interference Matrix view lets a user sort lots by how strongly one specific interferent substance affects them, independent of the page's general dropdown sort.

## Mechanism

Each substance column header carries two small buttons, ▲ and ▼, placed under the substance's name/description (not on the header cell itself). Clicking one sorts the lot rows by that substance:

- **▲ (strongest first)** — ascending by `min_mg`, the lowest concentration at which the substance was flagged as interfering. Lower mg means the strip is more sensitive to that interferent, i.e. a stronger/worse cross-reaction.
- **▼ (weakest first)** — the same ordering, reversed.
- Lots never tested against that substance (`matrix[code].run === 0`) always sort to the bottom, in either direction.
- Lots tested and clean (`hits === 0`) score as `Infinity`: after every flagged lot, before untested lots.

`subInterferenceScore(lot, code)` and `sortByInterferenceStrength(list, code, dir)` implement this identically in `templates/fts_template.html` and `templates/xts_template.html`. `matrixSort = {code, dir}` is render-local state. Picking a value in the page's general `sortSelect` dropdown clears it, so only one sort control drives the table at a time; a "reset ↺" hint appears next to the "Lot" header to clear it back to the dropdown sort explicitly.

## Why buttons, not a clickable header

The first implementation made the whole `<th>` clickable: click to sort by that substance, click again to flip direction. Marya found this unintuitive, and it also risked shadowing the existing Wikipedia structure-link inside the same header cell (the substance name and structure thumbnail link out to the compound's Wikipedia page). The header's click handler had to special-case `e.target.closest('a')` to keep that link working — easy to get right in code, not obviously safe to a user glancing at the page.

The redesign moved sorting to two small dedicated buttons under the description text, leaving the name/thumbnail area purely a link again, no click-target ambiguity.

## Relation to the dropdown's "fewest interferences flagged" option

This is a separate, coarser sort already in `sortSelect` (`interference_asc`, ranks lots by `l.interferents.length`, how many *different* substances triggered a flag at all, not how strong any one interference was). Marya asked to keep both: the dropdown option answers "which lots have the cleanest overall interference profile," the per-substance buttons answer "which lots react worst to *this* substance specifically."

## Row header links to the lot drawer

The left-column cell (brand + lot number) in each matrix row is also clickable: it opens the same detail drawer as clicking the lot's card in Lots overview, via the existing `openDrawer(brand + '||' + lot)` key already used by the lot cards and the Submission log rows. Only that first cell is a click target (`td.rowhead.brandcell[data-key]`), not the whole `<tr>`, so hovering or clicking an interference data cell (which has its own tooltip) does not fire the drawer. Added 2026-08-11, same session as the per-substance sort buttons above.

## For new targets

Any target built from `xts_template.html` per [Target Extension Recipe](Target-Extension-Recipe) inherits this for free, since it lives in the shared `renderMatrix()` / `SUBSTANCES` rendering rather than per-target logic.

## See also

- [Result Reading Logic](Result-Reading-Logic) — how `min_mg` / `hits` / intensity thresholds are computed per cell
- [Target Extension Recipe](Target-Extension-Recipe) — new targets inherit this matrix UI
- [Build Pipeline](Build-Pipeline) — where the templates live in the build
