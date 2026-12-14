# AI instructions

This repository is an example of adopting the
[Anchored Development](docs/specs/SPEC-000-anchored-development.md)
framework. It demonstrates the minimal setup for a new project.

## Documentation — Anchored Development

This project follows [Anchored Development](docs/specs/SPEC-000-anchored-development.md).

- **Specs**: `docs/specs/` — behavioral expectations by domain
- **ADRs**: `docs/decisions/` — architectural reasoning and rejected alternatives
- **Skills**: `.claude/skills/` — spec and adr
- **Agents**: `.claude/agents/` — drift-detector
- **Drift detection**: `.claude/agents/drift-detector.md` — runs in CI on every branch other than `main`, which every pull request has; invoke locally to verify artifact consistency before pushing
- **CI**: GitHub is the source of truth. `.github/workflows/gitlab-mirror.yml` triggers the GitLab pull mirror (gitlab.com/boomshadow-dev/anchored-development-example), which runs `.gitlab-ci.yml` on every branch and reports the result back to GitHub as the `ci/gitlab/gitlab.com` check that `main` requires
