---
title: "The Example Is a Separate Template Repository That Consumes anchor-watch"
description: "This repository is its own repository so that GitHub's \"Use this template\" gives a new project only what it needs: SPEC-000, anchor-watch's Claude Code plugin enabled for the spec and ADR skills, and the index and drift checks wired into CI, plus this repository's own hosting wiring, which a project made from it drops. It consumes the drift and index tooling and the skills from anchor-watch at pinned versions, through its GitLab CI/CD components and its Claude Code plugin, and holds no tooling of its own; decisions about that tooling, such as the drift detector's read-only tool set, live in anchor-watch. The framework repository, anchored-development, holds the standard. Rejected: folding the example into the framework repository, and keeping the tooling in the example."
status: accepted
tags: [repository-structure, template, adoption, anchor-watch, ci, drift-detection, components, claude-code-plugin, skills]
---

# ADR-002: The Example Is a Separate Template Repository That Consumes anchor-watch

## Context

Anchored Development spans three repositories:

- **anchored-development** holds SPEC-000, the framework standard, and the website that publishes it.
- **anchor-watch** holds the tooling: the drift check, the index generator, the GitLab CI/CD components that run them, and the Claude Code plugin that carries the spec and ADR skills, released under one version.
- **This repository** is the minimal adoption that a new project starts from, through GitHub's "Use this template".

A template is copied whole. Whatever it contains, every project made from it starts with. Tooling that a project copies is tooling it then maintains: each copy diverges, and each fix has to be carried into every copy by hand. That is the problem anchor-watch exists to end (anchor-watch ADR-001).

## Decision

This repository stays separate, and it is a consumer of anchor-watch, not an authority over it.

- **It contains what a new project needs:** SPEC-000, the two indexes, an entry file, a committed `.claude/settings.json` that enables anchor-watch's Claude Code plugin (the spec and ADR skills) at a pinned release, and a CI configuration that includes anchor-watch's `index-check` and `drift-check` components at one released version. The rest is this repository's own hosting wiring: the workflow that triggers its GitLab pull mirror, which runs only in this repository, and the `branch_pipelines` setting that a mirror needs. A project made from the template drops both.
- **It holds no tooling.** The drift detector's instructions, its runner and the index generator ship in the anchor-watch image, and the spec and ADR skills ship in anchor-watch's plugin. Decisions about them, such as the detector's read-only tool set and where its instructions come from, are anchor-watch's ADRs, not this repository's.
- **It adopts the framework exactly as any project would**, so the example stays a faithful picture of adoption. A project made from it pins the same components at a version, and its Renovate configuration extends anchor-watch's preset, which proposes each released version.

### Rejected: folding the example into the framework repository

The framework repository carries the website, its build and its deployment. A template made from it would hand every new project that website, or leave each project to strip it out. It would also tie the standard's releases to changes in a sample project.

### Rejected: keeping the tooling in the example

Tooling kept here is copied into every project made from the template. Each copy then needs every later fix carried in by hand, and the copies drift apart: the cost anchor-watch ADR-001 records for copied runners and instructions.

## Consequences

- A project made from this template has a working drift check and index check once it sets a Claude credential, with no tooling to maintain.
- Improvements to the tooling and the skills reach this repository, and every project made from it, as version bumps of the components and of the plugin's pinned release.
- This repository's CI configuration notes the one setting a typical project changes: it is itself a pull mirror of a GitHub repository, so it enables the drift check's branch pipelines, which a project with merge requests leaves off. Its mirror-trigger workflow does nothing outside this repository, and a project made from the template deletes it.

## Related Artifacts

- [SPEC-000](../specs/SPEC-000-anchored-development.md) — the framework this repository adopts
- [anchor-watch](https://github.com/boomshadow/anchor-watch) — the tooling, its ADRs (one versioned product, the read-only tool set, the instructions split) and its adopter docs
- `.gitlab-ci.yml` — the components this repository includes
