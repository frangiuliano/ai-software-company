# Project agents (OpenCode)

This is **investment-intelligence**: a personal investment-research system
(RSS → PostgreSQL → Gemini analysis → Telegram alerts / research desk).
Development is driven by GitHub Issues + PRs using the sibling framework
`ai-software-company` (same workflow as Cursor: `/dev`, `/po`, `/rev`, …).

## What the operator wants from OpenCode

- Run the **same agent roles** as in Cursor (`/dev`, `/rev`, `/po`, `/arch`,
  `/ops`, `/fin`) without burning Cursor quota.
- Use `gh` + `git` for Issues, PRs, commits, and PR comments.
- Deep review via `@bugbot` and `@security` (not Cursor Bugbot/Security skills).
- Keep automated GitHub AI review (`ai-review.yml`) **off** unless explicitly asked.

## Framework location

Resolve `ai-software-company` as a **sibling** of this repo
(e.g. `../ai-software-company`). If missing, ask the user. Do not invent a path.

- Prompts: `ai-software-company/agents/<role>/prompt.md`
- Standards: `ai-software-company/standards/*.md`
- Product extensions: `.github/ISSUE_WORKFLOW.md`

## GitHub

Use the `gh` CLI and `git` for issues, PRs, comments, labels, and checks.
If `gh` is missing, tell the user to install it (`brew install gh`) and run
`gh auth login` — do not fake GitHub API access.
Never commit secrets (`.env`, tokens, keys). Prefer reading `.env.example`.

## Slash commands

| Command | Role |
|---------|------|
| `/dev` | Developer — issue → implementation → PR |
| `/rev` | Reviewer — PR review + `@bugbot` + `@security` |
| `/po` | Product Owner — create/update Issues |
| `/arch` | Architect — design advice |
| `/ops` | DevOps — CI / infra advice |
| `/fin` | Finance Advisor — product/domain advice |
| `/bugbot` | Bug-focused diff review (standalone) |
| `/security` | Security-focused diff review (standalone) |

## Product notes

- Single-tenant research tool; not regulated advice for third parties.
- Stack: NestJS API + Next.js dashboard + PostgreSQL + Telegram.
- Knowledge pack under `knowledge/`; do not paste secrets into free LLM chats.
