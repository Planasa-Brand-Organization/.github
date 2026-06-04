## Summary

- `profile/README.md`: org landing page rendered at https://github.com/Planasa-Digital-Apps-Organization. Describes what lives in the org, the doctrine baseline, and how to bootstrap a new repo.
- `.github/SECURITY.md`: vulnerability disclosure policy with reporting channel and response SLA. Inherited by every Planasa repo that doesn't define its own.
- `.github/pull_request_template.md`: default PR template (`Summary / Why / Test plan` + Notes guidance), mirrors the canonical version in `claude-sanbox`.
- `.github/ISSUE_TEMPLATE/{bug_report,feature_request}.md` + `config.yml`: default issue templates with structured fields. `config.yml` disables blank issues and routes security reports to `SECURITY.md` instead of the public issue tracker.

## Why

ADR 0003 established `<org>/.github` as the org-wide source of truth for reusable workflows and label catalog. This extends the same pattern to community files (the other category GitHub auto-inherits): every repo that omits these gets the org default for free. Sube la calidad media de issues/PRs/security reporting sin trabajo per-repo.

## Test plan

Smoke tests will be defined in the parent conversation and executed after merge. Roughly:

- [ ] Org homepage shows `profile/README.md` content.
- [ ] A repo without its own `SECURITY.md` (e.g. `expediciones-app`) shows the inherited policy under the Security tab.
- [ ] Opening a new PR draft in a repo without its own PR template pre-populates the body with this template.
- [ ] "New issue" in a repo without its own templates shows the bug + feature options + the security contact link.

## Notes

- **Sensitive paths touched** (CODEOWNERS-gated once configured): `.github/**`.
- `SECURITY.md` has `<!-- TODO -->` markers for the security email (`security@planasa.com` placeholder) and SLA values. Replace before merge or accept the placeholders as starting commitments.
- `config.yml` references `SECURITY.md` at `master` branch — will resolve correctly once merged. Will 404 from PR preview links until then.
- Org-level ruleset on `master` is currently in `Evaluate` mode (per ADR 0003). Merge will succeed; once iteration on `.github` settles, restore to `Active`.
