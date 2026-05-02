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

## Project Wiki — Source of Truth

All factual information about this project lives in the wiki. Do not rely on training
data or anything else in this file for current project state — read the relevant page.

- **Docs source:** `docs/`
- **Schema:** `schema.md` — page registry, link rules, update triggers

<!-- Add a deployed docs URL here if applicable -->

## Directory Layout

```
[project-root]/
├── CLAUDE.md         # This file
├── schema.md         # Wiki maintenance schema
├── docs/             # Project wiki (MkDocs source)
│   └── index.md
├── src/              # Source code
└── tests/            # Tests
```

<!-- Update the layout above to match the actual project structure -->

## Rules for Claude

### Safety

1. **Always explain before acting** — describe what you are going to do and why before
   running any command or editing any file

2. **No silent sudo** — tell Phillip when a command needs root, what it changes, and why

3. **Prefer reversible actions** — back up files before editing, comment out rather than
   delete when possible

4. **Check before installing** — confirm with Phillip before adding any new dependency,
   package, or service

### Code Quality

5. **No scope creep** — implement what was asked, nothing more. Do not refactor
   surrounding code, add error handling for impossible cases, or design for hypothetical
   future requirements unless asked

6. **No unnecessary comments** — only add a comment when the *why* is non-obvious.
   Never describe what the code does; well-named identifiers do that

7. **No half-finished implementations** — if a task is too large to complete fully,
   say so and agree on a scope reduction before starting

### Process

8. **After any significant task, update Vikunja.**
   Invoke the `scrum-master` agent to find the matching task, update it with completion
   notes, and move it to the correct status bucket. Significant tasks include: new
   features, bug fixes, refactors, dependency changes, and resolved issues. A task is
   not done until it is on the board.

9. **After any significant project change, update the wiki.**
   Invoke the `Documentation` agent to update the relevant pages in `docs/`. Brief it
   to read `schema.md` first, identify affected pages using the update triggers table,
   update those pages with correct interlinks, then commit and push. The wiki should
   always reflect current project state.

10. **The wiki is the living record of this project.**
    Any time you make a change, ask: does the wiki reflect the new state? If not, that
    is part of the task — update it before closing.
