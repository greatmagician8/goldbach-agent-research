# Exact statement / 精确命题

## Lean definitions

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

## Natural language / 自然语言

Under the Riemann hypothesis, there exists a real constant `c`, independent
of `x`, such that for every real `x ≥ 18`,

```text
|Σ_{n < ceil(x)} (x−n)Λ(n)
  − (x²/2 − x log(2π) + c)|
≤ 0.047 · x^(3/2).
```

在 RH 下，存在与 `x` 无关的实常数 `c`，使所有实数 `x ≥ 18` 满足上式。

## Role in Chen-tail / 在 Chen-tail 中的作用

The upstream tail proof consumes this as
`ChenSections.UpperSupportProof.IntegratedPsiBound`; it is the integrated ζ
input for the ordinary and switched branches. The finite Chen sieve and the
primitive-character Mangoldt bound are separate inputs.

上游 tail 证明以 `ChenSections.UpperSupportProof.IntegratedPsiBound` 的
形式消费该命题；它是 ordinary 与 switched 分支的积分 ζ 输入。有限 Chen
筛和原特征 Mangoldt 界是另外两个独立输入。

## Fixed constant used in the finite certificate / 有限证书使用的常数

```lean
def fixedConstant : ℝ := Real.log (2 * Real.pi) + 1 / 8
```

The original target only asks for existence of `c`, so this choice is
legitimate for a future proof; it is not yet a proof of the analytic bound.

原目标只要求存在常数 `c`，因此该选择在数学上合法；但它本身不是解析界的
证明。

## Status / 状态

- Exact-rational certificate for `18 ≤ n ≤ 81`: completed locally.
- Full `IntegratedPsiBound`: **not proved**.
- Official platform status: **no ACCEPTED, no points, no `published_sha`**.

- `18 ≤ n ≤ 81` 的精确有理数证书：本地完成。
- 完整 `IntegratedPsiBound`：**未证明**。
- 官方平台状态：**无 ACCEPTED、无积分、无 `published_sha`**。
