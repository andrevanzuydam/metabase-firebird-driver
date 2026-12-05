# ADR-0003 — Support the Metabase 0.64+ query pipeline

- **Status:** Accepted
- **Date:** 2026-12-05
- **Supersedes:** —
- **Superseded by:** —

## Context

Metabase 0.64 changed the query pipeline in ways that broke every structured
query and all fingerprinting on the driver (reported as issues #13, #14, #15):

- `sql.qp/honey-sql-version` was removed; our `defmethod` on it failed to load.
- `database-supports? [:sql :database-routing]` now defaults **true**, routing
  queries away from the driver.
- Queries reach the driver as **pMBQL** (the Lib representation): stage vectors
  instead of the old nested maps, and `[:field opts id]` clause order instead of
  `[:field id opts]`.
- Temporal values arrive wrapped as
  `[:metabase.util.honey-sql-2/typed expr {:database-type "..."}]`, which plain
  `honey.sql/format` cannot render.

The sharpest failure was a `ClassCastException` surfacing as the opaque
"Error compiling query: null" — `process-mbql-query` called `keys`/`:query` on
what was now a vector.

## Decision

Adapt the driver to the 0.64+ shapes:

- Remove the `sql.qp/honey-sql-version` method (HoneySQL 2 is now the only
  version).
- Opt out of `:database-routing` so queries come back to the driver.
- Make the `:field` handler accept **both** arg orders
  (`[:field id opts]` and `[:field opts id]`), and read `:temporal-unit` from
  either position.
- Guard `process-mbql-query` with a `map?` check so pMBQL stage vectors pass
  through untouched instead of being treated as legacy maps.
- Add `strip-typed-forms`, which walks the HoneySQL form and unwraps every
  `::honey-sql-2/typed` node before formatting.

All of the above is mirrored into the legacy driver per
[ADR-0001](0001-two-drivers-split-by-jaybird-version.md).

## Consequences

- The driver works on Metabase 0.64 and 0.65 (verified end-to-end on 0.65.3.6
  against Firebird 5: load, sync, fingerprint, native, Field Filters, and
  structured queries).
- Support for pre-0.64 Metabase is dropped — the old `honey-sql-version` API no
  longer exists to target.
- The driver now depends on the internal shape of pMBQL and the `::typed`
  wrapper. A future Metabase pipeline change can move these again; the guard and
  the strip step are the two places to check first when a new version breaks
  structured queries.
