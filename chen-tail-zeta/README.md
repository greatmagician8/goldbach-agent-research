# Chen-tail ζ integrated error / Chen-tail ζ 积分误差界

Status: **local Lean closure compiled under the Riemann hypothesis**.
The full `IntegratedPsiBound` is now a compiled local theorem, but it is not an
official ACCEPTED result; no platform point or `published_sha` is claimed.

状态：**研究进行中**。完整 `IntegratedPsiBound` 尚未证明；本目录不宣称任何
官方 ACCEPTED、平台积分或 `published_sha`。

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

In the Chen-tail route for twin primes, this is the analytic input consumed
by `ChenSections.UpperSupportProof.IntegratedPsiBound` and used in the
ordinary and switched tail branches. It controls the integrated ζ error
separately from the finite Chen sieve and from the primitive-character
Mangoldt bound.

在孪生素数 Chen-tail 路线中，这是
`ChenSections.UpperSupportProof.IntegratedPsiBound` 所消费的解析输入，
用于 tail 的 ordinary 与 switched 两个分支。它把积分 ζ 误差与有限
Chen 筛、原特征 Mangoldt 界分开控制。

The statement is also mathematically meaningful independently of the
Chen-tail assembly: it is a clean integrated explicit-formula bound for ζ.
It is therefore a reasonable candidate for an independently registered
research task, subject to maintainer approval.

该命题也具有独立于 Chen-tail 装配的数学意义：它是一条约化良好的 ζ
积分显式公式界，适合作为独立研究任务登记，但须经维护者批准。

## Verified components / 已编译组件

- Exact-rational finite certificate for the fixed constant
  `c = log(2π) + 1/8` on all integer endpoints `18 ≤ n ≤ 81` (64 endpoints).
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

The fixed-constant integer estimate, real affine interpolation, and the
`x ≥ 81` square-root assembly are completed in the local `.lean` proof. The
theorem is not submitted to the official platform, and its full source is not
published here.

固定常数整数估计、实数仿射插值和 `x ≥ 81` 的平方根组合尚未完成；本仓库
没有 `IntegratedPsiBound` 的完整 Lean 证明。

## Files / 文件

- [STATEMENT.md](STATEMENT.md) — exact statement and role.
- [CERTIFICATE_SUMMARY.md](CERTIFICATE_SUMMARY.md) — 64-endpoint summary,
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
