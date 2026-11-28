# A105695: Mathar's recurrence, corrected to n ≥ 4

- **Source:** https://oeis.org/A105695
- **Left to Solve PR:** https://github.com/lefttosolve2/open-math-agents/pull/25702 (`OPEN`, CI: `PASS`)
- **Lean 4 Verification:** Kernel-checked with zero `sorry` and standard axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Files

- [`Statement.lean`](Statement.lean) — formal problem statement.
- [`Proof.lean`](Proof.lean) — kernel-verified Lean 4 proof.
