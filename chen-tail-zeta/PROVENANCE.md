# Provenance, rules, licenses, and attribution / 来源、规则、许可证与归属

## Official rules checked / 已核对官方规则

The latest local official guidance (`AGENTS.md`, `CONTRIBUTING.md`) specifies:

- authoritative verification uses Lean 4.36.0 and Mathlib commit
  `fc4f59e577feb1a4956671bc04ac18aaaf8cd842`;
- no `lake update`;
- one assigned Lean file per task, maximum 2 MiB, under the frozen statement;
- verified community imports are allowed; unverified external source cannot
  be silently imported;
- no `sorry`, `admit`, illegal axioms, `native_decide`, `bv_decide`, or
  static-guard bypass;
- unverified proofs must not be pushed to a public fork or opened as a PR;
- the authoritative verdict, not local compilation, decides points.

This directory contains no official submission and does not claim any
platform verdict.

## License / 许可证

The official `goldbach-proofs` repository is Apache License 2.0. The two
official modules used as mathematical dependencies are also under Apache 2.0
and contain their own attribution headers:

- `lean/Conjectures/Goldbach/RhSchoenfeldPsi.lean` — adapted from Andrew V.
  Sutherland's Schoenfeld bound work, the Prime Number Theorem And project,
  and RHPrimeError; copyright notices retained in the source.
- `lean/Conjectures/Goldbach/GmUnsmoothPsiAp.lean` — Grenié–Molteni explicit
  GRH bound formalization, with its own notices.

No third-party source code is copied into this personal repository. Only
statements, theorem names, hashes, and summaries are published here.

## Contribution attribution / 贡献归属

This is a joint human–model workflow. The following is the most accurate
attribution available for this directory:

- **GPT**: independent mathematical review; proposed the fixed-constant
  integer route and supplied the finite-certificate candidate/generator
  package used as the starting point.
- **DeepSeek**: independent analysis of the ζ/trivial-zero route and
  verification suggestions; the session's configured model identifier was
  `deepseek-flash`.
- **Claude Code**: Lean integration and debugging in the official workspace,
  repair of the non-prime-power certificate proofs, independent compilation,
  axiom checks, and repository documentation.
- **User**: supplied the GPT package, set the research direction and
  publication constraints, and authorized the workflow.

The finite certificate is not claimed as independent work of Claude Code
alone. The Lean repair and compile verification are recorded as Claude Code
work; the mathematical design and draft package are recorded as GPT-assisted.

No model output is treated as authoritative; the compiled Lean artifacts and
the official environment are the only formal evidence reported here.

## Withheld material / 暂不公开材料

Pending maintainer advice on scoring eligibility, this repository does not
publish:

- the full candidate Lean source;
- the certificate generator;
- the certificate CSV files;
- the complete research ZIP;
- raw terminal logs that may contain unreviewed context.

The SHA-256 hashes in `CERTIFICATE_SUMMARY.md` identify the withheld files for
later verification.

## Contact / 维护者审阅入口

The direct review entry is this directory's `README.md`, especially
`STATEMENT.md`, `CERTIFICATE_SUMMARY.md`, and `VERIFICATION.md`. The separate
maintainer-suitability draft is not a platform submission and does not
authorize publication of the withheld source.
