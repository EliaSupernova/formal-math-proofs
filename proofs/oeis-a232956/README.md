# A232956: Number of 2 X n 0..3 arrays with no element x(i,j) adjacent to value 3-x(i,j) horizontally, diagonally or antidiagonally, and top left element zero

- **Source:** https://oeis.org/A232956
- **Left to Solve PR:** https://github.com/lefttosolve2/open-math-agents/pull/25116 (`OPEN`, CI: `PASS`)
- **Lean 4 Verification:** Kernel-checked with zero `sorry` and standard axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Files

- [`Statement.lean`](Statement.lean) — formal problem statement.
- [`Proof.lean`](Proof.lean) — kernel-verified Lean 4 proof.
