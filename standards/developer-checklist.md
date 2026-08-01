# Developer Checklist (token-light)

Resumen operativo para `/dev`. **Fuente de verdad** = los standards enlazados;
abrí el archivo completo solo si hay duda o el caso no está cubierto aquí.

## Lecturas obligatorias al arrancar (cortas)

1. Este checklist.
2. `agents/developer/prompt.md` (rol + resumen de chat).
3. `.github/ISSUE_WORKFLOW.md` del repo de producto (si existe).
4. Si declara **GLOBAL_BACKLOG**: leé ese archivo y elegí `G-NN` (algoritmo A).

## Elegir el próximo issue

**A) Multi-repo (GLOBAL_BACKLOG):** filas `G-NN` ascendente → saltá cerrados /
deps abiertas / `in-progress` / otro `in-progress` mismo `scope` en el mismo
repo → anunciá `Próxima global: G-NN → <repo>#N — <título>` y trabajá en ese repo.

**B) Un solo repo:** menor `order-NN` con deps cerradas; no tomes si otro del
mismo `scope:*` ya está `in-progress`.

Detalle: `standards/issue-workflow.md`.

## Al empezar

- Leé el Issue completo (alcance, fuera de alcance, criterios, deps).
- `status:in-progress`; línea `Chat: #N <título corto>` (rename manual).
- Si es ambiguo/bloqueante → parar y reportar.

## Git

- Rama: `issue-<n>-<slug-en-ingles>`
- Commit: `<tipo>(issue-<n>): <imperativo en inglés>`
- Un commit = un cambio lógico
- PR título: `[Issue #<n>] <nombre del Issue>` + template del repo + `Closes #N`

Detalle: `standards/git-workflow.md`.

## Implementar

- No ampliar alcance ni tocar "Fuera de alcance".
- Cumplir todos los criterios de aceptación.
- Standards bajo demanda (no releer enteros si el checklist alcanza):
  - Secrets/env/input: `standards/security-standards.md`
  - Tests/CI: `standards/testing-standards.md`
  - Módulos/capas: `standards/architecture-standards.md`
- Frontend (UI): skill `vercel-react-best-practices` → `SKILL.md` + `rules/`
  puntuales. **No** cargar `FULL_GUIDE.md` salvo auditoría amplia.
  Skills design: `frontend-design`, `web-design-guidelines` cuando aplique.
  Project rules: `.cursor/rules/code-quality.mdc`, `ui-design.mdc` (FE).

## Pre-push (obligatorio, en orden)

```bash
npm run verify:lockfile
npm run lint
npm run test
npm run build
```

`verify:lockfile` = `npm ci` en Linux (Docker). Si falla tras cambiar deps,
regenerá lockfile con Docker (ver `agents/developer/prompt.md`).

## Al cerrar en el chat

1. Qué se implementó (2–4 líneas).
2. PR URL/# + `Closes #N`.
3. Cómo probarlo en local (pasos concretos; obligatorio).

No mergear. Review = `/rev` (Bugbot + Security). No invocar PO/otros agentes.
