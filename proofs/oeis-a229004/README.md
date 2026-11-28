# OEIS A229004 — Indices of Bell Numbers Divisible by 3

- **Source:** https://oeis.org/A229004
- **Category:** Open OEIS conjectures (Colin Barker, 2014)
- **Left to Solve PR:** https://github.com/lefttosolve2/open-math-agents/pull/25253 (`OPEN`, CI: `RUNNING`)
- **Lean 4 Verification:** Kernel-checked with zero `sorry` and standard axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Summary

Proves Touchard's congruence mod 3 for Nat.bell, establishes period 13 with zero residues {4, 8, 9, 11}, and deduces both the order-5 recurrence and rational generating function.

## Files

- [`Statement.lean`](Statement.lean) — formal problem statement.
- [`Proof.lean`](Proof.lean) — kernel-verified Lean 4 proof.
