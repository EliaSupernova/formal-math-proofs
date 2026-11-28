# OEIS A154623 — Mathar's Catalan Substitution Recurrence

- **Source:** https://oeis.org/A154623
- **Category:** Open OEIS conjecture (R. J. Mathar, 2011)
- **Left to Solve PR:** https://github.com/lefttosolve2/open-math-agents/pull/25295 (`OPEN`, CI: `RUNNING`)
- **Lean 4 Verification:** Kernel-checked with zero `sorry` and standard axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Summary

Proves n*a(n) + 2*(8-7n)*a(n-1) + 45*(n-2)*a(n-2) = 0 for all n >= 2 via the first-order power-series ODE for 1 + (x/(1-5x)) c(x/(1-5x)).

## Files

- [`Statement.lean`](Statement.lean) — formal problem statement.
- [`Proof.lean`](Proof.lean) — kernel-verified Lean 4 proof.
