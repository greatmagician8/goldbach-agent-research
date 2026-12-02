# Finite certificate summary / 有限证书摘要

## Scope / 范围

- Constant: `fixedConstant = Real.log (2*Real.pi) + 1/8`.
- Integer endpoints: `n = 18, 19, ..., 81` (64 endpoints).
- Claimed certified inequality:

```lean
|integratedError fixedConstant (n : ℝ)| ≤ (n : ℝ) / 6
```

- This is a local finite certificate component, **not** an official task
  result and **not** a proof of the full `IntegratedPsiBound`.

## Exact-rational verification / 精确有理数验证

The certificate generator uses exact `Fraction` arithmetic. Logarithms are
bounded by an explicit rational atanh-series enclosure with a geometric tail,
and the finite Mangoldt sum is evaluated only at prime powers. The generated
Lean candidate was then compiled in the pinned official workspace.

The generator reported:

```text
Exact-rational checks passed: 64 endpoints.
Minimum certified margin: 32617/15000.
```

“Margin” means the distance from the certified upper absolute error to the
bound `n/6`; the minimum is positive.

## Per-range minimum margins / 分段最小余量

These are summaries, not the certificate table.

| n range | endpoints | minimum margin |
|---|---:|---:|
| 18–27 | 10 | 32617/15000 |
| 28–37 | 10 | 3409/1500 |
| 38–47 | 10 | 17677/6000 |
| 48–57 | 10 | 65593/15000 |
| 58–67 | 10 | 97963/15000 |
| 68–81 | 14 | 70619/15000 |

## Lean result / Lean 结果

Compiled theorem name:

```lean
ChenTailFiniteCert.small_interval_fixed
  (n : ℕ) (hn18 : 18 ≤ n) (hn81 : n ≤ 81) :
  |integratedError fixedConstant (n : ℝ)| ≤ (n : ℝ) / 6
```

Axioms: `propext, Classical.choice, Quot.sound`.

## Provenance hashes / 来源校验和

The following SHA-256 values identify the withheld artifacts. They are
published so a reviewer can verify that a future disclosed file is the same
artifact; the files themselves are not in this repository.

```text
ChenTailFiniteCertificate.lean
d639a0ec0f2cf1f55b3fdd90822a8e734b366c720f6aa4079bb124c139070a09

generate_certificate.py
b46389df1b3d4e9d9fbd1270be36b9a0557651b6cdcf591bd0fc70092444838c

endpoint_certificate.csv
5afce2dfb2791cbe3a79664df590a10ac46bba4b921a496ad7f2b8873d77baf6

log_witnesses.csv
a25d02c7f54e9887867ad545903629b94919a84acc2da94695647fa9718847bc
```

## Withheld material / 暂不公开

- Full `ChenTailFiniteCertificate.lean` candidate source.
- `generate_certificate.py` and the CSV certificate tables.
- Full research ZIP and raw terminal logs.
- Any material that may later be part of a scored submission.

These are withheld until the maintainers confirm that publication does not
affect future scoring or submission eligibility.
