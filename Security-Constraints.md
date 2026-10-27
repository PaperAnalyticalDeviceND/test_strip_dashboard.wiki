---
type: concept
up: "[[Architecture-Overview]]"
related: ["[[Build-Pipeline]]", "[[Data-Sources]]", "[[Target-Extension-Recipe]]"]
tags: [security, xss, escaping, secrets]
---

# Security Constraints

The non-negotiable safety rules of the pipeline. These came from a real security review, not speculation.

## Every user-submitted field is hostile

Every free-text field in the forms (brand, lot, tester name, notes, and more) is controlled by anyone who can reach the submission form. An early version interpolated these fields into `innerHTML` unescaped, which was a confirmed, working stored XSS: a crafted "Notes" entry would execute in every future viewer's browser.

Two defenses, both required:

- **`esc()` in the template JS** escapes every free-text field before it is written into the page.
- **`common.embed_json_in_script()`** neutralizes `</script` sequences in the embedded JSON so a malicious field cannot break out of the surrounding `<script>` tag. HTML tokenization does not respect JS string boundaries, so this matters even for text "inside a string."

**Any new field added to a template must be escaped the same way. This is not optional.** If you add a new report format that is ever embedded raw into HTML, run it through `embed_json_in_script()` or the JS `esc()`. See [Target Extension Recipe](Target-Extension-Recipe).

