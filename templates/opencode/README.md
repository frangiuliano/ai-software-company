# OpenCode bootstrap (agent shortcuts)

Atajos y subagents para usar el marco `ai-software-company` desde
[OpenCode](https://opencode.ai) (Desktop o TUI). La lógica vive en
`agents/*/prompt.md`; estos archivos solo invocan el rol correcto.

## Instalación en un repo de producto

Desde la raíz del repo de producto (ej. `investment-intelligence`):

```bash
FRAMEWORK=../ai-software-company   # ajustá el path si hace falta

mkdir -p .opencode/commands .opencode/agents
cp "$FRAMEWORK/templates/opencode/commands/"*.md .opencode/commands/
cp "$FRAMEWORK/templates/opencode/agents/"*.md .opencode/agents/
cp "$FRAMEWORK/templates/opencode/AGENTS.md" .
cp "$FRAMEWORK/templates/opencode/opencode.json" .
```

Abrí **esa carpeta del producto** en OpenCode Desktop (idealmente con
`ai-software-company` como sibling en el mismo padre, p.ej. `Projects/`).

## Requisitos

- `gh` autenticado (`gh auth status`) para Issues / PRs / comentarios.
- Modelo: cualquiera configurado en OpenCode (free Zen ok para empezar).
- No hace falta MCP de GitHub al inicio: `gh` alcanza. MCP es opcional
  (ver docs de OpenCode); puede consumir mucho contexto.
- `opencode.json` permite leer el sibling `../ai-software-company/**` via
  `external_directory` (y niega edits ahí). Si el framework está en otra ruta,
  agregá el path absoluto bajo `permission.external_directory`.

## Uso

En el input de OpenCode, escribí `/` y elegí el comando:

| Comando | Ejemplo | Efecto |
|---------|---------|--------|
| `/dev` | `/dev siguiente` | Próximo issue → implementación → PR |
| `/dev` | `/dev 8` | Issue #8 → PR |
| `/rev` | `/rev 12` | Review del PR + `@bugbot` + `@security` |
| `/po` | `/po <idea>` | Crear/actualizar Issues |
| `/arch` | `/arch <pregunta>` | Asesoría de arquitectura |
| `/ops` | `/ops <tema>` | CI / infra |
| `/fin` | `/fin <consulta>` | Dominio financiero / alertas |
| `/bugbot` | `/bugbot` o `/bugbot 12` | Solo review de bugs |
| `/security` | `/security` | Solo review de seguridad |

Subagents también invocables con `@bugbot` y `@security`.

## Qué no se migra automáticamente

| Cursor | OpenCode |
|--------|----------|
| Skills `review-bugbot` / `review-security` | Agents `.opencode/agents/bugbot.md` + `security.md` |
| MCP GitHub del IDE | `gh` CLI (o MCP opcional en `opencode.json`) |
| `ai-review.yml` automático | **Sin cambios** — sigue opt-in / apagado |

## Privacidad (modelos Free de Zen)

Los modelos free de OpenCode Zen pueden usar chats para mejorar el modelo.
No pegues `.env`, tokens ni datos sensibles de trabajo.
