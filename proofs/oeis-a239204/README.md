# OEIS A239204 — Mathar's D-Finite Recurrence

- **Source:** https://oeis.org/A239204
- **Category:** Open OEIS conjecture (R. J. Mathar, 2014)
- **Left to Solve PR:** https://github.com/lefttosolve2/open-math-agents/pull/25206 (`OPEN`, CI: `RUNNING`)
- **Lean 4 Verification:** Kernel-checked with zero `sorry` and standard axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Summary

Proves (n+3)a(n) + (-7n-10)a(n-1) + (7n-3)a(n-2) + (-n+2)a(n-3) = 0 for all n >= 3 via the formal power-series differential equation for ((x-1)*sqrt(x^2-6x+1) - x^2 - 4x + 1)/(8x^3).

## Files

- [`Statement.lean`](Statement.lean) — formal problem statement.
- [`Proof.lean`](Proof.lean) — kernel-verified Lean 4 proof.
