# A002867: a(n) = binomial(n,floor(n/2))*(n+1)!.

- **Source:** https://oeis.org/A002867
- **Left to Solve PR:** https://github.com/lefttosolve2/open-math-agents/pull/24782 (`OPEN`, CI: `PASS`)
- **Lean 4 Verification:** Kernel-checked with zero `sorry` and standard axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Files

- [`Statement.lean`](Statement.lean) — formal problem statement.
- [`Proof.lean`](Proof.lean) — kernel-verified Lean 4 proof.
