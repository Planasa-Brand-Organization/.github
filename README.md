# Planasa Brand — Organization defaults

> 📘 **¿Vas a contribuir a algún repo del org?**
> Empieza por [**CONTRIBUTING.md**](CONTRIBUTING.md) — branching, commits, PRs y reviews en una página.
> Si es tu primer PR, salta directo a la [**guía paso a paso**](docs/contributing/getting-started.md) con comandos copy-paste, screenshots y troubleshooting.

Repositorio especial `.github` para
[Planasa-Brand-Organization](https://github.com/Planasa-Brand-Organization).
Centraliza los _defaults_ que toda la organización hereda: community files,
plantillas de issues/PRs y la documentación de doctrina (branching, commits).

Mantenedor: **Planasa Brand**.

## Contenido

| Categoría | Path | Función |
| --- | --- | --- |
| **Landing pública** | `profile/README.md` | Página del org (`github.com/<org>`). Tarjeta de visita. |
| **Doctrina** | `docs/runbooks/`, `docs/contributing/` | Runbook git-flow y guías de contribución. |
| **Community defaults** | `.github/SECURITY.md`, `.github/GOVERNANCE.md`, `.github/SUPPORT.md`, `.github/CODE_OF_CONDUCT.md`, `.github/pull_request_template.md` | Heredados automáticamente por todos los repos del org que no tengan los suyos propios. |

## Crear un repo nuevo en el org

1. **Crear el repo:**

   ```bash
   gh repo create Planasa-Brand-Organization/<nombre-proyecto> \
     --internal \
     --description "<descripción>"
   ```

   > Visibility `internal` es el default para producto. Public solo cuando
   > hay justificación documentada.

2. **Community files:** se heredan automáticamente de este `.github` si el
   repo no define los suyos. Define un `.github/CODEOWNERS` propio (no se
   hereda).

3. **Branch protection:** `master` y `develop` deberían requerir review antes
   de mergear. Configura los rulesets que el proyecto necesite.

4. **Convención de ramas y commits:** ver el
   [git-flow runbook](docs/runbooks/git-flow.md) y la
   [commit-style rule](docs/contributing/commit-style.md). Son buenas
   prácticas recomendadas (detalle en [`CONTRIBUTING.md`](CONTRIBUTING.md)).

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

Sigue las buenas prácticas de [`CONTRIBUTING.md`](CONTRIBUTING.md):

1. Branch desde `master` (`feature/<slug>`, con sufijo JIRA si tu proyecto lo
   usa).
2. PR a `develop`.
3. Review antes de mergear.
4. `master` = código en producción; etiqueta (`vX.Y.Z`) cada versión que se
   despliegue.
