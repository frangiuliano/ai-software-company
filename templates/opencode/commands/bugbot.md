---
description: Standalone bug-focused diff review (@bugbot)
agent: bugbot
subtask: true
---

Run a bug-focused review of the current branch/PR diff.

Arguments (optional): `$ARGUMENTS`

- Empty → review branch changes vs `main` (or default base).
- `uncommitted` → only working tree / staged changes.
- `#N` / PR URL → review that PR's diff.

Follow the `@bugbot` agent instructions. Do not implement fixes.
Summarize findings in the Severity | Location | Finding table.
