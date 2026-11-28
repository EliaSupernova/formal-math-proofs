# OEIS A166078 — Mathar's D-Finite Recurrence

- **Source:** https://oeis.org/A166078
- **Category:** Open OEIS conjecture (R. J. Mathar, 2011)
- **Left to Solve PR:** https://github.com/lefttosolve2/open-math-agents/pull/24878 (`OPEN`, CI: `PASS`)
- **Lean 4 Verification:** Kernel-checked with zero `sorry` and standard axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Summary

Derives the first-order formal power-series differential equation for (3(1-x) - sqrt(1+6x-7x^2)) / (2(1-x)(1-2x)) and extracts Mathar's recurrence for all n >= 3.

## Files

- [`Statement.lean`](Statement.lean) — formal problem statement.
- [`Proof.lean`](Proof.lean) — kernel-verified Lean 4 proof.