**A third defense, added 2026-09-04 for the unified BOLO merge** (see [Lot Checking Progress Tracker](Lot-Checking-Progress-Tracker#unified-bolo-merge-report-an-interference--suggest-a-product-2026-09-04)): `common.sanitize_text()` strips non-printable control characters and caps free-text field length (default 800 chars, with an ellipsis) server-side, before a field is even embedded. This is not an XSS defense — `esc()`/`embed_json_in_script()` already cover that — it guards against a different failure shape: a pathologically long or garbled paste bloating the page or breaking a table layout. Applied to every free-text field on both the intake form's and the feedback form's parsers.

A recent example of applying this correctly: the 2026-08-12 lot-summary feature (see [Build Pipeline](Build-Pipeline#lot-summary-plain-language-notes-aware-word-capped-but-not-note-truncating)) surfaces real tester free-text notes verbatim inside a summary sentence injected via template-literal `innerHTML` — exactly the shape of the original XSS. Each note is passed through `esc()` individually before being joined into the sentence.

## Static pages, strict CSP — one deliberate exception as of 2026-08-12

Dashboards are static HTML with all data baked in at build time and no live API. This was originally shaped by the claude.ai Artifact CSP (which blocks external requests entirely). On GitHub Pages it is still worth preserving: no live API, nothing to exfiltrate to, no third-party images.

**Same-site photo files (v1.6, 2026-10-27).** Photos are no longer embedded in the page. Each is published as its own 1200 px JPEG under `photos/v1/` on the same site, and the page embeds only a small thumbnail (about 320 px) and loads the full file when a photo is opened. The requests go to our own origin only. The file names are `sha256(Drive file id)[:24]`, so they are not guessable from the lot or tester, though the files are public to anyone with the URL. Every hosted file goes through the same metadata strip as before (see below), and at 1200 px handwriting on the sheet photos (tester first names) is legible, which was not true at 480 px. Originals stay only in Drive.

**One deliberate exception**: all three pages (hub, FTS, XTS) load a GoatCounter analytics script (`//gc.zgo.at/count.js`, reporting to `liebermandashboards.goatcounter.com`), added 2026-08-12 at Marya's request to track page views and which in-page view (Lots overview / Interference matrix / Submission log) gets used. This was a considered choice, not an oversight:

- GoatCounter doesn't use cookies, doesn't set persistent visitor identifiers, and doesn't do cross-site tracking — it dedupes a "unique visitor" via a same-day salted hash that's discarded, not a re-identifiable ID. See the analytics-options discussion that led here (not yet filed as a decision page; the choice and reasoning live in this conversation for now).
- Currently hosted on GoatCounter's free tier (`liebermandashboards.goatcounter.com`); a self-hosted migration is planned once server infrastructure is confirmed (asked Chris Sweet 2026-08-12). "Individual pageviews" and non-expiring data retention are both enabled on the account specifically so that migration doesn't lose history.
- Deployment scaffolding for the eventual self-hosted instance lives at `analytics/goatcounter/docker-compose.yml` in this repo, not yet in use. A separate, already-working piece, `analytics/goatcounter/pull_stats.py`, pulls usage stats via the GoatCounter API on a weekly schedule and commits them into git history (`analytics/goatcounter/snapshot.json`) — see [Operational Runbook](Operational-Runbook) for how it works and a debugging note from getting it running.
- This is the only external script on any of the three pages. If a second one is ever proposed, treat it with the same scrutiny — this project's "nothing to exfiltrate to" property is worth defending, not eroding by default.

## Secret handling

The Google service-account key is a real credential. In `.github/workflows/weekly-update.yml` it exists only as the `GDRIVE_SA_JSON` secret, is written to `.secrets/gdrive_sa.json` with `chmod 600`, and is wiped with an `if: always()` step before publish so it never reaches `gh-pages`. It is never committed. See [Data Sources](Data-Sources) and [Automation](Automation).

## Strip metadata from every photo before it goes on a page (2026-09-25)

Phone photos carry hidden metadata: GPS coordinates, device make and model, capture timestamp, sometimes an embedded thumbnail, and possibly XMP/IPTC fields. Anything embedded in a public page, a published mockup, or a wiki image ships those bytes too. **Strip the metadata from every photo that goes on the web, and check the result rather than assuming.**

**What we found.** While embedding a photo in a design mockup on 2026-09-25, the photo turned out to carry GPS data, which prompted an audit of the live dashboards. Decoding the base64 gallery photos in the published pages showed:

| Page | Gallery photos | With an EXIF block | With a GPS tag |
|---|---|---|---|
| `fts.html` | 135 | 129 | 42 |
| `xts.html` | 56 | 55 | 4 |

**Cause.** `common.process_photo()` resizes and re-encodes each photo, but re-encoding does not remove metadata by itself. The ImageMagick command (the one CI uses, since `sips` is macOS-only) has no `-strip`, and the `sips` path keeps metadata as well. Only the Pillow fallback drops it, because it re-saves without passing `exif=`.

**Status as of 2026-10-02: fixed and live.** `common.process_photo()` now strips every photo on all three code paths (ImageMagick `-strip`, plus a lossless JPEG segment stripper, `strip_jpeg_metadata()`, applied after the `sips`, ImageMagick and Pillow paths; it keeps only the orientation tag so photos stay upright). Tested on a synthetic photo with GPS (GPS removed, pixels byte-identical) and on the real photos (only orientation left). After the 2026-10-02 rebuild the live pages hold **0 of 191** photos with a GPS tag or EXIF block (previously 42 of 135 FTS and 4 of 56 XTS). **Still open:** every earlier rebuild is a commit on `gh-pages`, so the old GPS-bearing builds remain in that branch's git history and can be fetched by anyone; whether to rewrite that history is a separate decision for Marya.

**The rule, for any photo:**

- **Strip.** Any of these works: `magick in.jpg -strip out.jpg`; `exiftool -all= in.jpg`; or re-save with Pillow (`Image.open(p).convert("RGB").save(out, "JPEG", quality=88)`), which drops EXIF because it is not passed through.
- **Verify.** The output should have no `Exif\x00\x00` block near the start of the file, and Pillow's `Image.open(f).getexif()` should be empty (GPS is tag `34853`). Do this on the final bytes that ship, not on the source file.
- **Look at the pixels too.** Stripping metadata does nothing about what is visible: address labels, faces, screens, reflections, or handwriting in the frame.

See also [Data Sources](Data-Sources#photo-handling-notes) and [Build Pipeline](Build-Pipeline).

## See also

- [Build Pipeline](Build-Pipeline) — where `esc()` and `embed_json_in_script()` are applied
- [Target Extension Recipe](Target-Extension-Recipe) — escaping obligations when adding fields
- [Data Sources](Data-Sources) — why the sheet data is treated as attacker-controllable
- [Design Notes](website) — the original security-review account
