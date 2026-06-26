---
tags:
  - wiki/content-index
created: 2026-06-25
---

# Content Index

The content index is a **catalog of everything in the wiki**. Each page is listed with a link, a one-line summary, and optionally metadata like date or source count. Organized by category (entities, concepts, sources, etc.).

The LLM updates it on every ingest. When answering a query, the LLM reads the index first to find relevant pages, then drills into them.

This works surprisingly well at moderate scale (~100 sources, ~hundreds of pages) and avoids the need for embedding-based RAG infrastructure.

Related:
- [[indexing-logging/index]]
