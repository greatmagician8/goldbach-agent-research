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

The official upstream module uses the name
`ChenSections.UpperSupportProof.IntegratedPsiBound` for the GRH nonvanishing
statement, not for this integrated error bound. It consumes that hypothesis as
RH and applies `Conjectures.Goldbach.RhSchoenfeldPsi`. The proposition here is
an independent derived corollary of RH; it is not a missing input of the
current upstream tail proof.

官方上游模块把 `ChenSections.UpperSupportProof.IntegratedPsiBound` 用作 GRH
非零假设，并非本积分误差界；上游把它直接当作 RH 并调用 Schoenfeld 的 ψ 界。
这里的命题是由 RH 导出的独立推论，不是当前上游 tail 证明所缺的输入。

## Fixed constant used in the finite certificate / 有限证书使用的常数

```lean
def fixedConstant : ℝ := Real.log (2 * Real.pi) + 1 / 8
```

The original target only asks for existence of `c`, so this choice is
legitimate. It is used in the compiled local proof.

原目标只要求存在常数 `c`，因此该选择合法；它已用于本地编译的证明。

## Status / 状态

- Exact-rational certificate for `18 ≤ n ≤ 82`: completed locally (65 endpoints).
- Full integrated-error proposition: **compiled locally under `RiemannHypothesis`**.
- Official platform status: **no ACCEPTED, no points, no `published_sha`**.

- `18 ≤ n ≤ 82` 的精确有理数证书：本地完成（65 个端点）。
- 完整积分误差命题：**在 `RiemannHypothesis` 下本地编译通过**。
- 官方平台状态：**无 ACCEPTED、无积分、无 `published_sha`**。
