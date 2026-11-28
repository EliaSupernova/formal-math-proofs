# OEIS A155051 — Mathar's Second-Order D-Finite Recurrence

- **Source:** https://oeis.org/A155051
- **Category:** Open OEIS conjecture (R. J. Mathar, 2015)
- **Left to Solve PR:** https://github.com/lefttosolve2/open-math-agents/pull/24911 (`OPEN`, CI: `PASS`)
- **Lean 4 Verification:** Kernel-checked with zero `sorry` and standard axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Summary

Derives the second-order formal power-series differential equation for c(x^2)*(1+x)/(1-x) (c the Catalan generating function) and proves Mathar's recurrence for all n >= 3.

## Files

- [`Statement.lean`](Statement.lean) — formal problem statement.
- [`Proof.lean`](Proof.lean) — kernel-verified Lean 4 proof.
