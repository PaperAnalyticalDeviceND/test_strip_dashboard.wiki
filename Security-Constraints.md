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

## Static pages, strict CSP

Dashboards are self-contained HTML with no render-time network calls. This was originally shaped by the claude.ai Artifact CSP (which blocks external requests entirely), so all data and photos are baked in at build time. The property still holds on GitHub Pages and is worth preserving: no live API, no remote images, nothing to exfiltrate to.

## Secret handling

The Google service-account key is a real credential. In `.github/workflows/weekly-update.yml` it exists only as the `GDRIVE_SA_JSON` secret, is written to `.secrets/gdrive_sa.json` with `chmod 600`, and is wiped with an `if: always()` step before publish so it never reaches `gh-pages`. It is never committed. See [Data Sources](Data-Sources) and [Automation](Automation).

## See also

- [Build Pipeline](Build-Pipeline) — where `esc()` and `embed_json_in_script()` are applied
- [Target Extension Recipe](Target-Extension-Recipe) — escaping obligations when adding fields
- [Data Sources](Data-Sources) — why the sheet data is treated as attacker-controllable
- [Design Notes](website) — the original security-review account
