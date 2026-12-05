# ADR-0001 — Ship two drivers, split by Jaybird version

- **Status:** Accepted
- **Date:** 2026-12-05
- **Supersedes:** —
- **Superseded by:** —

## Context

The driver talks to Firebird through Jaybird, the Firebird JDBC driver. Modern
Jaybird (6.x) dropped support for Firebird wire protocol 10, which is the only
protocol Firebird 1.5 and 2.0 speak. A single JAR bundling one Jaybird version
therefore cannot serve both a current Firebird 5 estate and a legacy 1.5/2.0 one
— whichever Jaybird we pick abandons the other end of the range.

Bundling two Jaybird versions in one driver is not viable either: both register
the same JDBC class (`org.firebirdsql.jdbc.FBDriver`) and collide on the
classpath.

## Decision

Ship **two drivers** from this one repository:

- **Standard** — driver name `:firebird`, namespace
  `metabase.driver.firebird`, Jaybird 6.x, for Firebird 2.5 – 5.0.
- **Legacy** — driver name `:firebird-legacy`, namespace
  `metabase.driver.firebird-legacy`, Jaybird 2.2.15, for Firebird 1.5 – 2.5. It
  lives under `legacy/` with its own `build.sh` and plugin manifest, registers
  in Metabase as "FirebirdSQL (Legacy 1.5+)", and coexists with the standard
  driver in the same `plugins/` directory.

The legacy driver is a parallel copy of the standard one, not a shared library —
Metabase loads each driver from a self-contained JAR, so the query-compilation
logic is duplicated rather than factored out.

## Consequences

- Two JARs, two plugin manifests, two release tags (see
  [ADR-0006](0006-paired-release-tracks-for-the-two-drivers.md)).
- Fixes to query compilation must be **mirrored** into both
  `src/metabase/driver/firebird.clj` and
  `legacy/src/metabase/driver/firebird_legacy.clj`. This is the standing cost of
  the split; a fix that lands in only one driver is a bug.
- Users on Firebird 1.5/2.0 must use a connection string (protocol negotiation
  differs on the old wire protocol), documented in the README.
- Legacy date-breakout behaviour is unverified end-to-end: Firebird 1.5 lacks
  `DATEADD`, so the compilation fixes mirrored from the standard driver
  (see [ADR-0004](0004-compile-temporal-breakouts-to-group-by-expressions.md))
  may not apply cleanly there.
