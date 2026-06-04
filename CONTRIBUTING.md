# Contribuir a Planasa Brand

Esta guía aplica a cualquier repositorio de la
[Planasa Brand Organization](https://github.com/Planasa-Brand-Organization)
que no tenga su propio `CONTRIBUTING.md`. Cubre el flujo de PR estándar
para cambios de código.

Para roles y gobernanza ver [`GOVERNANCE.md`](.github/GOVERNANCE.md).
Para canales de soporte y dónde plantear cada tipo de petición ver
[`SUPPORT.md`](.github/SUPPORT.md).

## ¿Primera contribución? Empieza aquí

→ **[Guía paso a paso para tu primer PR](docs/contributing/getting-started.md)**

End-to-end desde clonar el repo hasta mergear, con comandos copy-paste,
ejemplos buenos y errores comunes.

## Referencia rápida

| Tema | ✅ Do | ❌ Don't | Detalle |
| --- | --- | --- | --- |
| Ramas | `feature/BCR-1234-add-customer-export` | `feature/customer-export`, `bcr1234`, `marcos/wip`, `dev` | [git-flow runbook](docs/runbooks/git-flow.md) |
| Commits | `feat(api): add customer export endpoint [BCR-1234]` | `Update files`, `WIP`, `feat: export` (sin JIRA) | [commit-style rule](docs/contributing/commit-style.md) |
| PRs | Título igual al subject del commit, base `develop`, `## Test plan` rellenado | PR a `master` directo, sin `## Test plan`, título genérico tipo "Update README" | [git-flow runbook](docs/runbooks/git-flow.md) |
| Reviews | Esperar approval de CODEOWNERS + 1 maintainer; responder comments antes de remerge | Auto-merge sin review, "trust me", ignorar comments sin réplica | [GOVERNANCE.md](.github/GOVERNANCE.md) |

Prefijos JIRA permitidos: `BCR`, `BTS`, `ID`, `MAM`, `GIT`.

## Reportar bugs y proponer features

- **Bug**: abre un issue con la plantilla _Bug report_.
- **Feature**: abre un issue con la plantilla _Feature request_.
- **Vulnerabilidad de seguridad**: **no abras issue público**. Sigue
  [`SECURITY.md`](.github/SECURITY.md).
- **Duda no urgente o de soporte**: ver [`SUPPORT.md`](.github/SUPPORT.md)
  para el canal apropiado.

## Reviews

Todos los PRs requieren review humano. `CODEOWNERS` routea automáticamente
a los responsables del path afectado.

Lo que se espera en cada PR:

- Título y commit subject según _Referencia rápida_ (Conventional Commits
  con sufijo `[JIRA-NNN]`).
- `## Summary`, `## Why`, `## Test plan` rellenados — la plantilla la
  heredas automáticamente.
- Si tocas `.claude/**`, `CLAUDE.md`, `AGENTS.md`, `.github/**` o
  `.gitignore`: sección adicional `## Notes` explicitando el cambio.
  CODEOWNERS forzará review humano sobre esos paths.

Las ramas `master`, `develop` y `release/*` están protegidas por enterprise
rulesets. Sólo se mergea con la review aprobada.

## Código de conducta

Se aplica el [`CODE_OF_CONDUCT.md`](.github/CODE_OF_CONDUCT.md) heredado
(adaptado del Contributor Covenant v2.1).

## ¿Dudas?

- Email directo: **`mescartin@planasa.com`**
- Canal genérico (Slack/Teams `#brand`): **pendiente de definir**.
- Dudas estructurales sobre doctrina, branching o convenciones:
  [runbooks y ADRs](docs/) de este repo.
