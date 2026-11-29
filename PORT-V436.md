# PORT-V436: BoundedGaps to Lean v4.36.0 / mathlib v4.36.0 (`fc4f59e5`)

Branch `nn-v4.36` of `gotrevor/FormalPantheon`.  The lake root is **`BoundedGaps/`**: run every `lake`
command from there.  This port feeds normal-numbers' 4.33.1 → 4.36.0 bump (foreman: nn-bump), which
`require`s this fork at a SHA.

## State at lap 1

`lean-bump` has already retargeted `lean-toolchain`, `lakefile.toml` and `lake-manifest.json` to
v4.36.0 and CoW-linked the prebuilt mathlib from the `~/.lake-base/4.36.0` store.  **Do not touch
those three files, and never run `lake update` or `lake exe cache get`.**  `.lake/.bump-inflight.json`
is lean-bump's marker: leave it in place.

The first build had ~34 errors.  Representative ones:
- `SquarefreeReciprocalCoefficient.lean:75`: `Finset.prod_le_prod` changed shape (its nonnegativity
  argument is no longer a function to apply).
- `whnf` heartbeat timeouts in `BombieriVinogradov/Analytic/CosecantHilbert/TrigonometricIdentity.lean:42`
  and `TwoFrequencyPerronKernel.lean:76`.

List them all with `lake build 2>&1 | grep -A15 '^error'`.

## Objective

Make `cd BoundedGaps && lake build` exit 0.  That builds the default target `BoundedGaps`.  Check
lake's **own exit status** (`lake build > log 2>&1; echo $?`), never a piped `tail`.

When it is green, create `PORT-V436-GREEN.md` at the repo root containing:
- the build's last 5 lines and the exit code;
- the sorry count from `grep -rn --include=*.lean -w sorry BoundedGaps/BoundedGaps | wc -l`.  The
  baseline is **3**, all in `BombieriVinogradov/Challenge.lean`, and they are intended.

Commit it together with the version files and your fixes.  That file is the run's done marker.

## Rules (faithfulness)

- **Proof bodies only.**  Never change a `theorem`/`lemma`/`def` statement, a `structure` field, or a
  definition's body.  If a statement genuinely cannot survive, stop and write the case into this file
  under "Blocked" instead of changing it.
- No new `sorry`, `admit`, `axiom`, or `native_decide`.  The sorry count stays at 3.
- Heartbeat timeouts: first look for the 4.36 cause (a defeq or `simp` change) and fix the proof.  A
  local `set_option maxHeartbeats N in` (N ≤ 800000) is acceptable only when the proof text is
  otherwise unchanged, with a `-- v4.36 port:` comment saying why.
- Deprecation warnings are fine; leave them alone.
- Commit after each coherent batch of fixes (`git-safe commit`), message prefix `BoundedGaps v4.36:`.

## Where the churn comes from (read before fixing)

- Cookbook from the previous bump: `~/src/lean-universe/MIGRATE-v4.31.0-to-v4.34.0.md` §3.
- Lean release notes (lean-lang.org/doc/reference/latest/releases/v4.3{4,5,6}.0/), the breaking parts:
  - **4.35** #14624: instance search assigns instance-implicit mvars only at instance transparency.
    The escape hatch is `set_option backward.isDefEq.respectTransparency.instanceSearchTypes false in`,
    and mathlib uses it itself.  Prefer a real fix (an explicit instance or type ascription) when one
    is cheap.
  - **4.35** #14583: unification retries before throwing stuck; the old behavior is
    `set_option backward.isDefEq.throwOnStuckAfterApp true in`.
  - **4.35** #14937: `rwa [..] at h` now fails unless the rewritten `h` closes the goal; use
    `rw [..] at h; assumption`.
  - **4.35** #14854: `constructor` warns on ambiguity; use `constructor!`, `left`, or `right`.
  - **4.35** #8309: `Decidable` was redefined (`isTrue`/`isFalse` still work as patterns).
  - **4.35** #15054: range-notation precedence; #14350: a `{f x}` continuation must be indented.
  - **4.36** #15581: `<` on `String` changed; #15204: `simp [← simproc]` is now an error.
  - **4.34** `if_pos`/`if_neg`/`dif_pos` → `ite_eq_left`/... (deprecated aliases, so warnings only).
  - From 4.31, still relevant: when a `simpa`/`convert`/`exact` final check fails on defeq, lead with
    the `!` forms (`simpa using! h`, `convert! h using N`).
- mathlib's own renames show up as deprecation messages at build time.  For a lemma that vanished,
  `grep -rn` it in `.lake/packages/mathlib/Mathlib/` (and `Mathlib/Deprecated/`) to find its new name.

## Blocked

(none yet)
