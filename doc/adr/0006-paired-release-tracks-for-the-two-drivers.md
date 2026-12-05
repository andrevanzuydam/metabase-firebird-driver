# ADR-0006 — Paired release tracks for the two drivers

- **Status:** Accepted
- **Date:** 2026-12-05
- **Supersedes:** —
- **Superseded by:** —

## Context

The repository ships two drivers from one codebase
([ADR-0001](0001-two-drivers-split-by-jaybird-version.md)). They share fixes but
version independently, and GitHub releases need a scheme that keeps the two
distinguishable without a user guessing which JAR is which.

## Decision

Two parallel release tracks, each a GitHub tag with its JAR attached as an asset:

- **Standard** — `v1.6.x` (e.g. `v1.6.9`).
- **Legacy** — `v1.7.x-legacy` (e.g. `v1.7.5-legacy`).

Each release:

- bumps the patch number on its track and the matching plugin-manifest version;
- when both drivers are released together, shares one set of release notes;
- marks the **standard** release as GitHub "Latest" explicitly (GitHub otherwise
  flags whichever tag was created last, which is usually the legacy one).

## Consequences

- Two tags per combined release cycle; the manifest versions are tracked per
  driver (currently standard `1.6.9`, legacy `1.7.5`).
- The `-legacy` suffix keeps the two tracks sorting and reading distinctly on the
  releases page.
- Forgetting the explicit "Latest" mark leaves the legacy JAR advertised as the
  current download — a step that has to be done by hand each time, worth a glance
  after every paired release.
