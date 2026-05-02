# [Project Name] Wiki Schema

**Audience:** LLMs and agents maintaining this wiki  
**Purpose:** Defines wiki structure, page conventions, link rules, and operation workflows  
**Rule:** Read this before writing or editing any page in `docs/`

---

## 1. What This Wiki Is

<!-- Describe what this project is and what the wiki documents -->

This wiki is the single source of truth for [Project Name]. It sits between you and the
raw source documents. Raw sources are immutable — the wiki is the compiled, synthesized,
cross-referenced knowledge base that the LLM builds and maintains.

**Three layers:**
- `raw/` — immutable source documents. Read; never modify.
- `docs/` — this wiki. LLM-owned and maintained.
- `schema.md` — this file. Defines structure and workflows.

---

## 2. Special Files

Two files are foundational to wiki navigation and should be updated on every operation:

### index.md — Content Catalog
`docs/index.md` is content-oriented. It lists every page in the wiki with a link, a
one-line summary, and its category. **The LLM reads this first before answering any
query.** Update it whenever a page is created or significantly changed.

Format:
```markdown
## [Category Name]
- [Page Title](path/to/page.md) — one-line summary
```

### log.md — Operations Log
`docs/log.md` is chronological and append-only. Every ingest, query, and lint pass gets
an entry. Use this consistent prefix format so the log is parseable with unix tools:

```
## [YYYY-MM-DD] ingest | Source Title
## [YYYY-MM-DD] query | Brief question summary
## [YYYY-MM-DD] lint | Brief findings summary
```

Example:
```bash
grep "^## \[" docs/log.md | tail -5   # last 5 operations
grep "ingest" docs/log.md             # all ingests
```

---

## 3. Page Registry

Every page in `docs/`, with its path relative to `docs/` and its one-line purpose.
Update this table whenever a page is created or removed.

| Page | Path | Category | Purpose |
|---|---|---|---|
| Catalog | `index.md` | Navigation | Content-oriented index of all wiki pages |
| Log | `log.md` | Navigation | Append-only record of all operations |

<!-- Add pages here as the wiki grows. Examples:
| Overview | `overview.md` | Concept | High-level summary and thesis |
| [Entity Name] | `entities/name.md` | Entity | Page for a specific person, place, or thing |
| [Topic Name] | `topics/name.md` | Concept | Synthesis of a concept or theme |
| [Source Title] | `sources/name.md` | Source | Summary of a specific source document |
-->

---

## 4. Relationship Vocabulary

Use these labels when describing links between pages:

| Label | Meaning |
|---|---|
| **see also** | Related pages worth reading together |
| **source** | The raw document this page summarizes or draws from |
| **contradicts** | This page's claims conflict with the target — flag explicitly |
| **supersedes** | This page contains newer information than the target |
| **depends on** | This concept requires the target to be understood first |

---

## 5. Link Rules

### Syntax
Always use relative markdown links. Paths are relative to the current file's location
in `docs/`:

```
[Page Title](path/to/page.md)
[Page Title](path/to/page.md#section-anchor)
```

### Required Links
- Every entity or concept page must link to the source pages it draws from
- Every source summary must link to the entity and concept pages it informed
- `index.md` must link to every page in the wiki
- When a page contradicts another, both pages must note the contradiction with a link

### Backlinks
When you add a link from page A to page B, ask whether page B needs a reciprocal link.
If the relationship is meaningful in both directions, add the backlink.

### Link on First Mention
When a page name is mentioned in body text, link it on first mention per section.
Do not repeat the same link more than once per section.

---

## 6. Page Anatomy

### Source Summary Page
```markdown
# [Source Title]

**Type:** Article / Paper / Book / Video / etc.  
**Date:** YYYY-MM-DD  
**Source:** `raw/filename.ext`

## Summary
2–4 sentence summary of the source.

## Key Takeaways
- Takeaway one
- Takeaway two

## Pages Updated
List of wiki pages updated when this source was ingested.

## See Also
Links to related source pages or concept pages.
```

### Entity Page (person, place, thing, project)
```markdown
# [Entity Name]

**Type:** Person / Place / Organization / etc.

## Overview
Brief description.

## Key Facts
- Fact one
- Fact two

## Appearances
Sources and pages where this entity appears.

## See Also
```

### Concept Page (idea, theme, topic)
```markdown
# [Concept Name]

## Overview
What this concept is and why it matters in this domain.

## Current Understanding
Best synthesis of what the wiki knows about this concept.
Note any open questions or contradictions.

## Evidence
- [Source](sources/name.md) — what it contributes
- [Source](sources/name.md) — what it contributes

## Contradictions
Any pages that conflict on this topic, and the current best resolution.

## See Also
```

---

## 7. Operations

### Ingest
Process a new source document:
1. Read the source in `raw/`
2. Discuss key takeaways — confirm emphasis with Phillip
3. Create a source summary page in `docs/sources/`
4. Update or create entity pages for key people, places, things
5. Update or create concept pages for key ideas and themes
6. Note any contradictions with existing pages and update both sides
7. Update `docs/index.md` with new pages
8. Append to `docs/log.md`: `## [YYYY-MM-DD] ingest | [Source Title]`

A single ingest may touch 10–15 pages. This is expected.

### Query
Answer a question:
1. Read `docs/index.md` to identify relevant pages
2. Read those pages and synthesize an answer with citations
3. If the answer is a valuable synthesis — a comparison, analysis, or discovered
   connection — file it as a new page rather than letting it disappear into chat history
4. Append to `docs/log.md`: `## [YYYY-MM-DD] query | [Brief question summary]`

### Lint
Health-check the wiki:
1. Scan for contradictions between pages — flag and resolve where possible
2. Identify stale claims that newer sources have superseded
3. Find orphan pages with no inbound links
4. Find concepts mentioned across pages but lacking their own page
5. Find missing cross-references between related pages
6. Suggest new questions to investigate or new sources to seek
7. Append to `docs/log.md`: `## [YYYY-MM-DD] lint | [Brief findings summary]`

---

## 8. Update Triggers

| Event | What to Update |
|---|---|
| New source ingested | Source summary page, entity pages, concept pages, `index.md`, `log.md` |
| Entity changes state | Entity page, any concept pages that reference it |
| New contradiction found | Both conflicting pages, `index.md` if a new page is created |
| Contradiction resolved | Both pages updated, contradiction note removed or resolved |
| New concept page created | `index.md`, any source or entity pages that should link to it |
| Page deleted | `index.md` entry removed, all inbound links updated or removed |

---

## 9. Writing Conventions

- **Headers:** `#` for page title, `##` for major sections, `###` for subsections
- **Code blocks:** always include the language tag
- **Dates:** ISO format — `2026-05-02`
- **Secrets:** never write passwords, tokens, or API keys — use `<placeholder>`
- **Frontmatter (optional):** if pages use YAML frontmatter, include at minimum:
  `tags`, `date`, `sources` — enables Dataview-style queries if using Obsidian
- **Contradiction notes:** use `!!! warning "Contradiction"` admonition blocks so they
  are visually distinct and easy to find during lint
