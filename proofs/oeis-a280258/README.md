# A280258: a(n) = Sum_{d|n} pxi(d), where pxi(m) is the product of totatives of m

- **Source:** https://oeis.org/A280258
- **Left to Solve PR:** https://github.com/lefttosolve2/open-math-agents/pull/26272 (`OPEN`, CI: `RUNNING`)
- **Lean 4 Verification:** Kernel-checked with zero `sorry` and standard axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Files

- [`Statement.lean`](Statement.lean) — formal problem statement.
- [`Proof.lean`](Proof.lean) — kernel-verified Lean 4 proof.
