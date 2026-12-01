# Research notes / 研究笔记

This directory contains public, high-level summaries only. Full proof
sources and terminal logs are withheld pending administrator approval.

本目录仅放公开的高层摘要；完整证明源码和终端日志在管理员批准前不公开。

## Romanov quarter-window contradiction

The verified cut `Conjectures.Cuts.Cutf9ad5aa98cea621a9564055c`
contains two premises, each requiring

```
13*H <= 100 * (number of represented odd integers)
```

on a quarter-window of length `H/4`. Any interval of length `H/4` contains
at most about `H/8` odd integers. Taking `H=8k` gives `104k <= 100k`, a
capacity contradiction.

A local Mathlib-only Lean proof of the negations of both premises was
compiled. The child tasks returned `409 no_available_gap` when claimed, so
there is no platform submission or ACCEPTED result.

## f8 frozen statement

The f8 child frozen statement was checked by normalizing its Lean text and
comparing the SHA-256 suffix; it matches
`f8b8650414da569c10d37a2b`. A corrected Lean scaffold defines `C1` with
`Nat.Prime (n-x)` and proves `child1 ↔ frozenF8` by `rfl`.

The full f8 refutation is not complete in Lean. The remaining goals are
finite-sum/injection formalization, not a new analytic theorem.
