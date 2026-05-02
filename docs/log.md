# Log

Append-only record of all wiki operations. Never edit past entries.

Format: `## [YYYY-MM-DD] operation | description`

```bash
grep "^## \[" docs/log.md | tail -5    # last 5 operations
grep "ingest" docs/log.md              # all ingests
grep "lint" docs/log.md                # all lint passes
```

---

## [YYYY-MM-DD] init | Wiki initialized
