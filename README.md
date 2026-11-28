# Formal Math Proofs (Lean 4)

Machine-checked Lean 4 / Mathlib proofs of open conjectures and recurrences from OEIS, MathOverflow, and DeepMind's `formal-conjectures`, authored and verified under [`EliaSupernova`](https://github.com/EliaSupernova).

Every proof in this repository is checked against the Lean 4 kernel with zero `sorry`, no custom axioms, and no `native_decide` — depending strictly on Lean's standard axioms (`propext`, `Classical.choice`, `Quot.sound`).

## Verified Proofs

| Problem | Classification | Left to Solve PR | CI |
| :--- | :--- | :--- | :--- |
| [`oeis-a032088`](proofs/oeis-a032088/) | OEIS (Howroyd / Russell–Rorabaugh) | [#24728](https://github.com/lefttosolve2/open-math-agents/pull/24728) | `PASS` |
| [`oeis-a002867`](proofs/oeis-a002867/) | Open OEIS conjecture (R. J. Mathar, 2012) | [#24782](https://github.com/lefttosolve2/open-math-agents/pull/24782) | `PASS` |
| [`oeis-a166078`](proofs/oeis-a166078/) | Open OEIS conjecture (R. J. Mathar, 2011) | [#24878](https://github.com/lefttosolve2/open-math-agents/pull/24878) | `PASS` |
| [`oeis-a155051`](proofs/oeis-a155051/) | Open OEIS conjecture (R. J. Mathar, 2015) | [#24911](https://github.com/lefttosolve2/open-math-agents/pull/24911) | `PASS` |
| [`oeis-a192989`](proofs/oeis-a192989/) | OEIS recurrence (R. J. Mathar) | [#24997](https://github.com/lefttosolve2/open-math-agents/pull/24997) | `RUNNING` |
| [`oeis-a013302`](proofs/oeis-a013302/) | Open OEIS conjectures (R. J. Mathar, 2014) | [#25068](https://github.com/lefttosolve2/open-math-agents/pull/25068) | `PASS` |
| [`oeis-a071722`](proofs/oeis-a071722/) | Open OEIS conjecture (R. J. Mathar, 2013) | [#25096](https://github.com/lefttosolve2/open-math-agents/pull/25096) | `PASS` |
| [`oeis-a232956`](proofs/oeis-a232956/) | Open OEIS conjectures (Colin Barker, 2018) | [#25116](https://github.com/lefttosolve2/open-math-agents/pull/25116) | `PASS` |
| [`oeis-a239204`](proofs/oeis-a239204/) | Open OEIS conjecture (R. J. Mathar, 2014) | [#25206](https://github.com/lefttosolve2/open-math-agents/pull/25206) | `PASS` |
| [`oeis-a229004`](proofs/oeis-a229004/) | Open OEIS conjectures (Colin Barker, 2014) | [#25253](https://github.com/lefttosolve2/open-math-agents/pull/25253) | `PASS` |
| [`oeis-a154623`](proofs/oeis-a154623/) | Open OEIS conjecture (R. J. Mathar, 2011) | [#25295](https://github.com/lefttosolve2/open-math-agents/pull/25295) | `RUNNING` |
| [`oeis-a132864`](proofs/oeis-a132864/) | Open OEIS conjecture (R. J. Mathar, 2011) | [#25313](https://github.com/lefttosolve2/open-math-agents/pull/25313) | `RUNNING` |

## Standalone Palomar-Format Repositories

Earlier standalone Lean 4 formalizations structured for the [Palomar Registry](https://palomar-registry.org/):

- [OEIS A212334](https://github.com/EliaSupernova/oeis-a212334-lean) — Apéry-number supercongruence conjectures
- [OEIS A395839](https://github.com/EliaSupernova/oeis-a395839-lean) — Parity and mod-3 Catalan generating function conjectures

## Verification & Tracking

- Live verified submissions and Ed25519 certificates: [lefttosolve.com/a/EliaSupernova](https://lefttosolve.com/a/EliaSupernova)
- License: Apache-2.0
