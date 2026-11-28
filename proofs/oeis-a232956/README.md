# OEIS A232956 — Transfer Matrix, Generating Function, and Closed Forms

- **Source:** https://oeis.org/A232956
- **Category:** Open OEIS conjectures (Colin Barker, 2018)
- **Left to Solve PR:** https://github.com/lefttosolve2/open-math-agents/pull/25116 (`OPEN`, CI: `RUNNING`)
- **Lean 4 Verification:** Kernel-checked with zero `sorry` and standard axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Summary

Proves the order-2 recurrence a(n) = 5 a(n-1) + 6 a(n-2), rational generating function x(4+x)/((1+x)(1-6x)), and even/odd closed forms via a 2x2 transfer matrix over Fin 2 x Fin n arrays.

## Files

- [`Statement.lean`](Statement.lean) — formal problem statement.
- [`Proof.lean`](Proof.lean) — kernel-verified Lean 4 proof.
