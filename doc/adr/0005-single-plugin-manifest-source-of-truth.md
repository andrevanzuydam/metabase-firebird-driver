# ADR-0005 — Single plugin-manifest source of truth

- **Status:** Accepted
- **Date:** 2026-12-05
- **Supersedes:** —
- **Superseded by:** —

## Context

The standard driver's plugin manifest (`metabase-plugin.yaml`, which carries the
version string) existed as **two copies**: one at the repo root and one in
`resources/`. The build reads the `resources/` copy; the root copy is for
visibility. Keeping two files in sync by hand drifts, and it did: the `1.6.9`
release shipped with `1.6.8` still baked into the standard JAR, because the root
copy was bumped and the `resources/` copy — the one the build actually reads —
was not. It was caught and amended, but the trap would spring again on the next
release.

## Decision

Make the repo-root `metabase-plugin.yaml` a **symlink** to
`resources/metabase-plugin.yaml`. The `resources/` file holds the real content;
the root path is a convenience pointer to it. There is now one version string.

The direction matters: the file the build depends on (`resources/`) stays real
content, and the symlink is the non-critical copy. A checkout on a filesystem
without symlink support (Windows) degrades only the root convenience copy, never
the build input.

The legacy driver already has a single manifest
(`legacy/resources/metabase-plugin.yaml`), so this applies to the standard
driver only.

## Consequences

- One version string to bump per release; the two copies can no longer drift.
- Git stores the root path as a symlink (mode `120000`). Editing
  `metabase-plugin.yaml` writes through to the `resources/` file, as intended.
- On a symlink-blind checkout the root file reads as the literal link text, but
  the build is unaffected because it reads `resources/` directly.
