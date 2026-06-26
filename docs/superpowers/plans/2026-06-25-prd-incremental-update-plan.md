# PRD Incremental Update Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Enhance the LLM Wiki CLAUDE.md schema and create sample feature pages so that ingesting PRD documents automatically produces incrementally updated wiki pages with change-history tracking.

**Architecture:** Two files change: `CLAUDE.md` gains a "Feature Pages" section with ingest rules; `wiki/_index.md` gains a Features category entry. No existing wiki pages are modified. The plan also creates `wiki/features/` directory with one sample feature page demonstrating the format.

**Tech Stack:** None — pure markdown file edits.

---

### Task 1: Enhance CLAUDE.md with Feature Pages Section

**Files:**
- Modify: `CLAUDE.md`

Add a new section after "## Operations" → "### Ingest" block. The section defines feature page conventions and the PRD ingest workflow.

Insert the following content after line 76 (`A single source may touch 10-15 wiki pages. Stay involved — present summaries and let the user guide emphasis.`) and before "### Query":

```markdown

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
```

- [ ] **Step 1: Write the enhanced CLAUDE.md**

Apply the edit above to `CLAUDE.md`, inserting the new "### Feature Pages" section between the existing "### Ingest" section and "### Query" section.

- [ ] **Step 2: Verify CLAUDE.md structure**

Read `CLAUDE.md` and confirm:
- The new "### Feature Pages" section appears after "### Ingest" and before "### Query"
- All YAML code blocks are properly fenced with triple backticks
- The section is self-contained and doesn't break existing content

### Task 2: Create wiki/features/ Directory and Sample Feature Page

**Files:**
- Create: `wiki/features/` (directory)
- Create: `wiki/features/sample-feature.md`

Create a sample feature page that demonstrates the exact format the LLM will produce during PRD ingest. This serves as a template and verification artifact.

- [ ] **Step 1: Create the features directory**

Run: `mkdir -p wiki/features`

- [ ] **Step 2: Create sample feature page**

Create `wiki/features/sample-feature.md` with this exact content:

```yaml
---
tags:
  - wiki/feature/sample-feature
  - feature
created: 2026-06-25
sources:
  - prd-sample-v1.md (2026-06-25) [current]
---
```

```markdown
# Sample Feature

This is a sample feature page demonstrating the format produced during PRD ingest.

When a real PRD is ingested for this feature, the LLM will:

1. Extract the feature module name from PRD tags (e.g., `feature/auth` → `auth`)
2. Create or update this page with synthesized content from the PRD
3. Track all contributing PRDs in the Change History table below

## Change History

| Date | Source | Action |
|------|--------|--------|
| 2026-06-25 | prd-sample-v1.md | Initial feature page creation |
```

- [ ] **Step 3: Verify sample page format**

Read `wiki/features/sample-feature.md` and confirm:
- YAML frontmatter has correct `tags`, `created`, and `sources` fields
- The Change History table has proper markdown table formatting
- The page follows the exact format specified in CLAUDE.md

### Task 3: Update wiki/_index.md with Features Category

**Files:**
- Modify: `wiki/_index.md`

Add a Features entry to the Categories list in `_index.md`.

- [ ] **Step 1: Edit wiki/_index.md**

Add this line to the Categories list in `wiki/_index.md`, after the `cli-tools/` entry:

```markdown
- [features/](features/sample-feature.md) — Feature pages with incremental PRD tracking
```

The final Categories section should read:

```markdown
## Categories

- [overview/](overview/index.md) — Core concepts and use cases
- [architecture/](architecture/index.md) — Three-layer system design
- [operations/](operations/index.md) — Ingest, query, and lint workflows
- [indexing-logging/](indexing-logging/index.md) — Content index and chronological log
- [cli-tools/](cli-tools/index.md) — Optional command-line tools
- [features/](features/sample-feature.md) — Feature pages with incremental PRD tracking
```

- [ ] **Step 2: Verify _index.md**

Read `wiki/_index.md` and confirm the Features entry is present and correctly linked.

---

## Verification

1. **Structure check:** `find wiki/ -type f | sort` should show all existing pages plus `wiki/features/sample-feature.md`
2. **CLAUDE.md check:** Read the file — the "### Feature Pages" section should be between "### Ingest" and "### Query"
3. **Link check:** Open `wiki/_index.md` in Obsidian — the features/ link should resolve to the sample page
4. **Format check:** Open `wiki/features/sample-feature.md` — frontmatter and Change History table should render correctly
5. **raw/ untouched:** Confirm no files in `raw/` were modified
