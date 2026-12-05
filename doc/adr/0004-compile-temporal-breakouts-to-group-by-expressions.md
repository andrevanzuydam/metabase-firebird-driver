# ADR-0004 — Compile temporal breakouts to GROUP BY expressions

- **Status:** Accepted
- **Date:** 2026-12-05
- **Supersedes:** —
- **Superseded by:** —

## Context

Date/time breakouts (group by day, month, quarter, …) used to be compiled with
a `:date_group` common-table-expression rewrite. On the 0.64+ pipeline that
rewrite broke: 0.64+ emits `[expr alias]` SELECT items and drops columns the
aggregation still needs, and the CTE builder emitted invalid HoneySQL
("illegal syntax in select expression"). Firebird, meanwhile, accepts a complex
expression directly in `GROUP BY` — the CTE was never necessary.

Two further Firebird-specific traps surfaced once the CTE was gone:

- A truncation expression repeated in both SELECT and GROUP BY must be
  **identical**. If it carries a positional `?` parameter, Firebird can't match
  the two occurrences.
- The obvious quarter-truncation formula, add `((month-1)/3)*3` months, produces
  wrong buckets under integer rounding (e.g. 2024-11-30 landed in a 2025-08-01
  bucket).

## Decision

- Drop the `:date_group` CTE rewrite. Emit the truncation expression **directly**
  in the SELECT and `GROUP BY` clauses.
- **Inline** the literal `0` in the `dateadd` date methods (`[:inline 0]`), so
  the repeated GROUP BY expression carries no `?` parameters.
- Compute quarter truncation as
  `DATEADD(month, -MOD(month - 1, 3), first-of-month)`, which lands every date on
  the correct quarter start.

Mirrored into the legacy driver per
[ADR-0001](0001-two-drivers-split-by-jaybird-version.md), with the caveat there
that Firebird 1.5 lacks `DATEADD`.

## Consequences

- All ten temporal units are verified correct end-to-end against native
  cross-checks (each totals the expected row count; year and quarter match the
  native result exactly).
- GROUP BY expressions are parameter-free, which is a hard requirement, not a
  style choice — reintroducing a `?` into a truncation expression will break the
  query on Firebird.
- The quarter formula is deliberately `MOD`-based. It looks more complicated than
  integer division and is not; removing the `MOD` reintroduces the off-by-a-
  quarter bug. (This is exactly the kind of "looks unnecessary" code the ADR
  exists to protect.)
