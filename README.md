# Anchored Development — Example Repository

This repository demonstrates adopting
[Anchored Development](docs/specs/SPEC-000-anchored-development.md) in a
new project. It contains the minimum required setup: the framework spec, the
spec and ADR skills enabled from anchor-watch's Claude Code plugin, and CI that
checks the indexes and detects drift.

## Documentation — Anchored Development

This project follows [Anchored Development](docs/specs/SPEC-000-anchored-development.md).

- **Specs**: `docs/specs/` — behavioral expectations by domain
- **ADRs**: `docs/decisions/` — architectural reasoning and rejected alternatives
- **Skills**: spec and adr, from anchor-watch's Claude Code plugin (see [Spec and ADR skills](#spec-and-adr-skills))
- **Drift detection and index checks**: anchor-watch's CI/CD components. The index check runs on every branch, and the drift check on every branch other than `main`, which every pull request has (see [Drift detection in CI](#drift-detection-in-ci))

## Spec and ADR skills

The `spec` and `adr` skills come from
[anchor-watch](https://github.com/boomshadow/anchor-watch)'s Claude Code plugin,
`anchored-development`, rather than from copies in this repository. The
committed [`.claude/settings.json`](.claude/settings.json) adds anchor-watch's
plugin marketplace at a pinned release and enables the plugin, which also
brings a `drift-check` skill. Claude Code applies these settings once you trust
the folder; then install the plugin once:

```sh
claude plugin install anchored-development@anchor-watch --scope project
```

The skills regenerate the indexes with the anchor-watch image, so they need
Docker. They carry the framework's writing conventions and read
[`AGENTS.md`](AGENTS.md) for this project's own. The marketplace is pinned to
the same anchor-watch release as the components, and anchor-watch's Renovate
preset moves both together.

## Drift detection in CI

The framework requires that drift detection run on every change — it does not
prescribe *how*. This repo showcases one way to satisfy that:
[anchor-watch](https://github.com/boomshadow/anchor-watch), whose GitLab CI/CD
components [`.gitlab-ci.yml`](.gitlab-ci.yml) includes at one released version:

- **`index-check`** fails when `docs/specs/INDEX.md` or `docs/decisions/INDEX.md`
  is stale. It needs no credential.
- **`drift-check`** adds the `anchor-watch` job, which checks each change for
  drift between the code and its specs, ADRs, tests and navigation aids.

Both run the anchor-watch image at the components' version, so the project
carries a version number rather than copies of the tooling. `renovate.json`
extends anchor-watch's Renovate preset, so Renovate proposes each released
version of the components. Use it as-is, or adapt the approach to your own tooling —
Codex, a script, whatever satisfies the spec.

`drift-check` is Claude-based, so the only setup is one CI/CD variable,
`CLAUDE_CODE_OAUTH_TOKEN`, which reuses your existing Anthropic subscription.
Generate the token with `claude setup-token`
([docs](https://code.claude.com/docs/en/authentication#generate-a-long-lived-token))
and store it **masked** and **not protected**: merge request and branch
pipelines need it.

This repository is a pull mirror of a GitHub repository, so it has no merge
requests and sets `branch_pipelines: true`. A project with merge requests
removes that line, and the drift check runs in its merge request pipelines.

A project can add rules of its own to the detector's instructions in
`.anchor-watch/instructions.md`, read as it is on the base commit of each
change. This repository needs none.

To run the same drift check before pushing, use anchor-watch's local plug
(`bin/anchor-watch-local` in the anchor-watch repository) with your own
Claude Code login:

```sh
anchor-watch-local drift
```

## License

[MPL 2.0](LICENSE)
