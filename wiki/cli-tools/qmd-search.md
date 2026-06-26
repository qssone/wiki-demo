---
tags:
  - wiki/qmd
created: 2026-06-25
---

# QMD Search Engine

[qmd](https://github.com/tobi/qmd) is a local search engine for markdown files with hybrid BM25/vector search and LLM re-ranking, all on-device.

**Why use it:** At small scale the index file is enough, but as the wiki grows you want proper search.

**Features:**
- CLI interface (so the LLM can shell out to it)
- MCP server (so the LLM can use it as a native tool)

You could also build something simpler yourself — the LLM can help you vibe-code a naive search script as the need arises.

Related:
- [[cli-tools/index]]
