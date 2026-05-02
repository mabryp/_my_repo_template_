# _my_repo_template_

A starter kit for new projects using the LLM Wiki pattern.

## Usage

1. Clone this repo into your new project directory:
   ```bash
   git clone https://github.com/mabryp/_my_repo_template_ my-new-project
   cd my-new-project
   ```

2. Re-initialize git so the new project has a clean history:
   ```bash
   rm -rf .git && git init && git branch -m main
   ```

3. Find and replace `[Project Name]` in `CLAUDE.md`, `schema.md`, and `docs/index.md`
   with your actual project name.

4. Fill in the project-specific sections in `CLAUDE.md` (Purpose, Stack, Entry point,
   etc.).

5. Drop source documents into `raw/` and start an Ingest session with your LLM.

## What's included

| File | Purpose |
|---|---|
| `CLAUDE.md` | Claude Code context — identity, rules, and operation definitions |
| `schema.md` | Wiki schema — page registry, link rules, Ingest/Query/Lint workflows |
| `docs/index.md` | Content catalog — LLM reads this first before answering any query |
| `docs/log.md` | Append-only operations log |
| `raw/` | Drop immutable source documents here — never modified by the LLM |
