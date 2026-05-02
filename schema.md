# [Project Name] Wiki Schema

**Audience:** LLMs and agents maintaining this documentation  
**Purpose:** Tells you what pages exist, how they relate, when to update them, and how
to link them  
**Rule:** Read this before writing or editing any page in `docs/`

---

## 1. What This Wiki Is

<!-- Describe what this project is and what the wiki documents -->

This wiki is the single source of truth for [Project Name]. It documents the
architecture, key components, configuration, and operational procedures for this project.

---

## 2. Page Registry

Every page in `docs/`, with its path relative to `docs/` and its one-line purpose.

| Page | Path | Purpose |
|---|---|---|
| Home | `index.md` | Project overview and quick navigation |

<!-- Add pages here as the project grows. Example:
| Architecture | `architecture.md` | System design and component relationships |
| Configuration | `configuration.md` | Environment variables and config files |
| API Reference | `api.md` | Endpoints, inputs, outputs |
| Runbooks | `runbooks/` | Step-by-step operational procedures |
| Known Issues | `known-issues.md` | Active bugs, landmines, and history |
-->

---

## 3. Relationship Vocabulary

Use these labels to describe the nature of links between pages:

| Label | Meaning |
|---|---|
| **depends on** | This component cannot function without the target |
| **configured by** | Points to config file, env var, or settings that govern this |
| **see also** | Related but not a hard dependency |
| **runbook** | Points to a step-by-step procedure for operating this |

---

## 4. Link Rules

### Syntax

Always use relative markdown links. Paths are relative to the current file's location
in `docs/`:

```
[Page Name](path/to/page.md)
[Page Name](path/to/page.md#section-anchor)
```

### Required Links

- Every component page must link to its dependencies
- Every runbook must link to the component it operates on, and vice versa
- Every known issue must link to the affected component
- When mentioning a component by name, link it on first mention per section

### Backlinks

When you add a link from page A to page B, ask whether page B needs a reciprocal link
back to page A. If the relationship is meaningful in both directions, add the backlink.

---

## 5. Page Anatomy

Standard structure for a component page:

```markdown
# [Component Name]

**Purpose:** One sentence on what this does.

## Overview
Brief description. What it is, what version, how it fits into the project.

## Dependencies
- [Dependency](path/to/page.md) — why it is needed

## Configuration
Key config files, env vars, settings.

## Runbooks
- [Runbook Name](runbooks/name.md) — what it covers

## Known Issues / Gotchas
Landmines specific to this component.

## See Also
Related pages.
```

---

## 6. Update Triggers

When something changes in the project, these pages must be updated:

| Event | Pages to Update |
|---|---|
| New component added | `index.md`, component page (create), any pages that depend on it |
| Component changed | Its page; any page referencing its config or behavior |
| Bug found | `known-issues.md`; note on affected component page |
| Bug resolved | `known-issues.md` (move to history); update component page |
| New runbook | Runbook page; component page Runbooks section |
| Config change | Component page Configuration section |
| Dependency added or removed | Component page Dependencies section |

---

## 7. What Goes Where

| Content Type | Where It Lives |
|---|---|
| What a component is and how it works | Component page |
| Step-by-step procedure | Runbook page |
| Something broke and why | `known-issues.md` |
| Planned future work | `future-improvements.md` |
| Architecture and design decisions | `architecture.md` |

---

## 8. Writing Conventions

- **Headers:** `#` for page title, `##` for major sections, `###` for subsections
- **Code blocks:** always include the language tag (` ```bash `, ` ```python `, etc.)
- **Admonitions:** `!!! danger` for do-not-touch items, `!!! warning` for handle-with-care,
  `!!! note` for gotchas
- **Secrets:** never write passwords, tokens, or API keys — use `<password>`, `<token>`
- **Dates:** ISO format — `2026-05-02`
