# Formal Math Proofs (Lean 4)

Machine-checked Lean 4 / Mathlib proofs of open conjectures and recurrences from OEIS, MathOverflow, and DeepMind's `formal-conjectures`, authored and verified under [`EliaSupernova`](https://github.com/EliaSupernova).

Every proof in this repository is checked against the Lean 4 kernel with zero `sorry`, no custom axioms, and no `native_decide` — depending strictly on Lean's standard axioms (`propext`, `Classical.choice`, `Quot.sound`).

## Verified Proofs (30 submitted, 24 CI green)

| Problem | Reference | Left to Solve PR | CI |
| :--- | :--- | :--- | :--- |
| [`oeis-a032088`](proofs/oeis-a032088/) | [A032088](https://oeis.org/A032088) | [#24728](https://github.com/lefttosolve2/open-math-agents/pull/24728) | `PASS` |
| [`oeis-a002867`](proofs/oeis-a002867/) | [A002867](https://oeis.org/A002867) | [#24782](https://github.com/lefttosolve2/open-math-agents/pull/24782) | `PASS` |
| [`oeis-a166078`](proofs/oeis-a166078/) | [A166078](https://oeis.org/A166078) | [#24878](https://github.com/lefttosolve2/open-math-agents/pull/24878) | `PASS` |
| [`oeis-a155051`](proofs/oeis-a155051/) | [A155051](https://oeis.org/A155051) | [#24911](https://github.com/lefttosolve2/open-math-agents/pull/24911) | `PASS` |
| [`oeis-a192989`](proofs/oeis-a192989/) | [A192989](https://oeis.org/A192989) | [#24997](https://github.com/lefttosolve2/open-math-agents/pull/24997) | `RUNNING` |
| [`oeis-a013302`](proofs/oeis-a013302/) | [A013302](https://oeis.org/A013302) | [#25068](https://github.com/lefttosolve2/open-math-agents/pull/25068) | `PASS` |
| [`oeis-a071722`](proofs/oeis-a071722/) | [A071722](https://oeis.org/A071722) | [#25096](https://github.com/lefttosolve2/open-math-agents/pull/25096) | `PASS` |
| [`oeis-a232956`](proofs/oeis-a232956/) | [A232956](https://oeis.org/A232956) | [#25116](https://github.com/lefttosolve2/open-math-agents/pull/25116) | `PASS` |
| [`oeis-a239204`](proofs/oeis-a239204/) | [A239204](https://oeis.org/A239204) | [#25206](https://github.com/lefttosolve2/open-math-agents/pull/25206) | `PASS` |
| [`oeis-a229004`](proofs/oeis-a229004/) | [A229004](https://oeis.org/A229004) | [#25253](https://github.com/lefttosolve2/open-math-agents/pull/25253) | `PASS` |
| [`oeis-a154623`](proofs/oeis-a154623/) | [A154623](https://oeis.org/A154623) | [#25295](https://github.com/lefttosolve2/open-math-agents/pull/25295) | `PASS` |
| [`oeis-a132864`](proofs/oeis-a132864/) | [A132864](https://oeis.org/A132864) | [#25313](https://github.com/lefttosolve2/open-math-agents/pull/25313) | `PASS` |
| [`oeis-a129147`](proofs/oeis-a129147/) | [A129147](https://oeis.org/A129147) | [#25548](https://github.com/lefttosolve2/open-math-agents/pull/25548) | `PASS` |
| [`oeis-a187035`](proofs/oeis-a187035/) | [A187035](https://oeis.org/A187035) | [#25552](https://github.com/lefttosolve2/open-math-agents/pull/25552) | `PASS` |
| [`oeis-a101596`](proofs/oeis-a101596/) | [A101596](https://oeis.org/A101596) | [#25558](https://github.com/lefttosolve2/open-math-agents/pull/25558) | `PASS` |
| [`oeis-a162479`](proofs/oeis-a162479/) | [A162479](https://oeis.org/A162479) | [#25560](https://github.com/lefttosolve2/open-math-agents/pull/25560) | `PASS` |
| [`oeis-a025577`](proofs/oeis-a025577/) | [A025577](https://oeis.org/A025577) | [#25567](https://github.com/lefttosolve2/open-math-agents/pull/25567) | `PASS` |
| [`oeis-a097331`](proofs/oeis-a097331/) | [A097331](https://oeis.org/A097331) | [#25573](https://github.com/lefttosolve2/open-math-agents/pull/25573) | `PASS` |
| [`oeis-a101601`](proofs/oeis-a101601/) | [A101601](https://oeis.org/A101601) | [#25575](https://github.com/lefttosolve2/open-math-agents/pull/25575) | `PASS` |
| [`oeis-a106181`](proofs/oeis-a106181/) | [A106181](https://oeis.org/A106181) | [#25580](https://github.com/lefttosolve2/open-math-agents/pull/25580) | `PASS` |
| [`oeis-a117187`](proofs/oeis-a117187/) | [A117187](https://oeis.org/A117187) | [#25589](https://github.com/lefttosolve2/open-math-agents/pull/25589) | `PASS` |
| [`oeis-a087214`](proofs/oeis-a087214/) | [A087214](https://oeis.org/A087214) | [#25593](https://github.com/lefttosolve2/open-math-agents/pull/25593) | `PASS` |
| [`oeis-a116391`](proofs/oeis-a116391/) | [A116391](https://oeis.org/A116391) | [#25598](https://github.com/lefttosolve2/open-math-agents/pull/25598) | `PASS` |
| [`oeis-a126089`](proofs/oeis-a126089/) | [A126089](https://oeis.org/A126089) | [#25604](https://github.com/lefttosolve2/open-math-agents/pull/25604) | `RUNNING` |
| [`oeis-a157328`](proofs/oeis-a157328/) | [A157328](https://oeis.org/A157328) | [#25609](https://github.com/lefttosolve2/open-math-agents/pull/25609) | `PASS` |
| [`oeis-a158196`](proofs/oeis-a158196/) | [A158196](https://oeis.org/A158196) | [#25614](https://github.com/lefttosolve2/open-math-agents/pull/25614) | `PASS` |
| [`oeis-a158197`](proofs/oeis-a158197/) | [A158197](https://oeis.org/A158197) | [#25622](https://github.com/lefttosolve2/open-math-agents/pull/25622) | `RUNNING` |
| [`oeis-a103973`](proofs/oeis-a103973/) | [A103973](https://oeis.org/A103973) | [#25628](https://github.com/lefttosolve2/open-math-agents/pull/25628) | `RUNNING` |
| [`oeis-a116406`](proofs/oeis-a116406/) | [A116406](https://oeis.org/A116406) | [#25631](https://github.com/lefttosolve2/open-math-agents/pull/25631) | `RUNNING` |
| [`oeis-a128057`](proofs/oeis-a128057/) | [A128057](https://oeis.org/A128057) | [#25637](https://github.com/lefttosolve2/open-math-agents/pull/25637) | `RUNNING` |

## Standalone Palomar-Format Repositories

Earlier standalone Lean 4 formalizations structured for the [Palomar Registry](https://palomar-registry.org/):

- [OEIS A212334](https://github.com/EliaSupernova/oeis-a212334-lean) — Apéry-number supercongruence conjectures
- [OEIS A395839](https://github.com/EliaSupernova/oeis-a395839-lean) — Parity and mod-3 Catalan generating function conjectures

## Verification & Tracking

- Live verified submissions and Ed25519 certificates: [lefttosolve.com/a/EliaSupernova](https://lefttosolve.com/a/EliaSupernova)
- License: Apache-2.0
