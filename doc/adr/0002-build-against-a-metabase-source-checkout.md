# ADR-0002 — Build against a Metabase source checkout

- **Status:** Accepted
- **Date:** 2026-12-05
- **Supersedes:** —
- **Superseded by:** —

## Context

A Metabase driver is compiled and packaged by Metabase's own build tooling
(`build-drivers.build-driver/build-driver!`), and it inherits from the
`:sql-jdbc` parent driver that ships inside the Metabase codebase. That tooling
and parent are not published as standalone, versioned artifacts we can pull from
Maven — they're part of the Metabase source tree. So the build needs a Metabase
checkout to compile against.

Two sharp edges come with that checkout:

1. Metabase's `deps.edn` overrides some dependencies to git forks (currently
   `redux` and `metosin/malli`). If our `:test` alias doesn't restate those
   overrides, `tools.deps` fails with "Unable to compare versions".
2. `metabase.util.log` reads `.clj-kondo/config/modules/config.edn` **relative
   to the current working directory** at load time, so running from the driver
   dir throws `FileNotFoundException` unless that file is present.

## Decision

- Require a Metabase source checkout as a sibling directory `../metabase`,
  pinned to a release tag (verified against `v0.65.3.6`), overridable with
  `METABASE_PATH`.
- `build.sh` drives the Metabase build tooling with that checkout on the
  classpath; `legacy/build.sh` does the same for the legacy driver.
- `deps.edn`'s `:test` alias restates Metabase's git-fork overrides under
  `:override-deps` so the test classpath resolves.
- Symlink the Metabase checkout's `.clj-kondo/config/modules/config.edn` into
  the driver directory (gitignored under `/.clj-kondo`) so `metabase.util.log`
  loads.

## Consequences

- Building or testing requires a ~630 MB Metabase checkout; it is not a
  self-contained `clojure -M:test`.
- The driver is coupled to a Metabase version at build time. A new Metabase
  release can shift the query pipeline (that's what
  [ADR-0003](0003-support-the-metabase-0-64-query-pipeline.md) is about) or the
  set of git-fork overrides, and both have to be re-checked against the new tag.
- The `:override-deps` list must track Metabase's `deps.edn`; if Metabase
  changes which deps it forks, our `:test` alias drifts and the classpath breaks
  until it's updated.
