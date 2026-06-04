# Planasa Brand

Org de las aplicaciones digitales internas de Planasa. Aquí viven los repositorios de producto, herramientas y plantillas que el equipo de Brand mantiene.

## Qué hay dentro

- **Aplicaciones de producto** — repos por dominio (expediciones, partes, GMAO, CRM, Quality, etc.).
- **`.github`** (este repo) — defaults org-wide: community files heredados, plantillas de issues/PRs y documentación de doctrina.

## Doctrina

Son **buenas prácticas recomendadas** (detalle en [`CONTRIBUTING.md`](../CONTRIBUTING.md)):

- **Branching**: git-flow lite, master-based. `master` = código en producción; `develop` = desarrollo. Toda short-lived branch nace de `master`. Cada versión desplegada a producción se etiqueta (`vX.Y.Z`). Detalle en el [runbook](../docs/runbooks/git-flow.md).
- **Commits**: Conventional Commits, con sufijo JIRA `[<PROJ>-<NNN>]` si el proyecto usa JIRA. Tipos: `feat | fix | docs | style | refactor | test | chore`. Prefijos JIRA habituales: `BCR | BTS | ID | MAM | GIT`.
- **PRs**: plantilla heredada de este repo (`## Summary / ## Why / ## Test plan`). Si tocan paths sensibles (`.claude/**`, `CLAUDE.md`, `AGENTS.md`, `.github/**`) → sección `## Notes`.

## Bootstrap de un repo nuevo

1. Hereda los community files de este `.github` (automático si el repo no define los suyos).
2. Define `.github/CODEOWNERS` con el team del proyecto.
3. Configura branch protection / rulesets en `master` y `develop`.
