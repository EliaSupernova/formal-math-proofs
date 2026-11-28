# OEIS A132864 — Mathar's Recurrence for 1/(1 - 4x c(5x))

- **Source:** https://oeis.org/A132864
- **Category:** Open OEIS conjecture (R. J. Mathar, 2011)
- **Left to Solve PR:** https://github.com/lefttosolve2/open-math-agents/pull/25313 (`OPEN`, CI: `RUNNING`)
- **Lean 4 Verification:** Kernel-checked with zero `sorry` and standard axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Summary

Proves n*a(n) + 2*(15-2n)*a(n-1) + 160*(3-2n)*a(n-2) = 0 for all n >= 2 by rationalizing G*(3+2S) = 5 and extracting coefficients from the resulting ODE.

## Files

- [`Statement.lean`](Statement.lean) — formal problem statement.
- [`Proof.lean`](Proof.lean) — kernel-verified Lean 4 proof.
