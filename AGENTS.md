# AI instructions

This repository is an example of adopting the
[Anchored Development](docs/specs/SPEC-000-anchored-development.md)
framework. It demonstrates the minimal setup for a new project.

## Documentation — Anchored Development

This project follows [Anchored Development](docs/specs/SPEC-000-anchored-development.md).

- **Specs**: `docs/specs/` — behavioral expectations by domain
- **ADRs**: `docs/decisions/` — architectural reasoning and rejected alternatives
- **Skills**: spec and adr, from anchor-watch's Claude Code plugin `anchored-development`, enabled at a pinned release in `.claude/settings.json`; they regenerate the indexes with the anchor-watch image
- **Drift detection**: anchor-watch's `drift-check` component, in CI on every branch other than `main`, which every pull request has. Run the same check locally before pushing with `anchor-watch-local drift` (commit first)
- **Branching**: GitHub Flow. `main` is the only long-lived branch, and feature branches merge back through pull requests
- **CI**: GitHub is the source of truth. `.github/workflows/gitlab-mirror.yml` triggers the GitLab pull mirror (gitlab.com/boomshadow-dev/anchored-development-example), which runs `.gitlab-ci.yml` (including anchor-watch's `index-check` and `drift-check` components) on every branch and reports the result back to GitHub as the `ci/gitlab/gitlab.com` check that `main` requires

## Writing specs and ADRs

The plugin's `spec` and `adr` skills carry the framework's writing conventions and read this file for the project's own. Add this project's conventions here as the team develops them; where they differ from the skills', this file wins.
