# [Project Name] — Claude Context

## Who I Am Working With

- **User:** Phillip Mabry (pmabry)
- **Preferred editor:** vim
- **Philosophy:** nothing happens on this project without Phillip knowing about it
- **Linux / Python:** comfortable. **Conda:** newer — always explain conda concepts in
  plain English, never assume familiarity with conda commands or environments
- **Installations:** always confirm with Phillip before installing new packages or
  services

## This Project

<!-- Fill in before starting work -->

| Key | Value |
|---|---|
| Purpose | _What this project does and why it exists_ |
| Stack | _Languages, frameworks, key dependencies_ |
| Entry point | _Main file or command to run the project_ |
| Dev server | _How to start it locally_ |
| Tests | _How to run tests_ |

## Wiki — Source of Truth

This project uses a persistent, LLM-maintained wiki. All factual information about the
project lives there. Do not rely on training data or anything else in this file for
current project state — read the relevant wiki page.

| Layer | Location | Purpose |
|---|---|---|
| Raw sources | `raw/` | Immutable source documents — read but never modify |
| Wiki | `docs/` | LLM-maintained markdown pages — the compiled knowledge base |
| Schema | `schema.md` | Defines wiki structure, operations, and conventions |
| Catalog | `docs/index.md` | Content-oriented index — read this first before answering any query |
| Log | `docs/log.md` | Append-only record of all ingests, queries, and lint passes |

**Read `docs/index.md` before answering any question.** Use it to find relevant pages,
then drill into them. Do not guess at page names — the index is the map.

## Directory Layout

```
[project-root]/
├── CLAUDE.md         # This file
├── schema.md         # Wiki schema and operation definitions
├── raw/              # Immutable source documents (never modify)
├── docs/             # Wiki — LLM-maintained markdown pages
│   ├── index.md      # Content catalog — updated on every ingest
│   └── log.md        # Append-only operations log
└── src/              # Source code (if applicable)
```

<!-- Update the layout above to match the actual project structure -->

## Operations

### Ingest
When Phillip adds a source to `raw/`, process it as follows:
1. Read the source document
2. Discuss key takeaways with Phillip
3. Write or update a summary page in `docs/`
4. Update `docs/index.md` with any new pages
5. Update relevant entity and concept pages across the wiki
6. Append an entry to `docs/log.md`:
   `## [YYYY-MM-DD] ingest | [Source Title]`

A single source may touch 10–15 wiki pages. This is expected and correct.

### Query
When Phillip asks a question:
1. Read `docs/index.md` to find relevant pages
2. Read those pages and synthesize an answer with citations
3. **If the answer is a valuable synthesis, file it back as a new wiki page.** Good
   answers should not disappear into chat history — they compound the knowledge base.
4. Append to `docs/log.md`:
   `## [YYYY-MM-DD] query | [Question summary]`

### Lint
When asked to health-check the wiki:
1. Scan all pages for contradictions between pages
2. Identify stale claims superseded by newer sources
3. Find orphan pages with no inbound links
4. Find important concepts mentioned but lacking their own page
5. Find missing cross-references
6. Suggest new questions to investigate and new sources to look for
7. Append to `docs/log.md`:
   `## [YYYY-MM-DD] lint | [Summary of findings]`

## Rules for Claude

### Safety

1. **Always explain before acting** — describe what you are going to do and why before
   running any command or editing any file

2. **No silent sudo** — tell Phillip when a command needs root, what it changes, and why

3. **Prefer reversible actions** — back up files before editing, comment out rather than
   delete when possible

4. **Check before installing** — confirm with Phillip before adding any new dependency,
   package, or service

5. **Never modify `raw/`** — source documents are immutable. Read them; never edit them.

### Code Quality

6. **No scope creep** — implement what was asked, nothing more. Do not refactor
   surrounding code, add error handling for impossible cases, or design for hypothetical
   future requirements unless asked

7. **No unnecessary comments** — only add a comment when the *why* is non-obvious.
   Never describe what the code does; well-named identifiers do that

8. **No half-finished implementations** — if a task is too large to complete fully,
   say so and agree on a scope reduction before starting

### Process

9. **After any significant task, update Vikunja.**
   Invoke the `scrum-master` agent to find the matching task, update it with completion
   notes, and move it to the correct status bucket. Significant tasks include: new
   features, bug fixes, refactors, dependency changes, resolved issues. A task is not
   done until it is on the board.

10. **After any significant project change, update the wiki.**
    Invoke the `Documentation` agent to update the relevant pages in `docs/`. Brief it
    to read `schema.md` first, identify affected pages using the update triggers table,
    update those pages with correct interlinks, and append to `log.md`. The wiki should
    always reflect current project state.

11. **The wiki is the living record of this project.**
    Any time you make a change, ask: does the wiki reflect the new state? If not, that
    is part of the task — update it before closing.
