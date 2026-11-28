# A247471: Mathar's recurrence, corrected to n ≥ 8

- **Source:** https://oeis.org/A247471
- **Left to Solve PR:** https://github.com/lefttosolve2/open-math-agents/pull/26299 (`OPEN`, CI: `RUNNING`)
- **Lean 4 Verification:** Kernel-checked with zero `sorry` and standard axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Files

- [`Statement.lean`](Statement.lean) — formal problem statement.
- [`Proof.lean`](Proof.lean) — kernel-verified Lean 4 proof.
