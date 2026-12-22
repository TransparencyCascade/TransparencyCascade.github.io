# Authoring an /oversight/ page

One page per administration official, at `content/oversight/<official-slug>.md`, rendered by `layouts/oversight/single.html`. The section index is `content/oversight/_index.md` and lists pages automatically. Build with `hugo --gc --minify`; the build fails if a record label is not one of the three allowed values or the brief exceeds six lines.

Pages are written from an internal prospectus but contain only what is sourced here: every row links to a source a reader can open. Do not paste internal notes, KB links, or unsourced claims.

## Front matter

| Field | Required | Type | Notes |
|---|---|---|---|
| `title` | yes | string | Page title, e.g. `"Pete Hegseth: oversight file"`. Used in `<title>` and link text. |
| `official` | yes | string | Name as displayed in the H1 and index. |
| `office` | yes | string | Current position, one line. |
| `description` | yes | string | One or two sentences for meta tags. |
| `last_updated` | yes | date `YYYY-MM-DD` | Shown on the page; set it every time content changes. Falls back to `lastmod`. |
| `brief` | yes | list of strings, max 6 | One line each; inline markdown allowed. |
| `record` | yes | list | See below. |
| `letters` | no | list | Congressional letters and responses. |
| `questions` | yes | list | Open questions. |
| `not_established` | yes | list of strings | Things readers may assume that no source supports. |
| `sources` | yes | list | Full source list. |

`record` item: `label` (exactly `Record`, `Reported` or `Inference`), `claim` (string, inline markdown), `source` (link text, e.g. "DoD Inspector General report, Dec. 2025"), `url`, optional `date` (`YYYY-MM-DD`, the date of the source document; say what kind of date in the claim if it is not the document date).

`letters` item: `date`, `from`, `to`, `subject`, optional `url` (the letter), optional `response` (text, e.g. "Reply received 2026-01-12") and `response_url`. With no `response` the page prints "None on the public record." Only state that once the check was made.

`questions` item: `question`, `holder` (the office that holds the answer, e.g. "DoD Office of the General Counsel"), `document` (the document that would answer it, e.g. "the signed memorandum and its distribution list").

`sources` item: `title`, `url`, optional `note`.

## Label rules

- **Record**: the source is the document itself (filing, order, contract, official's own statement, government publication). Link the document.
- **Reported**: a news report or other third party; we have not seen the underlying document. Link the report.
- **Inference**: our reading. State what would confirm or refute it in the claim. Never use Inference for a fact.
- Attribute accusations to whoever made them. Name private people only if cleared for naming.

## Markdown body

Optional. Anything below the front matter renders under the Brief with no heading; use it sparingly for one short framing paragraph. Everything else belongs in the structured fields so the layout stays uniform. Use plain markdown links; no tables (Substack-bound text is reused).

## Example skeleton (placeholder, do not publish)

```yaml
---
title: "Official Name: oversight file"
official: "Official Name"
office: "Secretary of X"
description: "What Congress could ask, what the record shows, what only Congress can obtain."
last_updated: 2026-01-01
brief:
  - "One-line statement of the main question."
record:
  - label: Record
    claim: "What the document says."
    source: "Document title"
    url: "https://example.gov/doc"
    date: 2026-01-01
letters: []
questions:
  - question: "What is unknown?"
    holder: "Office that holds the answer"
    document: "Document that would answer it"
not_established:
  - "A thing readers may assume that no source supports."
sources:
  - title: "Document title"
    url: "https://example.gov/doc"
---
```

Every page footer prints the last-updated date and links to /corrections/. When a correction of fact is made, update `last_updated` and add the entry to `data/corrections.yaml`.
