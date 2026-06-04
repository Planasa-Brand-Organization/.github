# Planasa Brand — Organization defaults

> 📘 **¿Vas a contribuir a algún repo del org?**
> Empieza por [**CONTRIBUTING.md**](CONTRIBUTING.md) — branching, commits, PRs y reviews en una página.
> Si es tu primer PR, salta directo a la [**guía paso a paso**](docs/contributing/getting-started.md) con comandos copy-paste, screenshots y troubleshooting.

Repositorio especial `.github` para
[Planasa-Brand-Organization](https://github.com/Planasa-Brand-Organization).
Centraliza los _defaults_ que toda la organización hereda: community files,
plantillas de issues/PRs y la documentación de doctrina (branching, commits).

Mantenedor: **Planasa Brand**. Las decisiones arquitectónicas que respaldan
este repo viven como ADRs en [`docs/adr/`](docs/adr/).

## Contenido

| Categoría | Path | Función |
| --- | --- | --- |
| **Landing pública** | `profile/README.md` | Página del org (`github.com/<org>`). Tarjeta de visita. |
| **Doctrina** | `docs/runbooks/`, `docs/adr/`, `docs/contributing/` | Runbook git-flow, ADRs y guías de contribución. |
| **Community defaults** | `.github/SECURITY.md`, `.github/GOVERNANCE.md`, `.github/SUPPORT.md`, `.github/CODE_OF_CONDUCT.md`, `.github/pull_request_template.md` | Heredados automáticamente por todos los repos del org que no tengan los suyos propios. |

## Setup de un proyecto nuevo basado en `claude-sanbox`

`claude-sanbox` es el template canónico (ADR
[0002](docs/adr/0002-reusable-template-baseline.md)).
Para bootstrappear un repo nuevo:

### 1. Crear el repo

```bash
gh repo create Planasa-Brand-Organization/<nombre-proyecto> \
  --internal \
  --description "<descripción>"
```

> Visibility `internal` es el default para producto. Public solo cuando
> hay justificación documentada.

### 2. Copiar el baseline desde `claude-sanbox`

Clona ambos repos y copia los directorios/archivos canónicos:

```bash
# Desde la raíz del repo nuevo, clonado vacío:
git clone https://github.com/Planasa-Brand-Organization/claude-sanbox.git /tmp/claude-sanbox

cp -r /tmp/claude-sanbox/.claude .
cp /tmp/claude-sanbox/AGENTS.md .
cp /tmp/claude-sanbox/CLAUDE.md .
cp -r /tmp/claude-sanbox/.github .
cp -r /tmp/claude-sanbox/docs .
cp /tmp/claude-sanbox/.gitignore .

rm -rf /tmp/claude-sanbox
```

### 3. Ajustes específicos del proyecto

- **`.github/CODEOWNERS`** — sustituir `@mescartin` por el team responsable
  del proyecto (e.g. `@Planasa-Brand-Organization/<team-slug>`).
- **`.claude/settings.json`** — añadir entradas al allowlist específicas
  del proyecto. Ejemplos:
  - `Bash(gh api repos/Planasa-Brand-Organization/<nombre-proyecto>:*)`
  - Comandos de build/test propios del stack (ej. `Bash(flutter test:*)`).
- **`CLAUDE.md`** — sección _Purpose_ específica del proyecto al inicio;
  el resto de la doctrina (ramas, commits, skills) se mantiene.

### 4. Branch protection y rulesets

- Confirmar que los enterprise rulesets aplican al repo (heredados
  automáticamente).
- Configurar branch protection adicional si el proyecto lo requiere
  (e.g. status checks específicos del CI del proyecto).
- `master` y `develop` deben requerir _Code Owners review_.

### 5. Primer commit y push

Convención de bootstrap (ver
[`docs/runbooks/git-flow.md`](docs/runbooks/git-flow.md)):

```bash
git checkout -b feature/<JIRA>-<NNN>-bootstrap-template
git add .
git commit -m "chore(template): bootstrap from claude-sanbox [<JIRA>-<NNN>]"
git push -u origin feature/<JIRA>-<NNN>-bootstrap-template
gh pr create --base develop --title "..." --body "..."
```

## Visibility

Este repo es **public**: con `internal`, la herencia de issue templates no
propaga a los repos hijos (limitación de GitHub no documentada oficialmente),
así que se mantiene público para que los community files se hereden.

Contenido visible públicamente:

- Community files (templates de issues/PR, SECURITY.md, etc.)
- Esta documentación

**No** se expone:

- Secretos (siguen en el org secret store).
- Código de producto (vive en repos privados/internal del org).

## Contribuir cambios a este repo

Todo cambio sigue el flujo estándar Planasa Brand:

1. Branch `feature/<JIRA>-<NNN>-<slug>` o `hotfix/<JIRA>-<NNN>-<slug>`
   desde `master`.
2. PR a `develop` (cambios no urgentes) o `release/*` (cherry-pick para
   release en curso).
3. Review humano obligatorio (CODEOWNERS).
4. Squash merge.
