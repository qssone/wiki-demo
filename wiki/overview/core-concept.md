---
tags:
  - wiki/core-concept
created: 2026-06-25
---

# Core Concept

## Incremental Compilation vs Retrieval

Most people's experience with LLMs and documents works like RAG: upload files, retrieve chunks at query time, generate an answer. This works, but the LLM rediscovering knowledge from scratch on every question. Nothing accumulates.

The LLM Wiki approach is different. Instead of just retrieving from raw documents at query time, the LLM **incrementally builds and maintains a persistent wiki** — a structured, interlinked collection of markdown files.

When you add a new source:
1. The LLM reads it
2. Extracts key information
3. Integrates it into existing wiki pages
4. Updates entity pages, revises topic summaries
5. Notes where new data contradicts old claims

The knowledge is compiled once and kept current, not re-derived on every query.

## Who Does What

- **Human**: curate sources, direct analysis, ask good questions, think about meaning
- **LLM**: summarizing, cross-referencing, filing, bookkeeping, maintaining consistency

Related:
- [[overview/index]]
- [[architecture/index]]
