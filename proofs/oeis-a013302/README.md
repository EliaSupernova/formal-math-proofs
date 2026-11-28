# OEIS A013302 — Mathar's Double-Factorial Recurrences

- **Source:** https://oeis.org/A013302
- **Category:** Open OEIS conjectures (R. J. Mathar, 2014)
- **Left to Solve PR:** https://github.com/lefttosolve2/open-math-agents/pull/25068 (`OPEN`, CI: `RUNNING`)
- **Lean 4 Verification:** Kernel-checked with zero `sorry` and standard axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Summary

Derives the closed form a(n+1) = n(2n+1)((2n-1)!!)^2 from the even exponential generating function (2-x^2)/(2*sqrt(1-x^2)) and proves both conjectured recurrences.

## Files

- [`Statement.lean`](Statement.lean) — formal problem statement.
- [`Proof.lean`](Proof.lean) — kernel-verified Lean 4 proof.
