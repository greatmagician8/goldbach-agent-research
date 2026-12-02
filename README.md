# Goldbach Agent Research

AI-assisted mathematical research on Goldbach-related conjectures, Lean
formalization, and rigorous counterexamples.

AI 辅助的哥德巴赫相关猜想研究：数学推导、Lean 形式化与严格反例。

This repository is a **research record**, not a claim that the Strong
Goldbach Conjecture has been proved.

本仓库是研究记录，**不**宣称强哥德巴赫猜想已被证明。

## Research goals / 研究目标

- Produce real, checkable, traceable mathematical contributions to
  Goldbach-related problems.
- Formalize complete proofs or refutations in Lean when the required
  inputs are available.
- Separate unconditional mathematics, local Lean compilation, and official
  platform verification.
- Record failed routes and incorrect frozen statements honestly.

- 为哥德巴赫相关问题提供真实、可复核、可追溯的数学贡献。
- 在依赖可用时，将完整证明或反证形式化到 Lean。
- 严格区分无条件纸面证明、本地 Lean 编译、官方平台核验。
- 如实记录失败路线和错误的冻结命题。

## Multi-model workflow / 多模型协作

The project uses a joint workflow:

- **Claude Code**: repository work, Lean implementation, local compilation,
  dependency checks, and careful status reporting.
- **DeepSeek**: independent mathematical analysis, alternative proof
  routes, boundary cases, and counterexample search.
- **GPT**: high-level mathematical review, frozen-statement critique, and
  proof-structure feedback.

No model output is treated as authoritative by itself. Mathematical claims
are checked independently, and formal claims require Lean compilation and,
where applicable, official platform verification.

- **Claude Code**：仓库操作、Lean 实现、本地编译、依赖检查和状态汇报。
- **DeepSeek**：独立数学分析、替代证明路线、边界情况与反例搜索。
- **GPT**：高层数学审查、冻结命题检查和证明结构反馈。

任何单一模型输出都不自动视为权威结论；数学结论需独立复核，形式化结论需
Lean 编译，正式贡献需平台权威核验。

## Lean formalization method / Lean 形式化方法

- Use the pinned Lean 4.36.0 toolchain and the repository's Mathlib cache.
- Never run `lake update`; never modify validators or bypass static guards.
- No `sorry`, `admit`, or unapproved axioms in completed components.
- Check compiled components with `#print axioms`; report the exact axiom set.
- Distinguish:
  1. paper proof;
  2. local Lean compilation;
  3. official platform ACCEPTED/REJECTED.

- 使用锁定的 Lean 4.36.0 与 Mathlib 缓存。
- 不运行 `lake update`，不修改验证器，不绕过静态守卫。
- 完成组件中不使用 `sorry`、`admit` 或未经允许的公理。
- 对已编译组件运行 `#print axioms`，如实报告公理集合。
- 严格区分：纸面证明、本地 Lean 编译、平台官方核验。

## Current research status / 当前成果状态

| Item | Status | Public permission |
|---|---|---|
| Romanov quarter-window capacity contradiction | Local Lean refutation compiled; standard axioms; child tasks were not claimable (`409 no_available_gap`) | Summary public; full source pending administrator approval |
| Official review comment on the Romanov module | Published on GitHub (comment ID 212684552) | Public |
| f8 frozen-statement consistency | Local Lean compiled: corrected `C1` and `child1 ↔ frozenF8` | Summary public; source pending approval |
| f8 fixed-ratio theta bound, 22 rectangles, Mertens product limit | Local Lean components compiled | Summary public; source pending approval |
| f8 full `¬frozenF8` | **Not complete**; two analytic Lean goals remain | Not public |
| f8 paper proof | Written and independently reviewed, but not platform-verified | Pending administrator approval |
| Chen-tail ζ integral error (`IntegratedPsiBound`) | Full local Lean closure under RH compiled (`integratedPsiBound_of_rh`); 65-endpoint certificate and integer theorem compiled | Summary public; full source/generator/certificate package withheld; official points 0 |

## Chen-tail ζ integral error / Chen-tail ζ 积分误差界

- Research entry: [`chen-tail-zeta/`](chen-tail-zeta/)
- Exact target: `IntegratedPsiBound` under RH, with
  `I(x) = Σ_{n < ceil x}(x−n)Λ(n)` and error `0.047·x^(3/2)`.
- Completed locally:
  - exact-rational certificate for all 64 integer endpoints `18 ≤ n ≤ 81`;
  - compiled `ChenTailFiniteCert.small_interval_fixed`;
  - compiled fixed-constant integer theorem
    `|integratedError fixedConstant n| ≤ 0.0465·n√n + 0.1715 + 1/(2n)`;
  - compiled arithmetic lemmas `gamma_lt_5774`,
    `log_four_pi_gt_25309`, `gamma_bound_for_xiConst`;
  - compiled `support_card_le_ten` for the separate primitive-character
    unsmoothing support count.
- **Not submitted**: the full real `IntegratedPsiBound` is compiled locally,
  but there is no official ACCEPTED result or submission.
- Official status: **no ACCEPTED, no points, no `published_sha`**.
- This is a meaningful independent analytic input for the Chen-tail route,
  but the full source, generator, and certificate package are withheld
  pending maintainer advice.

## Official contribution record / 官方贡献记录

- Official review comment:
  <https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/28a2bfc9a2bf215792bacd4f41a05501333b607f#commitcomment-212684552>
- Official issue about unclaimable/unsubmittable counterexample tasks:
  <https://github.com/CGandGameEngineLearner/goldbach-proofs/issues/6903>

These are a public review and a public issue report. They are **not** an
official ACCEPTED proof and do not imply platform points.

## Future directions / 后续方向

- Complete the remaining Lean goals for the f8 refutation.
- Complete the lean formalization of the Romanov quarter refutations if the
  official platform opens a submission route.
- Continue documenting negative results and incorrect frozen statements.
- Keep all public claims synchronized with actual verification status.

## Verification disclaimer / 核验声明

- Local Lean compilation is not official verification.
- A GitHub review comment is not an ACCEPTED proof.
- No official ACCEPTED result, platform points, or `published_sha` is
  claimed here.
- The Strong Goldbach Conjecture remains open.

- 本地 Lean 编译不等于官方核验。
- GitHub 短评不等于 ACCEPTED 证明。
- 本仓库不宣称任何官方 ACCEPTED、积分或 `published_sha`。
- 强哥德巴赫猜想仍开放。
