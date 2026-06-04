# 0002. Treat claude-sandbox as the canonical .claude/ template for Planasa

Date: 2026-05-16
Status: Accepted

> **Nota editorial:** este ADR es específico del template `claude-sanbox`. La doctrina de ramas org-wide vive en el [runbook git-flow](../runbooks/git-flow.md) de este repo. La decisión de 0002 no cambia; esta nota es solo un puntero de navegación.

## Context

Planasa-Brand-Organization tiene varios repos que adoptan Claude Code de forma ad hoc: cada uno bootstrapea su `.claude/` desde cero, con duplicación de doctrina (anti-litter, commit style, branch model) y divergencias silenciosas. El sibling repo `test-marcos` ya había evolucionado un `.claude/` rico (settings.json con denylist, path-scoped rules, ADRs, runbooks) pero acoplado a su dominio (audit / sandbox tokens).

Cuando llegue el primer proyecto Flutter real de Planasa adoptando Claude Code, se necesita un punto de partida coherente que no obligue a reinventar.

Alternativas consideradas:

- **Cada repo bootstrapea su propio `.claude/`**: rechazado — ya se vio la divergencia y duplicación.
- **Repo `test-marcos` como template**: rechazado — su contenido está acoplado al dominio audit/sandbox tokens; un proyecto nuevo heredaría reglas irrelevantes.
- **Repo dedicado (`claude-sandbox`) como template**: aceptado — separa la doctrina genérica del dominio específico.

## Decision

`claude-sandbox` (este repo) es el template canónico de `.claude/` + AGENTS + safeguards para los proyectos Planasa. Cualquier evolución de la doctrina (nuevos rules, nuevas skills genéricas, nuevos safeguards de PR) se materializa primero aquí y luego se propaga a los proyectos derivados.

Componentes que el template entrega:

- `.claude/settings.json` con allow/deny baseline (incluyendo denylist anti-foot-gun) y `PostToolUse` hook.
- `.claude/rules/` con globales (`anti-litter`, `commit-style`) y path-scoped Flutter (`flutter-style`, `flutter-testing`) usando frontmatter `paths:` (sintaxis oficial documentada en [Claude Code memory docs](https://code.claude.com/docs/en/memory)).
- `.claude/skills/` con `commit-flow`, `commit-flow-flutter`, `adr-writer`, `pr-body`.
- `.claude/agents/` con `code-reviewer` y `flutter-expert`.
- `.claude/hooks/post-dart-edit.ps1` (no-op fuera de Flutter).
- `AGENTS.md` como entry point cross-tool.
- `docs/adr/`, `docs/runbooks/`.
- `.github/CODEOWNERS`, `pull_request_template.md`.

Bootstrap a proyecto nuevo: copiar `.claude/`, `AGENTS.md`, `.github/` y `docs/{adr,runbooks}/`, ajustar `CODEOWNERS` con el team del proyecto, añadir entradas project-specific al allowlist (e.g. `Bash(gh api repos/<org>/<repo>:*)`) en `.claude/settings.json`.

## Consequences

- **Positivo**:
  - Doctrina única y versionada; cada repo derivado parte del mismo baseline.
  - Diferencias entre repos son explícitas (diff contra el template) en vez de drift silencioso.
  - El template puede evolucionar sin romper repos derivados — la adopción es un copy + merge manual.
  - Anti-litter + CODEOWNERS protege la coherencia: cualquier `.md` salvaje o cambio en `.claude/**` requiere review humano antes de merge.

- **Negativo**:
  - Mantenimiento centralizado: hay que actualizar varios repos cuando el template cambia algo crítico (asumimos baja frecuencia).
  - Riesgo de divergencia si los repos derivados modifican localmente y no propagan back — mitigado con CODEOWNERS y revisión PR-side.

- **Abierto**:
  - Mecanismo de propagación: ¿script de sync? ¿GitHub Action que abre PR de update cuando este repo cambia? Pendiente.
  - Si los proyectos derivan en stacks no-Flutter (Node, Python), separar las rules path-scoped Flutter en un `commit-flow-<otro-stack>` análogo.
