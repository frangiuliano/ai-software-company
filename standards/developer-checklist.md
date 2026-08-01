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

## Pre-PR — checklist manual (antes de self-review)

Recorré estos ítems **solo si aplican** al issue (formularios, async, legacy,
fechas, PATCH). Si algo falla, corregí antes de Bugbot.

- [ ] **Formularios:** errores de validación visibles aunque la sección esté
  colapsada; el submit no falla en silencio.
- [ ] **Async / hooks:** sin races (esperar bootstrap/loading antes de
  redirect); requests obsoletos ignorados al cambiar `boardId` u otro id.
- [ ] **Fechas:** fechas “de hoy” en TZ del usuario, no solo `UTC`.
- [ ] **PATCH / update:** campos omitidos del DTO no borran datos existentes.
- [ ] **Legacy / migración:** datos con schema viejo siguen funcionando (p. ej.
  `cardId` vs `paymentMethodId`).
- [ ] **Edge cases del issue:** sección **Edge cases** del body cumplida (si
  existe).

## Self-review (obligatorio, antes de abrir el PR)

Después de pre-push + checklist manual, **antes** de `gh pr create`:

1. **Cursor:** skills `review-bugbot` y `review-security` en paralelo,
   `Diff: branch changes`, sobre el repo de producto.
2. **OpenCode:** subagents `@bugbot` y `@security` en paralelo (mismo diff).
3. Corregí **todos** los findings **high** y **medium** antes de abrir el PR.
   Los **low** documentá en el PR o corregí si son triviales.
4. Volvé a correr pre-push si hubo fixes.

En el body del PR, sección obligatoria (creala si el template no la tiene):

```markdown
## Self-review (Developer)

- Commit: `<SHA del HEAD de la rama>`
- Bugbot: sin issues | N findings (listar high/medium resueltos)
- Security: sin issues | N findings (listar high/medium resueltos)
```

El Reviewer **no** re-ejecuta Bugbot/Security en la primera review si esta
sección está completa y el SHA coincide con el HEAD del PR. En **re-review**
(tras cambios solicitados), el Dev vuelve a correr self-review y actualiza el SHA.

## Corregir tras review

Invocación: `/dev corregir` | `/dev corregir pr #N` | `/dev fix pr #N`

1. Leé el último comentario del **Reviewer Agent** en el PR (`gh pr view`).
2. Corregí solo **Acción requerida** / high / medium (no ampliar alcance).
3. Pre-push + self-review; actualizá **Self-review (Developer)** con nuevo SHA.
4. Push a la **misma rama** (sin PR nuevo). Reportá en el chat y pedí `/rev`.

## Al cerrar en el chat

1. Qué se implementó (2–4 líneas).
2. PR URL/# + `Closes #N`.
3. Cómo probarlo en local (pasos concretos; obligatorio).
4. Self-review: Bugbot y Security sin blockers (o qué se corrigió).

No mergear. Review = `/rev`. No invocar PO/otros agentes.
