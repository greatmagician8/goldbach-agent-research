# Chen-tail ζ integrated error / Chen-tail ζ 积分误差界

Status: **local Lean closure compiled under the Riemann hypothesis**.
The integrated-error proposition below is now a compiled local theorem. It is
an independent derived corollary of RH, not an official ACCEPTED result, and
no platform point or `published_sha` is claimed.

状态：**本地 Lean 闭环已编译**。下面的积分误差命题在 RH 下已在本地证明；它
是由 RH 导出的独立推论，不是官方 ACCEPTED 结果，本目录不宣称任何平台积分
或 `published_sha`。

**Provenance correction.** In the official upstream module
`Conjectures.TwinPrimes.ChenTailGrh`, the name
`ChenSections.UpperSupportProof.IntegratedPsiBound` denotes the GRH
nonvanishing statement, not this integrated error bound. Its consumer
`theta_from_integratedPsi` uses it as RH and then applies
`Conjectures.Goldbach.RhSchoenfeldPsi`. The proposition in this directory is
therefore a derived explicit-formula corollary, not a missing input consumed
by the upstream Chen-tail proof.

**来源更正。** 官方上游模块中的 `IntegratedPsiBound` 名称实际表示 GRH 非零
命题，并非本目录的积分误差界；上游消费该假设时直接把它当作 RH，再调用
Schoenfeld 的 ψ 界。因此本目录的命题是由 RH 导出的显式公式推论，不是上游
Chen-tail 证明所缺失的输入。

## Mathematical target / 数学目标

```lean
noncomputable def integratedPsi (x : ℝ) : ℝ :=
  ∑ n ∈ Finset.range ⌈x⌉₊,
    (x - (n : ℝ)) * ArithmeticFunction.vonMangoldt n

noncomputable def integratedError (c x : ℝ) : ℝ :=
  integratedPsi x - (x^2/2 - x * Real.log (2*Real.pi) + c)

def IntegratedPsiBound : Prop :=
  ∃ c : ℝ, ∀ x : ℝ, 18 ≤ x →
    |integratedError c x| ≤ 0.047 * x^(3/2 : ℝ)
```

Mathematically: under the Riemann hypothesis, the first-integrated Chebyshev
sum `I(x) = Σ_{n < ceil x} (x−n)Λ(n)` has a uniform explicit error
`O(x^{3/2})` with a constant `c` independent of `x`.

数学含义：在 RH 下，一阶积分 Chebyshev 和
`I(x) = Σ_{n < ceil x} (x−n)Λ(n)` 具有与 `x` 无关的常数 `c` 和统一的
`O(x^{3/2})` 显式误差。

## Why it matters / 数学意义

The bound is an independent integrated explicit-formula estimate for ζ. It is
not required by the current official `ChenTailGrh` proof, which takes GRH
directly and applies Schoenfeld's ψ bound. The classical integrated explicit
formula already gives an `O(x^(3/2))` error under RH, so this work should be
read as a formalized corollary, not as a new analytic mechanism.

该界是独立的 ζ 积分显式公式估计。当前官方 `ChenTailGrh` 证明并不需要它：
上游直接以 GRH 为前提并调用 Schoenfeld 的 ψ 界。经典的积分显式公式在 RH
下已经给出 `O(x^(3/2))` 误差，因此本工作应视为形式化推论，而不是新的解析
机制。

## Verified components / 已编译组件

- Exact-rational finite certificate for the fixed constant
  `c = log(2π) + 1/8` on all integer endpoints `18 ≤ n ≤ 82` (65 endpoints).
- `ChenTailFiniteCert.small_interval_fixed` compiled locally:
  `|integratedError fixedConstant n| ≤ n/6`.
- Fixed-constant integer-endpoint theorem compiled locally:
  `|integratedError fixedConstant n| ≤ 0.0465 n√n + 0.1715 + 1/(2n)` for
  every `2 ≤ n`.
- `integratedPsiBound_of_rh` compiled locally with only the standard axioms;
  its full source is withheld from this public summary.
- Arithmetic lemmas compiled locally:
  - `gamma_lt_5774`
  - `log_four_pi_gt_25309`
  - `gamma_bound_for_xiConst`
- `support_card_le_ten` compiled locally for the separate primitive-character
  unsmoothing support count.

All compiled components use only the standard axioms
`propext, Classical.choice, Quot.sound`.

## Completion status / 完成状态

The fixed-constant integer estimate, real affine interpolation, the finite
certificate, and the `x ≥ 81` square-root assembly are completed in the local
`.lean` proof. The theorem is not submitted to the official platform, and its
full source is not published here.

固定常数整数估计、实数仿射插值、有限证书和 `x ≥ 81` 的平方根组合均已在
本地 Lean 证明中完成。该定理未提交到官方平台，完整源码不在此公开。

## Files / 文件

- [STATEMENT.md](STATEMENT.md) — exact statement and role.
- [CERTIFICATE_SUMMARY.md](CERTIFICATE_SUMMARY.md) — 65-endpoint summary,
  checksums, and withheld-material boundary.
- [VERIFICATION.md](VERIFICATION.md) — official commit, toolchain, compile
  result, axioms.
- [PROVENANCE.md](PROVENANCE.md) — attribution, official rules, licenses,
  and disclosure boundary.

## Disclosure / 公开边界

This directory publishes summaries only. The full candidate Lean source,
the certificate generator, the CSV certificate package, the complete
research ZIP, and raw terminal logs are withheld pending maintainer advice
on whether publication could affect future scoring eligibility.

本目录只公开摘要。完整候选 Lean 源码、证书生成器、CSV 证书包、完整研究
ZIP 和原始终端日志暂不公开，等待维护者确认公开是否影响未来计分资格。
