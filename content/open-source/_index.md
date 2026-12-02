---
title: "Open Source"
description: "The research tools Transparency Cascade Press has released as open source: Pyrite and Proviso."
date: 2026-12-01
lastmod: 2026-12-01
---

Transparency Cascade Press has released two of its research tools as open source.

Our reporting is built from public records: court dockets, contracts, filings and agency reports, read at the source and kept as linked, dated entries that can be checked. Our standard is that every claim traces to its source, and that a negative finding states exactly where we looked and how. We built these tools to meet that standard, and we publish them so anyone can check how the work is done or do it themselves.

## Pyrite

**Knowledge-as-Code for humans and AI agents.**

A Pyrite knowledge base is a folder of Markdown files with YAML front matter, kept in git. People can read and edit it by hand or with any tool. Pyrite adds typed schemas and validation, full-text and semantic search, a command line, a web interface, a REST API and a server that AI agents can use directly (MCP). Because the files live in git, the history of every entry is kept with it.

- Status: alpha. Version 0.27 is the alpha announcement.
- License: MIT.
- Site: [pyrite.wiki](https://pyrite.wiki)
- Code: [github.com/pyrite-wiki/pyrite](https://github.com/pyrite-wiki/pyrite)

## Proviso

**Verifiable primary-record search, verbatim extraction, and typed outcomes.**

Proviso queries federal, court, regulatory, financial, scholarly and local open-data sources, and every search returns one of five typed outcomes instead of a bare list of results:

- **Hit**: results found.
- **Verified absence**: the right source, searched the right way, with every engine answering, and the record is not there. A negative that can be published, with the exact queries that produced it.
- **Access blocker**: the source refused the search, and the outcome names how.
- **Rate limited**: the search was cut short by the source's limits, which says nothing about whether the record exists.
- **Awaiting human**: the search needs a person to pass a step, and can resume afterward.

An empty list cannot tell "we looked properly and it isn't there" from "the door was shut." If any engine was rate-limited or failed, the tool will not report a verified absence.

- License: Apache 2.0.
- Status: alpha. The latest release is [v0.1.0a2](https://github.com/pyrite-wiki/proviso/releases/tag/v0.1.0a2), a pre-release.
- Code: [github.com/pyrite-wiki/proviso](https://github.com/pyrite-wiki/proviso)

Proviso succeeds evidence-search, which it replaces; existing users can switch with the [compatibility notes](https://github.com/pyrite-wiki/proviso/blob/main/docs/coming-from-evidence-search.md) in its docs.
