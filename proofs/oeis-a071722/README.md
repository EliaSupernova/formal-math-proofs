# OEIS A071722 — Mathar's Catalan Generating Function Recurrence

- **Source:** https://oeis.org/A071722
- **Category:** Open OEIS conjecture (R. J. Mathar, 2013)
- **Left to Solve PR:** https://github.com/lefttosolve2/open-math-agents/pull/25096 (`OPEN`, CI: `RUNNING`)
- **Lean 4 Verification:** Kernel-checked with zero `sorry` and standard axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Summary

Proves 2(n+3)a(n) + 4(-3n-4)a(n-1) + (17n-9)a(n-2) + 2(-2n+5)a(n-3) = 0 for all n >= 3 via the radical ODE for (1 + x^2 C(x)^2) C(x)^3.

## Files

- [`Statement.lean`](Statement.lean) — formal problem statement.
- [`Proof.lean`](Proof.lean) — kernel-verified Lean 4 proof.
