---
tags:
  - wiki/chronological-log
created: 2026-06-25
---

# Chronological Log

The chronological log is an **append-only record** of what happened and when — ingests, queries, lint passes.

**Tip:** If each entry starts with a consistent prefix (e.g. `## [2026-04-02] ingest | Article Title`), the log becomes parseable with simple unix tools:

```bash
grep "^## \[" log.md | tail -5
```

The log gives you a timeline of the wiki's evolution and helps the LLM understand what's been done recently.

Related:
- [[indexing-logging/index]]
- [[ingest]]
