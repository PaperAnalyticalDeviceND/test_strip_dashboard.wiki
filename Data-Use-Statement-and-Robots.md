---
type: reference
up: "[[Publishing-Model]]"
related: ["[[Security-Constraints]]", "[[Operational-Runbook]]", "[[Build-Pipeline]]"]
tags: [data-use, robots, ai-crawlers, publishing, open-question]
---

# Data Use Statement and AI-Crawler Opt-Out

Status as of 2026-11-03: the statement page is **live** at `https://padproject.info/test_strip_dashboard/data-use.html` (v1.8 build, final text pushed to `main` as `05af3a1`, live run 41745600928). The root `robots.txt` is **on hold** (see below).

## The statement page

- Modeled on the UNC Opioid Data Lab's "Data Use & Protection Statement" (Marya supplied it). Our version differs because the data describe commercial strips, not client samples, and are meant to be public: it permits viewing, citing and use by programs for purchasing decisions, and prohibits bulk scraping, AI training use and republishing without written permission. Sections: what the data are, permitted uses, prohibited uses, accuracy limits, analytics, enforcement.
- Its own page, `data-use.html`, with a "Data use & protection" button in the footer of the hub, FTS, XTS, progress and methodology pages. Built from `templates/data_use_template.html` by `build_hub.py` (optional 9th and 10th arguments) and published by `weekly-update.yml` (which also `git add`s `data-use.html`). The text sits between `START STATEMENT` and `END STATEMENT` comments in the template; `docs/data_use_statement_draft.md` keeps the earlier draft and notes. Verified before release with a dry run (run 41743967213: button and meta tag on all five pages), then the live run.
- Decisions Marya made on 2026-11-03: the opening is a plain copyright line ("© University of Notre Dame, Lieberman Lab. All rights reserved.") instead of a claim under "copyright, data protection and intellectual property laws"; the no-advertising clause is included (results may not be used in advertising or marketing of any test strip product without written authorization); the sentence saying "No drug samples from clients, and no personal information about people who use drugs, are collected or shown" was cut; the word "indexing" was dropped from the prohibited list (so ordinary search engines are not covered by the ban); and the sentence saying tester names and affiliations are published was removed. The attribution URL is `https://padproject.info/test_strip_dashboard/` and the contact is mlieberm@nd.edu.
- Still true of the site: the FTS and XTS submission logs publish each tester's name and affiliation, and the statement's description of what a submission records still lists "the tester's name and affiliation". The statement no longer says that the log is public; revisit if tester names are ever removed from the logs.
- Page-level opt-out tags (`<meta name="robots" content="noai, noimageai">`, and `noai, noimageai` appended to the usage-stats page's `noindex, nofollow`) are live on every page. They are non-standard, honored by only some crawlers, and affect only these pages.

## robots.txt: why it is on hold

1. **Crawlers read `robots.txt` only at the host root.** `https://padproject.info/robots.txt` currently returns 404, and a copy under `/test_strip_dashboard/` is ignored. This repo cannot do the job by itself.
2. **The root site lives in another repo and is generated.** `padproject.info` is built from the `main` branch of the private repo `PaperAnalyticalDeviceND/PaperAnalyticalDeviceND.github.io` (`build.py` plus Markdown, published to its `gh-pages` branch by `.github/workflows/publish.yml` with `keep_files: false`). A file added to `gh-pages` by hand is deleted at the next publish. The file must be added to `main` and `"robots.txt"` added to `STATIC_FILES` in `build.py` (line 33 at the time).
3. **One file covers the whole host.** A root `robots.txt` also applies to everything else hosted on `padproject.info` (the PAD cards viewer, `pad_dataset_registry`, `drug_trash_dashboard`, and the root pages). Other users of the root site may want bots or AI tools to reach it, so Marya is checking with them first (decision 2026-11-03). Alternatives if they object: a narrower `Disallow` list for only the dashboard paths (`/test_strip_dashboard/`), or rely on the page-level meta tags and the statement.
4. **Policy choice inside the file.** The draft blocks about 30 AI crawler tokens, including user-triggered assistants (`ChatGPT-User`, `Claude-User`, `Perplexity-User`), which stops an AI tool from reading the pages even when a person asks it to. Ordinary search engines stay allowed. Google-Extended and Applebot-Extended only control AI training use, not search.
5. **It is a request, not enforcement.** The site is static GitHub Pages, so there is no way to block a non-compliant scraper; the statement states terms but cannot enforce them, and copyright over factual test results is weak. Notre Dame counsel should look at the wording.

### The draft robots.txt (for when the decision is made)

```
# robots.txt for padproject.info -- opt out of AI training and AI data collection.
# Ordinary search engines (Googlebot, Bingbot, etc.) are not listed and stay allowed.
# robots.txt is a request, not enforcement: compliant crawlers honor it, others do not.
# Terms: https://padproject.info/test_strip_dashboard/data-use.html

User-agent: GPTBot
User-agent: OAI-SearchBot
User-agent: ChatGPT-User
User-agent: ClaudeBot
User-agent: Claude-User
User-agent: Claude-SearchBot
User-agent: anthropic-ai
User-agent: Google-Extended
User-agent: Applebot-Extended
User-agent: PerplexityBot
User-agent: Perplexity-User
User-agent: MistralAI-User
User-agent: DuckAssistBot
User-agent: cohere-ai
User-agent: meta-externalagent
User-agent: meta-externalfetcher
User-agent: FacebookBot
User-agent: Amazonbot
User-agent: Bytespider
User-agent: CCBot
User-agent: Diffbot
User-agent: ImagesiftBot
User-agent: Omgilibot
User-agent: Timpibot
User-agent: AI2Bot
User-agent: Webzio-Extended
Disallow: /
```

To ship it: add it to `main` of `PaperAnalyticalDeviceND.github.io`, add it to `STATIC_FILES` in `build.py`, wait for the publish action, then check `https://padproject.info/robots.txt`. Marya can do this in the GitHub web editor, or it can go in as a pull request.

## See also

- [Security Constraints](Security-Constraints) — the existing external-script and photo rules
- [Publishing Model](Publishing-Model) — how pages reach gh-pages
- [Operational Runbook](Operational-Runbook)
