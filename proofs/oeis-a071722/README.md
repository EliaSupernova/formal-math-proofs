# A071722: Expansion of (1+x^2*C^2)*C^3, where C is the g.f. for Catalan numbers

- **Source:** https://oeis.org/A071722
- **Left to Solve PR:** https://github.com/lefttosolve2/open-math-agents/pull/25096 (`OPEN`, CI: `PASS`)
- **Lean 4 Verification:** Kernel-checked with zero `sorry` and standard axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Files

- [`Statement.lean`](Statement.lean) — formal problem statement.
- [`Proof.lean`](Proof.lean) — kernel-verified Lean 4 proof.
