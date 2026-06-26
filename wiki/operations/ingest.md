---
tags:
  - wiki/ingest
created: 2026-06-25
---

# Ingest

Drop a new source into the raw collection and tell the LLM to process it.

**Typical flow:**

1. LLM reads the source
2. Discusses key takeaways with the user
3. Writes a summary page in the wiki
4. Updates the index
5. Updates relevant entity and concept pages across the wiki
6. Appends an entry to the log

A single source might touch 10-15 wiki pages. You can ingest one at a time (staying involved) or batch-ingest many sources with less supervision.

Related:
- [[operations/index]]
- [[chronological-log]]
