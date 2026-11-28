# A087214: Expansion of e.g.f.: exp(x)/(1-x^2/2)

- **Source:** https://oeis.org/A087214
- **Left to Solve PR:** https://github.com/lefttosolve2/open-math-agents/pull/25593 (`OPEN`, CI: `PASS`)
- **Lean 4 Verification:** Kernel-checked with zero `sorry` and standard axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Files

- [`Statement.lean`](Statement.lean) — formal problem statement.
- [`Proof.lean`](Proof.lean) — kernel-verified Lean 4 proof.
