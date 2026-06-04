# Git flow lite — runbook

Procedimiento operativo **recomendado** para el modelo de ramas de los
proyectos Planasa Brand. Es una buena práctica, no una obligación: si tu
proyecto no trabaja con tickets de JIRA, puedes organizar las ramas como
prefieras siempre que respetes las reglas mínimas (ver
[`CONTRIBUTING.md`](../../CONTRIBUTING.md)).

## Reglas mínimas (siempre)

- **`master`** = código desplegado en **producción**. Sólo recibe merges
  revisados; nunca se commitea directamente.
- **`develop`** = rama de **desarrollo / integración**.
- **Cada versión desplegada a producción se etiqueta** con `vMAJOR.MINOR.PATCH`
  sobre el commit de `master` que se despliega.

## TL;DR (modelo recomendado)

- **Modelo:** git flow lite, **master-based**.
- **Long-lived branches:** `master` (producción) + `develop` (vehículo de release).
- **Short-lived branches** (`feature/*`, `hotfix/*`, `release/*`): **siempre
  nacen de `master`**, nunca de `develop`.
- **Default release:** PR `develop → master`. Tag `vX.Y.Z`.
- **Plan B (release parcial):** construye `release/x.y.z` desde `master`,
  mergea sólo las `feature/*` confirmadas, PR `release/x.y.z → master`.
  Resetea `develop` a `master` después.
- **Herramientas:** sólo `git merge --no-ff` y `git pull`. No rebase,
  no cherry-pick, no squash por defecto.

## Nomenclatura de ramas

Con JIRA (recomendado si el proyecto usa tickets):

```
feature/<JIRA>-<NNN>-<kebab-slug>
hotfix/<JIRA>-<NNN>-<kebab-slug>
release/<MAJOR>.<MINOR>.<PATCH>
```

Prefijos JIRA habituales: `BCR | BTS | ID | MAM | GIT`.

Sin JIRA: usa un nombre descriptivo (`feature/add-customer-export`). Evita
nombres opacos (`test`, `tmp`, `wip`).

## Día a día

### 1. Empezar una feature nueva

```bash
git checkout master
git pull
git checkout -b feature/BCR-1234-cart-empty-state   # o nombre descriptivo sin JIRA
```

Toda rama corta nace de `master` actualizado.

### 2. Commit de trabajo

1. `git status` y `git diff --staged` para revisar qué entra.
2. Stagea paths explícitos (evita `git add -A` para no commitear secretos).
3. Mensaje Conventional: `<type>(<scope>): <description> [<JIRA>-<NNN>]`
   (el sufijo `[JIRA-NNN]` sólo si trabajas con JIRA).

Detalle del formato en [`commit-style.md`](../contributing/commit-style.md).

### 3. Abrir el PR de integración a `develop`

```bash
git push -u origin feature/BCR-1234-cart-empty-state
gh pr create --base develop
```

Este es el momento de **integración**. CI/QA valida tu feature junto a sus
pares. **No es la release.**

### 4. Preparar una release

- **Default — todo lo que hay en `develop` va a prod:**
  PR `develop → master`. Tras el merge, etiqueta `v1.5.0` en `master`.

- **Plan B — `develop` contiene features que NO van a este deploy:**
  1. Crear `release/1.5.0` desde el `master` actual.
  2. Mergear sólo las `feature/*` confirmadas para este release (merges
     limpios porque `release/1.5.0` y cada `feature/*` comparten `master`
     como ancestro).
  3. PR `release/1.5.0 → master`. Tag `v1.5.0`.
  4. Resetear `develop` a `master` y re-mergear las features aún en vuelo.

Regla de decisión: *"si `develop` == lo que va a prod → Default; si no →
Plan B"*.

Recuerda: **toda versión desplegada a producción se etiqueta**.

### 5. Hotfix urgente

1. Crear `hotfix/MAM-9-totp-clock-skew` desde el `master` actual.
2. Tras el fix y commit, abrir PR `hotfix/MAM-9-… → master`. Etiqueta el
   nuevo deploy.
3. Forward-merge `master → develop` para que QA en `develop` refleje
   producción.

## Buenas prácticas

- No branchear desde `develop` ni desde otra `feature/*` (salvo stacked
  declarado explícitamente).
- No commitear ni pushear directamente a `master`, `develop` o `release/*`:
  todo vía PR.
- No usar `git add -A` por defecto; stagea explícito.
- No force-push a `master` ni `develop`. `--force-with-lease` es aceptable en
  tus propias feature branches, con cuidado.
- `feature/*` con más de ~14 días desde su base en `master`: conviene
  rebasear sobre el `master` actual antes de integrar.

## Cuando hay que salirse del modelo

Es un modelo recomendado, no una cárcel. Cuando necesites un override
(force-push, cherry-pick puntual), hazlo de forma explícita y deja constancia
en el mensaje del commit o del PR. El default es siempre el camino seguro y
los overrides son visibles en la historia de git.

## Referencias externas que inspiraron este modelo

- [netresearch/git-workflow-skill](https://github.com/netresearch/git-workflow-skill)
- [conventional-jira-commits](https://mcpmarket.com/es/tools/skills/conventional-jira-commits)
- [KINTO Tech: Claude Code Jira Automation](https://blog.kinto-technologies.com/posts/2025-12-05-claude-code-jira-automation-en/)
