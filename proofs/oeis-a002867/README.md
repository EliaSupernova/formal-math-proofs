# OEIS A002867 — Mathar's Conjectured Recurrence

- **Source:** https://oeis.org/A002867
- **Category:** Open OEIS conjecture (R. J. Mathar, 2012)
- **Left to Solve PR:** https://github.com/lefttosolve2/open-math-agents/pull/24782 (`OPEN`, CI: `PASS`)
- **Lean 4 Verification:** Kernel-checked with zero `sorry` and standard axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Summary

Proves a(n) - 2 a(n-1) - 4 n (n-1) a(n-2) = 0 for all n >= 2, where a(n) = binomial(n, floor(n/2)) * (n+1)!.

## Files

- [`Statement.lean`](Statement.lean) — formal problem statement.
- [`Proof.lean`](Proof.lean) — kernel-verified Lean 4 proof.
