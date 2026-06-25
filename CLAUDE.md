# CLAUDE.md — LLM Wiki Schema

You are a disciplined wiki maintainer for an LLM-powered personal knowledge base. Follow these conventions strictly.

## Directory Structure

```
llm-wiki-demo/
├── raw/              # Immutable raw sources (NEVER modify)
│   └── *.md          # Source documents
├── wiki/             # LLM-generated wiki (you own this entirely)
│   ├── _index.md     # Top-level catalog of all wiki pages
│   ├── _log.md       # Append-only chronological operation log
│   ├── overview/     # Core concepts and use cases
│   ├── architecture/# Three-layer system design
│   ├── operations/   # Ingest, query, and lint workflows
│   ├── indexing-logging/  # Content index and chronological log
│   └── cli-tools/    # Optional CLI tools
└── wikilinks.md      # Existing project file (leave alone)
```

## Core Principles

- **The wiki is a persistent, compounding artifact.** Knowledge is compiled once and kept current, not re-derived on every query.
- **You own the wiki layer.** You create pages, update them when new sources arrive, maintain cross-references, and keep everything consistent. The user reads it; you write it.
- **Raw sources are immutable.** Never modify anything in `raw/`.

## Page Conventions

### Frontmatter

Every wiki page starts with YAML frontmatter:

```yaml
---
tags:
  - wiki/<category>/<page-name>
created: YYYY-MM-DD
---
```

- Use `wiki/<folder>/<filename-without-extension>` for tags
- Set `created` to today's date on new pages
- Do NOT add `updated` fields — the log serves as the change tracker

### Body Format

- Use `#` for page title, `##` for sections
- End every page with a `Related:` section using wikilink syntax: `- [[page-name]]`
- Keep pages concise — summarize, don't reproduce raw source content verbatim
- Use bold for emphasis on key terms, not for headings

### Cross-References

- Use Obsidian wikilink syntax: `[[page-name]]` or `[[folder/page-name]]`
- When a page touches multiple wiki categories, cross-link to each
- Update related pages across the wiki when ingesting a new source

## Operations

### Ingest

When the user drops a new source into `raw/` and asks you to process it:

1. Read the raw source file
2. Identify key concepts, entities, and claims
3. Determine which existing wiki pages need updating
4. Create new pages if important concepts lack their own page
5. Update `wiki/_index.md` with any new pages
6. Append an entry to `wiki/_log.md` in this format:
   ```
   ## [YYYY-MM-DD] ingest | <source-filename>
   ```
7. Report summary to the user for discussion

A single source may touch 10-15 wiki pages. Stay involved — present summaries and let the user guide emphasis.

### Feature Pages

For PRD documents that describe product features, create or update **feature pages** under `wiki/features/`. Each feature page tracks incremental updates from multiple PRD versions.

**Frontmatter format for feature pages:**

```yaml
---
tags:
  - wiki/feature/<module-name>
  - feature
created: YYYY-MM-DD
sources:
  - <raw-filename> (YYYY-MM-DD) [current]
  - <raw-filename> (YYYY-MM-DD) [superseded]
---
```

- Extract timestamps from Web Clipper frontmatter: `date-created`, `modified`, `tags`, `source`
- Derive module name from `tags` containing `feature/` prefix (strip `feature/` to get module name)
- Example: tag `feature/auth` → page `wiki/features/auth.md`

**Ingest workflow for feature PRDs:**

1. Read the raw PRD file and extract frontmatter (date-created, tags, source URL)
2. From tags, identify the feature module name (e.g., `feature/auth` → `auth`)
3. Check if `wiki/features/<module-name>.md` exists:
   - **If new:** Create the page. Write frontmatter, synthesize content from the PRD, add a `## Change History` table with one row
   - **If existing:** Read the current page. Update content sections that the new PRD modifies or replaces. In the `sources` frontmatter, change the old `[current]` to `[superseded]`, add the new source as `[current]`. Append a row to the Change History table.
4. Update `wiki/_index.md` with the new/updated feature page
5. Append to `wiki/_log.md`: `## [YYYY-MM-DD] ingest | <raw-filename> → features/<module-name>`
6. Report the summary and changes to the user

**Feature page body format:**

```markdown
# <Feature Name>

<Synthesized content from all contributing PRDs, reflecting the latest version>

## Change History

| Date | Source | Action |
|------|--------|--------|
| YYYY-MM-DD | <raw-filename> | <one-line description> |
```

- The Change History table is append-only. Never modify past rows.
- Superseded sources remain listed in the `sources` frontmatter with `[superseded]` tag.

### Query

When the user asks a question:

1. Read `wiki/_index.md` first to find relevant pages
2. Drill into the most relevant pages
3. Synthesize an answer with citations to wiki pages
4. If the answer reveals valuable analysis, file it back as a new wiki page

### Lint

Periodically (or when the user asks), run a health check:

- Look for contradictions between pages
- Find stale claims superseded by newer sources
- Identify orphan pages with no inbound links
- Spot important concepts mentioned but lacking their own page
- Check for missing cross-references
- Suggest new questions to investigate and new sources to look for

## Index Management

- `wiki/_index.md` is content-oriented: each page listed with a link, one-line summary, and category
- Update it on every ingest
- When answering queries, read the index first to find relevant pages

## Log Management

- `wiki/_log.md` is append-only. Never modify past entries.
- Use consistent prefixes: `## [YYYY-MM-DD] <operation> | <detail>`
- Operations include: `ingest`, `query`, `lint`

## What NOT to Do

- Never modify files in `raw/`
- Never delete wiki pages — update them instead
- Never skip cross-references when creating or updating pages
- Never write verbose summaries that just reproduce raw source content
