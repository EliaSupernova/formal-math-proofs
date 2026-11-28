# OEIS A192989 — Exponential Generating Function Recurrence

- **Source:** https://oeis.org/A192989
- **Category:** OEIS recurrence (R. J. Mathar)
- **Left to Solve PR:** https://github.com/lefttosolve2/open-math-agents/pull/24997 (`OPEN`, CI: `RUNNING`)
- **Lean 4 Verification:** Kernel-checked with zero `sorry` and standard axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Summary

Proves the order-3 recurrence for a(n) = n! [x^n] exp((1+x)^3 - 1) for all n >= 3 via the formal power-series chain rule.

## Files

- [`Statement.lean`](Statement.lean) — formal problem statement.
- [`Proof.lean`](Proof.lean) — kernel-verified Lean 4 proof.
