---
description: Estilo de commits, PR y ramas para este repo. Doctrina autoritativa enforced por la skill commit-flow.
---

# Commits

Conventional Commits **obligatorio** con sufijo JIRA cuando aplica:

```
<type>(<scope>): <description> [<JIRA>-<NNN>]
```

- El mensaje de commit va **íntegramente en inglés** (subject y body). Es un
  artefacto de máquina que se lee en `git log` y en el contexto del código, no
  documentación humana.
- `<type>` ∈ `feat | fix | docs | style | refactor | test | chore`.
- `<scope>` opcional, lowercase, single token.
- `<description>` imperativa, en inglés, ≤ 72 chars, sin punto final.
- `[<JIRA>-<NNN>]` se auto-extrae de la rama si es `feature/*` o `hotfix/*`.
  Para `release/*`, `develop`, `master` se omite.
- Cuerpo (opcional) explica el *por qué* en inglés, wraps a 72 cols, blank
  line tras el subject.
- No commitees archivos que probablemente contengan secretos (`.env`,
  `credentials.json`). Si necesitas commitearlos, avisa primero.
- Crea **nuevos** commits, no `--amend` salvo que el usuario lo pida.

Co-author footer:

```
Co-Authored-By: Claude <noreply@anthropic.com>
```

Inclúyelo cuando Claude escribió la mayoría sustantiva del cambio. Si el
usuario sólo pidió formatear o reword, omítelo.

# Pull Requests

- No abras PRs sin autorización explícita.
- Título <70 chars, imperativo, mismo formato que el commit subject.
- Cuerpo redactado por la skill `pr-body` (de `claude-sanbox`):

  ```markdown
  ## Summary

  - <bullet 1>
  - <bullet 2>

  ## Why

  <1-3 frases. Motivo no derivable del diff.>

  ## Test plan

  - [ ] <prueba ejecutada localmente>
  - [ ] <prueba que el reviewer debería confirmar>
  ```

- Si el diff toca secretos, permisos, CI, tokens, o cualquier archivo bajo
  `.claude/**`, `CLAUDE.md`, `AGENTS.md`, `.github/**` → sección `## Notes`
  adicional explicitando. CODEOWNERS forzará review humano sobre esos paths.
- Link al ticket JIRA: `https://planasa.atlassian.net/browse/<JIRA>-<NNN>`.

# Branches

Modelo **git flow lite, master-based**. Playbook completo en
[`git-flow.md`](../runbooks/git-flow.md); doctrina enforced por la skill
`commit-flow` (de `claude-sanbox`).

Shapes válidas:

```
feature/<JIRA>-<NNN>-<kebab-slug>
hotfix/<JIRA>-<NNN>-<kebab-slug>
release/<MAJOR>.<MINOR>.<PATCH>
develop
master
```

Prefijos JIRA permitidos (hardcoded, roadmap a Atlassian MCP):

```
BCR | BTS | ID | MAM | GIT
```

Reglas:

- Toda short-lived branch nace de `master`.
- `feature/*` → PR a `develop` para integración, o a `release/*` para
  inclusión selectiva.
- `release/*` y `hotfix/*` → PR a `master`, luego forward-merge a `develop`.
- Nunca commitear ni pushear directamente a `master`, `develop` o
  `release/*`.
- Nunca force-push a `master` ni `develop`.
- `--force-with-lease` ok en feature branches con autorización explícita.
