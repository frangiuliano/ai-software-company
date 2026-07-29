# Issue Workflow — <project-name>

Este proyecto sigue el estándar definido en
`ai-software-company/standards/issue-workflow.md`.

## Extensiones de este proyecto

<!-- Completar al bootstrapear el repo. Borrar este comentario. -->

- **Scope activo:** `scope:mvp` agrupa todos los issues del MVP.
- **Tipos usados:** `type:foundation` para setup/infra/DB, `type:feature` para
  funcionalidad de producto.
- **Labels adicionales:** (ninguno por ahora)
- **GLOBAL_BACKLOG (si multi-repo):** path a `.github/GLOBAL_BACKLOG.md` o
  puntero al repo canónico. Obligatorio para que `/dev siguiente` elija entre
  backend/frontend.

## Notas

- El número de issue en GitHub no coincide necesariamente con el orden de
  ejecución. Usar el label `order-NN` (o `G-NN` en GLOBAL_BACKLOG) para saber
  qué tomar primero.
- El Developer Agent debe leer este archivo antes de elegir el próximo issue.
