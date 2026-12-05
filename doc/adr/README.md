# Architecture Decision Records

This directory is the memory of *why* the driver is built the way it is.

A driver like this one accretes decisions that aren't obvious from the code: why
there are two drivers instead of one, why the build needs a Metabase checkout
sitting next to it, why a quarter breakout is computed with `MOD` instead of
integer division. Those reasons live in people's heads until the person leaves
or forgets. Then someone "simplifies" the thing that was load-bearing and the
bug comes back.

An ADR writes the reason down once, next to the code, and freezes it. The rule
is simple: **a decision that would surprise the next person gets a record before
it drifts.**

## When to write one

Write an ADR when a change:

- adds, drops, or pins a dependency (Jaybird, a Metabase version, a build tool);
- changes how the driver is **built**, **packaged**, or **released**;
- changes how a query **compiles** to Firebird SQL in a way that isn't a plain
  bug fix (a new strategy, a workaround for a Firebird quirk, a Metabase API
  shift);
- splits, merges, or reshapes the driver (the standard/legacy split is an ADR);
- is a workaround you'd be tempted to delete later because it "looks
  unnecessary".

A one-line bug fix with an obvious cause does **not** need an ADR — the commit
message is enough. The test is: *would removing this, six months from now, look
safe and be wrong?* If yes, record it.

## How it works

1. Copy [`0000-template.md`](0000-template.md) to
   `NNNN-short-slug.md`, taking the next free number (zero-padded, sequential,
   never reused).
2. Fill in **Context → Decision → Consequences**. Keep it short. One screen is
   plenty.
3. Set the status. New records start **Proposed**; flip to **Accepted** once the
   change lands.
4. Add a row to the index below.
5. Records are **immutable once Accepted**. You don't edit a decision to change
   it — you write a new ADR that *supersedes* it, and mark the old one
   **Superseded by ADR-NNNN**. The trail stays readable.

### Status lifecycle

```
Proposed ──► Accepted ──► Superseded by ADR-NNNN
                     └──► Deprecated   (no longer applies, nothing replaces it)
```

## Index

| ADR | Title | Status |
|-----|-------|--------|
| [0001](0001-two-drivers-split-by-jaybird-version.md) | Ship two drivers, split by Jaybird version | Accepted |
| [0002](0002-build-against-a-metabase-source-checkout.md) | Build against a Metabase source checkout | Accepted |
| [0003](0003-support-the-metabase-0-64-query-pipeline.md) | Support the Metabase 0.64+ query pipeline | Accepted |
| [0004](0004-compile-temporal-breakouts-to-group-by-expressions.md) | Compile temporal breakouts to GROUP BY expressions | Accepted |
| [0005](0005-single-plugin-manifest-source-of-truth.md) | Single plugin-manifest source of truth | Accepted |
| [0006](0006-paired-release-tracks-for-the-two-drivers.md) | Paired release tracks for the two drivers | Accepted |
