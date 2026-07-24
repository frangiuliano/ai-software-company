---
description: Standalone security-focused diff review (@security)
agent: security
subtask: true
---

Run a security-focused review of the current branch/PR diff.

Arguments (optional): `$ARGUMENTS`

- Empty → review branch changes vs `main` (or default base).
- `uncommitted` → only working tree / staged changes.
- `#N` / PR URL → review that PR's diff.

Follow the `@security` agent instructions and
`ai-software-company/standards/security-standards.md`.
Do not implement fixes.
Summarize findings in the Severity | Location | Finding table.
