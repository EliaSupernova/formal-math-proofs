# OEIS A032088 — Recurrence, Generating Function, and Parity Closed Forms

- **Source:** https://oeis.org/A032088
- **Category:** OEIS (Howroyd / Russell–Rorabaugh)
- **Left to Solve PR:** https://github.com/lefttosolve2/open-math-agents/pull/24728 (`OPEN`, CI: `PASS`)
- **Lean 4 Verification:** Kernel-checked with zero `sorry` and standard axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Summary

Proves the order-3 linear recurrence, rational generating function, and even/odd closed forms for the number of non-palindromic reversible strings over a 5-color alphabet.

## Files

- [`Statement.lean`](Statement.lean) — formal problem statement.
- [`Proof.lean`](Proof.lean) — kernel-verified Lean 4 proof.
