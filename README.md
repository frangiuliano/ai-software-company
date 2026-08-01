# ai-software-company

Marco de trabajo para un equipo de agentes de desarrollo de software.

## Estructura

```
ai-software-company/
├── agents/
│   ├── product-owner/   # Transforma ideas en Issues de GitHub
│   ├── architect/       # Asesora sobre diseño y estructura
│   ├── devops/          # Asesora sobre CI/CD, infra y deploy
│   ├── developer/       # Implementa Issues en repos de producto
│   └── reviewer/        # Revisa PRs antes del merge
├── .cursor/commands/    # Slash commands (/dev, /rev, /po, /arch, /ops)
├── standards/
│   ├── git-workflow.md          # Branches, commits y PRs
│   ├── issue-workflow.md        # Labels y orden de ejecución
│   ├── agent-workflow.md        # Cuándo actúa cada agente
│   ├── developer-checklist.md   # Arranque liviano para /dev (token-light)
│   ├── security-standards.md    # Reglas de seguridad
│   ├── testing-standards.md     # Convenciones de testing y CI
│   └── architecture-standards.md # Estructura de módulos y capas
└── templates/
    ├── cursor/                  # Slash commands para Cursor
    ├── opencode/                # Commands + agents para OpenCode
    └── github/
        ├── labels.json         # Labels estándar para bootstrap
        └── ISSUE_WORKFLOW.md   # Template de extensiones por proyecto
```
## Flujo del equipo

```
PO → (Architect si aplica) → Issues → Developer (pre-push + self-review) → PR → CI → Review (/rev) → Merge manual
         ↑                              ↑
       DevOps (CI/infra)            DevOps (si CI falla)
```

Detalle completo en [`standards/agent-workflow.md`](standards/agent-workflow.md).

## Estándares

| Estándar | Propósito |
|----------|-----------|
| [`git-workflow.md`](standards/git-workflow.md) | Branches, commits, PRs |
| [`issue-workflow.md`](standards/issue-workflow.md) | Labels, orden, selección de issues |
| [`agent-workflow.md`](standards/agent-workflow.md) | Triggers y encadenamiento de agentes |
| [`developer-checklist.md`](standards/developer-checklist.md) | Arranque liviano de `/dev` (standards bajo demanda) |
| [`security-standards.md`](standards/security-standards.md) | Secrets, input externo, IA |
| [`testing-standards.md`](standards/testing-standards.md) | Tests, pre-push, CI |
| [`architecture-standards.md`](standards/architecture-standards.md) | Módulos, capas, decisiones |

## Agentes

| Agente | Tipo | Atajo | Prompt (fuente de verdad) |
|--------|------|-------|---------------------------|
| Product Owner | Ejecución | `/po` | `agents/product-owner/prompt.md` |
| Architect | Asesoría | `/arch` | `agents/architect/prompt.md` |
| DevOps | Asesoría | `/ops` | `agents/devops/prompt.md` |
| Developer | Ejecución | `/dev` | `agents/developer/prompt.md` |
| Reviewer | Gate | `/rev` (Cursor u OpenCode; AI Review opt-in apagado) | `agents/reviewer/prompt.md` |

Security y QA no tienen agente dedicado: viven en estándares + self-review del
Developer (Bugbot/Security pre-PR) + Reviewer + CI.

### Slash commands

En Cursor u OpenCode, escribí `/` y elegí el comando. Ejemplos:

- `/dev siguiente` — próximo issue hasta PR (incluye self-review pre-PR)
- `/dev 8` — issue #8 hasta PR
- `/dev corregir pr #12` — fixes tras veredicto del Reviewer
- `/rev 12` — review del PR #12
- `/po <idea>` — crear Issues
- `/arch <pregunta>` — asesoría de diseño
- `/ops <tema>` — CI / infra
- `/bugbot` / `/security` — (OpenCode) reviews profundos standalone

Instalación Cursor: [`templates/cursor/README.md`](templates/cursor/README.md).
Instalación OpenCode: [`templates/opencode/README.md`](templates/opencode/README.md).

## Templates por repo de producto

Al crear un repo de producto, copiá:

| Origen | Destino en el repo de producto |
|--------|-------------------------------|
| `templates/github/ISSUE_WORKFLOW.md` | `.github/ISSUE_WORKFLOW.md` |
| `templates/github/PULL_REQUEST_TEMPLATE.md` | `.github/PULL_REQUEST_TEMPLATE.md` |
| `templates/github/workflows/ci.yml` | `.github/workflows/ci.yml` |
| `templates/github/labels.json` | Usar para crear labels en GitHub (ver `issue-workflow.md`) |
| `templates/cursor/commands/*.md` | `.cursor/commands/` |
| `templates/opencode/**` | `.opencode/` + `AGENTS.md` + `opencode.json` (ver README) |

El PR template y el workflow de CI deben vivir en cada repo de producto
(porque GitHub los lee desde ahí).