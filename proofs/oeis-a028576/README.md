# OEIS A028576: divisibility of (1/(4n)) Sum_{d|n} mu(n/d) binomial(2d,d)^2

- **Source:** https://oeis.org/A028576
- **Left to Solve PR:** https://github.com/lefttosolve2/open-math-agents/pull/26264 (`OPEN`, CI: `RUNNING`)
- **Lean 4 Verification:** Kernel-checked with zero `sorry` and standard axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Files

- [`Statement.lean`](Statement.lean) — formal problem statement.
- [`Proof.lean`](Proof.lean) — kernel-verified Lean 4 proof.
