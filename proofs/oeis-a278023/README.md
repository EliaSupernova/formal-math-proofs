# A278023: Mathar's recurrence, corrected to n ≥ 5

- **Source:** https://oeis.org/A278023
- **Left to Solve PR:** https://github.com/lefttosolve2/open-math-agents/pull/26307 (`OPEN`, CI: `RUNNING`)
- **Lean 4 Verification:** Kernel-checked with zero `sorry` and standard axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Files

- [`Statement.lean`](Statement.lean) — formal problem statement.
- [`Proof.lean`](Proof.lean) — kernel-verified Lean 4 proof.
