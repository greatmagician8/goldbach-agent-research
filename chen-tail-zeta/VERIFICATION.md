# Verification record / 核验记录

## Environment / 环境

- Official repository: `CGandGameEngineLearner/goldbach-proofs`
- Official commit inspected for this record:
  `e55f64b25c0c67ffaa128397db985d1e37bb21a8`
  (2026-12-02, `Verify L-goldbach-li-liu-hypothesis-s-refutation ...`)
- Lean: `leanprover/lean4:v4.36.0`
- Mathlib: `fc4f59e577feb1a4956671bc04ac18aaaf8cd842`
- Command form:

```text
cd E:\python_progrem\gongshi\goldbach-work\lean
ELAN_HOME=/e/elan PATH=/e/elan/bin:$PATH lake env lean <file>
```

No `lake update` was run; no official file was modified; no validator was
changed; no task was claimed or submitted.

## 1. Finite interval certificate / 有限区间证书

Candidate source: withheld (`ChenTailFiniteCertificate.lean`).

Compiled theorem:

```lean
ChenTailFiniteCert.small_interval_fixed
  (n : ℕ) (hn18 : 18 ≤ n) (hn82 : n ≤ 82) :
  |integratedError fixedConstant (n : ℝ)| ≤ (n : ℝ) / 6
```

- Compile result: `EXIT=0`
- `#print axioms`:
  `[propext, Classical.choice, Quot.sound]`
- Exact-rational endpoint checks: 65 (n=18,...,82), minimum margin
  `32617/15000`.

## 2. Fixed-constant integer bound / 固定常数整数界

Candidate source: withheld (`chen_tail_fixed_integer.lean`).

Compiled theorem:

```lean
integer_fixed_constant_bound
  (hRH : RiemannHypothesis) (n : ℕ) (hn : 2 ≤ n) :
  |integratedError fixedConstant (n : ℝ)| ≤
    (0.0465 : ℝ) * (n : ℝ) * Real.sqrt (n : ℝ) +
      0.1715 + 1 / (2 * (n : ℝ))
```

- Compile result: exit code `0`
- `#print axioms`:
  `[propext, Classical.choice, Quot.sound]`
- No `sorry`, `admit`, new axioms, `native_decide`, or `bv_decide`.

This is the integer-endpoint component. The real affine interpolation and
final assembly are completed in the full local closure described below.

## 3. Arithmetic lemmas / 算术引理

Compiled components:

```lean
gamma_lt_5774 :
  Real.eulerMascheroniConstant < 0.5774

log_four_pi_gt_25309 :
  2.5309 < Real.log (4 * Real.pi)

gamma_bound_for_xiConst :
  2 + Real.eulerMascheroniConstant - Real.log (4 * Real.pi) < 0.0465
```

All report only `[propext, Classical.choice, Quot.sound]`.

## 4. Target status / 目标状态

The full target was subsequently compiled locally as
`integratedPsiBound_of_rh`; it is not an official submission. Target:

```lean
def IntegratedPsiBound : Prop :=
  ∃ c : ℝ, ∀ x : ℝ, 18 ≤ x →
    |integratedError c x| ≤ 0.047 * x^(3/2 : ℝ)
```

is compiled locally under `RiemannHypothesis`. The finite certificate and the
integer bound are verified local components; this is not an official ACCEPTED
submission.

## 5. Full local closure / 完整本地闭环

Compiled theorem:

```lean
theorem integratedPsiBound_of_rh (hRH : RiemannHypothesis) :
    IntegratedPsiBound
```

- Command: `lake env lean chen_tail_integrated_psi_closed.lean`
- Result: `EXIT=0`
- Axioms: `[propext, Classical.choice, Quot.sound]`
- No `sorry`, `admit`, new axioms, `native_decide`, or `bv_decide` in the
  formal proof source.
- The original source is 227,680 bytes; the static-guard-clean candidate is
  225,614 bytes, below the official 2 MiB single-file limit.
- Local compile of the guard-clean candidate: 80.366 s, peak RSS 4,824.2 MiB.
- Official static guard: `GUARD PASS`, with community-module closure 9/16.
- It is **not** an official ACCEPTED result and was not submitted.

## 6. Official status / 官方状态

No official task was claimed for these components. No official
ACCEPTED/REJECTED verdict, platform point, or `published_sha` exists. Local
Lean compilation and `#print axioms` are not official platform verification.
