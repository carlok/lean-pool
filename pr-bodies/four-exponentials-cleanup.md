Follow-up to #1074. It handles the maintenance items from the code-quality review of `LeanPool/FourExponentials`. Statements of the three main results are unchanged.

Ported from [carlok/four-exponentials-palomar@54998b2](https://github.com/carlok/four-exponentials-palomar/commit/54998b27ea7a0a385e7e2ba1ee647dde429aacc2), whose CI (build, axiom audit, `lake comparator`) passes at that commit. The card's `source.commit` and the entry module now name that commit.

**Changes**

- **Unused hypotheses removed** from `AuxLinearSystem`, `NormToPolynomialAlg`, `AuxiliaryFunctionAlg`, `SmallIrreducibleFactor`, `ZeroCountArith`, `RankOneParametrization`, `AuxiliaryConstruction`, `SmallPolynomialsOfCounterexample` and the counting lemmas (`count_core`, `T_bound`), with their call sites updated.
- **One copy of the presentation helpers.** The size bookkeeping repeated in the three `ExistsIteratedDerivPresentation*` modules (`len`, `Sz` and its lemmas, the Leibniz presentation of the derivatives of `zⁱ e^(βz)`) is now in the new module `PresentationSize`. `exists_iteratedDeriv_presentation` is proved through `exists_iteratedDeriv_presentation_of_exp_factor`.
- **Main branch derived from the column branch.**
  - `ReducedPresentations` states the reduced presentations once, with the degree bound as a parameter, and `reduce_presentation` proves both reductions modulo `Q`.
  - `ReducedPresentations.mono` turns the main-branch presentation into the column-branch hypothesis. `aux_linear_system`, `norm_to_polynomial_alg` and `auxiliary_function_alg` are now short term proofs from their `_column` versions instead of copies of them.
- **Existing lemmas reused** in place of local copies: `exists_int_scaled`, `isAlgebraic_of_trdeg_le_one`, the length lemmas of `LengthMulLe`, the growth constants of `ConstructionGrowth`, and `Transcendence.Trdeg.trdegAdjoinLeOneOfIsAlgebraicAdjoinE` in place of a second definition of the same algebraic closure in `ExpEOrExpESqTranscendental`.
- **18 broken blueprint references** (rendered as "Lemma .") are replaced with the Lean names.

Net change: 827 insertions and 1,753 deletions across 35 files.

**Checks run on a fork**

- `lake build LeanPool.FourExponentials.Imports` builds with no warnings. The slowest file takes 19 s.
- `scripts/ci/lint-project.lean` passes for 61 modules (523 declarations).
- `lint-style` reports nothing, `mk_all --check` passes, and `lean_pool.quality --static-only` reports nothing for this project.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01WtWPYu3oZU7RJEMLVKo1hy
