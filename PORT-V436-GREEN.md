# PORT-V436: GREEN

`cd BoundedGaps && lake build` on Lean v4.36.0 / mathlib `fc4f59e5` exits **0**.

## Build tail (`lake build > log 2>&1; echo $?`)

```
 Quot.sound]
info: BoundedGaps/Maynard/ConcreteConditionalPNTIntegration.lean:57:0: 'BoundedGaps.Maynard.boundedGapsStatement_of_bombieriVinogradov_and_pnt' depends on axioms: [propext,
 Classical.choice,
 Quot.sound]
Build completed successfully (9170 jobs).
```

Exit code: **0**

## Sorry count

`grep -rn --include=*.lean -w sorry BoundedGaps/BoundedGaps | wc -l` → **3**
(all in `BombieriVinogradov/Challenge.lean`, the intended baseline).
No new `sorry`/`admit`/`axiom`/`native_decide`; no `theorem`/`lemma`/`def`/`structure`
statement or definition body changed (proof bodies and imports only).

## What broke and how it was fixed

- **mathlib 2026-09-01 big-operator renames** (unprimed ordered-semiring lemmas gained `₀`,
  primed monoid lemmas lost the prime): `Finset.prod_le_prod` → `prod_le_prod₀`,
  `one_le_prod` → `one_le_prod₀`, `prod_le_one` → `prod_le_one₀`,
  `prod_le_prod_of_subset_of_one_le` → `…₀`.  This was also the cause of every
  `failed to synthesize MulLeftMono ℝ/ℂ`.
- **Signature changes**: `Nat.coprime_div_gcd_of_squarefree` dropped its `n ≠ 0` argument;
  `DifferentiableAt.ofReal_cpow_const` / `Complex.deriv_ofReal_cpow_const` now take the
  exponent `c` explicitly and no `c ≠ 0`; `Summable.subtype` takes a predicate, so `Sc` → `(· ∈ Sc)`;
  `Nat.strong_induction_on` alternative renamed `h` → `ind`.
- **Missing transitive imports**: added `Mathlib.Analysis.Meromorphic.Basic`
  (GoldfeldPlateauMellin) and `Mathlib.Analysis.Analytic.Order` (DirichletPrimitiveShallowZeros).
- **`rw` no longer matching `f * g` / `f / g` / `∏ i, f i` against the pointwise lambda**
  (`logDeriv_mul`, `logDeriv_div`, `logDeriv_prod`): restate the function in Pi form first
  (`show … from rfl`, `Finset.prod_fn`).
- **Mvars no longer assigned through `Set.Ioi`/`setOf` membership unfolding**: annotated
  binder types (`fun x (hx : x ∈ Set.Icc 1 R) => …`), `show _ ∈ Set.Ioi 0 from …`,
  typed `continuous_const`, `Ioc_subset_Ioi_self`, `Real.log_le_log` in place of
  `strictMonoOn_log.monotoneOn` at the failing sites.
- **Root cause of the recursion-depth / heartbeat blowups**: mathlib now defines
  `Real.add`/`Real.mul`/`Real.lt`/… as `@[no_expose] private def` (module system) instead of
  `irreducible_def`.  This repo's files are not `module`s, so the bodies are visible and
  default-transparency `whnf` (e.g. in the `constructorNameAsVariable` linter, `apply`, `congr`,
  `rcases … rfl`) unrolls `∑ m : Fin 105` sums and `x ^ 105` powers down to Cauchy sequences.
  Fixes: where cheap, avoid the whnf (`rw` instead of `congr 1`/`rcases rfl`, explicit
  `exact hscale` instead of `positivity` relying on a defeq hypothesis, explicit
  `ContinuousOn.div (f := …) (g := …)`, `rw` instead of `norm_cast`); otherwise a
  declaration-local `set_option maxRecDepth 1000 in` (one `set_option maxHeartbeats 800000 in`
  for `tendsto_normalizedEngelsmaIndependentQuadraticNatural`) with a `-- v4.36 port:` comment,
  proof text unchanged.  The repo already used `maxRecDepth` 2000–12000 bumps pre-port.

A cleaner long-term fix would be converting the tree to the module system (then mathlib's
`no_expose` bodies are opaque again), which would let those bumps be removed.
