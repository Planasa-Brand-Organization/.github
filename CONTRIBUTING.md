# Contribuir a Planasa Brand

Esta guía aplica a cualquier repositorio de la
[Planasa Brand Organization](https://github.com/Planasa-Brand-Organization)
que no tenga su propio `CONTRIBUTING.md`.

Las convenciones de ramas y commits que siguen son **buenas prácticas
recomendadas**, no obligatorias. Si tu proyecto trabaja con tickets de JIRA,
recomendamos seguirlas al pie de la letra (commits Conventional + sufijo
`[JIRA-NNN]`, ramas `feature/<JIRA>-<NNN>-<slug>`). Si **no** trabajas con
JIRA, eres libre de organizar las ramas como prefieras, siempre respetando
las reglas mínimas de abajo.

## Reglas mínimas (siempre)

Independientemente de cómo organices el trabajo:

- **`master`** es la rama con el código **desplegado en producción**. No se
  commitea directamente; sólo recibe merges revisados.
- **`develop`** es la rama de **desarrollo / integración**.
- **Cada versión desplegada a producción se etiqueta** con un tag
  (`vMAJOR.MINOR.PATCH`, p. ej. `v1.5.0`) sobre el commit de `master` que se
  despliega.

## Buenas prácticas recomendadas

Para roles y gobernanza ver [`GOVERNANCE.md`](.github/GOVERNANCE.md).
Para canales de soporte ver [`SUPPORT.md`](.github/SUPPORT.md).
El modelo de ramas completo está en el
[git-flow runbook](docs/runbooks/git-flow.md) y el estilo de commits en la
[commit-style rule](docs/contributing/commit-style.md).

| Tema | Recomendado | Evita |
| --- | --- | --- |
| Ramas (con JIRA) | `feature/BCR-1234-add-customer-export` | `marcos/wip`, `dev` |
| Ramas (sin JIRA) | nombre descriptivo, p. ej. `feature/add-customer-export` | nombres opacos tipo `test`, `tmp` |
| Commits | `feat(api): add customer export endpoint [BCR-1234]` | `Update files`, `WIP` |
| PRs | Título = subject del commit, base `develop`, `## Test plan` rellenado | PR a `master` directo, título genérico |
| Reviews | Approval de los responsables antes de mergear | auto-merge sin review |

Prefijos JIRA habituales (si aplican): `BCR`, `BTS`, `ID`, `MAM`, `GIT`.

## ¿Primera contribución? Empieza aquí

→ **[Guía paso a paso para tu primer PR](docs/contributing/getting-started.md)**

End-to-end desde clonar el repo hasta mergear, con comandos copy-paste,
ejemplos buenos y errores comunes.

## Reportar bugs y proponer features

- **Bug / feature**: abre un issue describiendo el caso (repo, versión,
  pasos para reproducir).
- **Vulnerabilidad de seguridad**: **no abras issue público**. Sigue
  [`SECURITY.md`](.github/SECURITY.md).
- **Duda no urgente o de soporte**: ver [`SUPPORT.md`](.github/SUPPORT.md)
  para el canal apropiado.

## Reviews

Se recomienda review humano en todos los PRs. Si el repo define `CODEOWNERS`,
routea automáticamente a los responsables del path afectado.

En cada PR conviene:

- Título y commit subject claros (Conventional Commits; con sufijo
  `[JIRA-NNN]` si trabajas con JIRA).
- `## Summary`, `## Why`, `## Test plan` rellenados (plantilla heredada de
  este repo si el repo no define la suya).
- Si tocas paths sensibles (`.claude/**`, `CLAUDE.md`, `AGENTS.md`,
  `.github/**`, `.gitignore`): sección adicional `## Notes` explicitando el
  cambio.

## Código de conducta

Se aplica el [`CODE_OF_CONDUCT.md`](.github/CODE_OF_CONDUCT.md) heredado
(adaptado del Contributor Covenant v2.1).

## ¿Dudas?

- Email directo: **`mescartin@planasa.com`**
- Canal genérico (Slack/Teams `#brand`): **pendiente de definir**.
- Dudas estructurales sobre branching o convenciones:
  el [git-flow runbook](docs/runbooks/git-flow.md) de este repo.
