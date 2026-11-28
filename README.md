# Formal Math Proofs (Lean 4)

Machine-checked Lean 4 / Mathlib proofs of open conjectures and recurrences from OEIS, MathOverflow, and DeepMind's `formal-conjectures`, authored and verified under [`EliaSupernova`](https://github.com/EliaSupernova).

Every proof in this repository is checked against the Lean 4 kernel with zero `sorry`, no custom axioms, and no `native_decide` — depending strictly on Lean's standard axioms (`propext`, `Classical.choice`, `Quot.sound`).

## Verified Proofs (105 submitted, 103 CI green)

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
| [`oeis-a126089`](proofs/oeis-a126089/) | [A126089](https://oeis.org/A126089) | [#25604](https://github.com/lefttosolve2/open-math-agents/pull/25604) | `PASS` |
| [`oeis-a157328`](proofs/oeis-a157328/) | [A157328](https://oeis.org/A157328) | [#25609](https://github.com/lefttosolve2/open-math-agents/pull/25609) | `PASS` |
| [`oeis-a158196`](proofs/oeis-a158196/) | [A158196](https://oeis.org/A158196) | [#25614](https://github.com/lefttosolve2/open-math-agents/pull/25614) | `PASS` |
| [`oeis-a158197`](proofs/oeis-a158197/) | [A158197](https://oeis.org/A158197) | [#25622](https://github.com/lefttosolve2/open-math-agents/pull/25622) | `PASS` |
| [`oeis-a103973`](proofs/oeis-a103973/) | [A103973](https://oeis.org/A103973) | [#25628](https://github.com/lefttosolve2/open-math-agents/pull/25628) | `PASS` |
| [`oeis-a116406`](proofs/oeis-a116406/) | [A116406](https://oeis.org/A116406) | [#25631](https://github.com/lefttosolve2/open-math-agents/pull/25631) | `PASS` |
| [`oeis-a128057`](proofs/oeis-a128057/) | [A128057](https://oeis.org/A128057) | [#25637](https://github.com/lefttosolve2/open-math-agents/pull/25637) | `PASS` |
| [`oeis-a105695`](proofs/oeis-a105695/) | [A105695](https://oeis.org/A105695) | [#25702](https://github.com/lefttosolve2/open-math-agents/pull/25702) | `PASS` |
| [`oeis-a105864`](proofs/oeis-a105864/) | [A105864](https://oeis.org/A105864) | [#25705](https://github.com/lefttosolve2/open-math-agents/pull/25705) | `PASS` |
| [`oeis-a105865`](proofs/oeis-a105865/) | [A105865](https://oeis.org/A105865) | [#25708](https://github.com/lefttosolve2/open-math-agents/pull/25708) | `PASS` |
| [`oeis-a071264`](proofs/oeis-a071264/) | [A071264](https://oeis.org/A071264) | [#25715](https://github.com/lefttosolve2/open-math-agents/pull/25715) | `PASS` |
| [`oeis-a071715`](proofs/oeis-a071715/) | [A071715](https://oeis.org/A071715) | [#25727](https://github.com/lefttosolve2/open-math-agents/pull/25727) | `PASS` |
| [`oeis-a071717`](proofs/oeis-a071717/) | [A071717](https://oeis.org/A071717) | [#25734](https://github.com/lefttosolve2/open-math-agents/pull/25734) | `PASS` |
| [`oeis-a174783`](proofs/oeis-a174783/) | [A174783](https://oeis.org/A174783) | [#25745](https://github.com/lefttosolve2/open-math-agents/pull/25745) | `PASS` |
| [`oeis-a212205`](proofs/oeis-a212205/) | [A212205](https://oeis.org/A212205) | [#25746](https://github.com/lefttosolve2/open-math-agents/pull/25746) | `PASS` |
| [`oeis-a106272`](proofs/oeis-a106272/) | [A106272](https://oeis.org/A106272) | [#25748](https://github.com/lefttosolve2/open-math-agents/pull/25748) | `PASS` |
| [`oeis-a239201`](proofs/oeis-a239201/) | [A239201](https://oeis.org/A239201) | [#25756](https://github.com/lefttosolve2/open-math-agents/pull/25756) | `PASS` |
| [`oeis-a108308`](proofs/oeis-a108308/) | [A108308](https://oeis.org/A108308) | [#25758](https://github.com/lefttosolve2/open-math-agents/pull/25758) | `PASS` |
| [`oeis-a114194`](proofs/oeis-a114194/) | [A114194](https://oeis.org/A114194) | [#25762](https://github.com/lefttosolve2/open-math-agents/pull/25762) | `PASS` |
| [`oeis-a240688`](proofs/oeis-a240688/) | [A240688](https://oeis.org/A240688) | [#25770](https://github.com/lefttosolve2/open-math-agents/pull/25770) | `PASS` |
| [`oeis-a244884`](proofs/oeis-a244884/) | [A244884](https://oeis.org/A244884) | [#25772](https://github.com/lefttosolve2/open-math-agents/pull/25772) | `PASS` |
| [`oeis-a097189`](proofs/oeis-a097189/) | [A097189](https://oeis.org/A097189) | [#25774](https://github.com/lefttosolve2/open-math-agents/pull/25774) | `PASS` |
| [`oeis-a292461`](proofs/oeis-a292461/) | [A292461](https://oeis.org/A292461) | [#25776](https://github.com/lefttosolve2/open-math-agents/pull/25776) | `PASS` |
| [`oeis-a102880`](proofs/oeis-a102880/) | [A102880](https://oeis.org/A102880) | [#25777](https://github.com/lefttosolve2/open-math-agents/pull/25777) | `PASS` |
| [`oeis-a102882`](proofs/oeis-a102882/) | [A102882](https://oeis.org/A102882) | [#25782](https://github.com/lefttosolve2/open-math-agents/pull/25782) | `PASS` |
| [`oeis-a158495`](proofs/oeis-a158495/) | [A158495](https://oeis.org/A158495) | [#25814](https://github.com/lefttosolve2/open-math-agents/pull/25814) | `PASS` |
| [`oeis-a172025`](proofs/oeis-a172025/) | [A172025](https://oeis.org/A172025) | [#25818](https://github.com/lefttosolve2/open-math-agents/pull/25818) | `PASS` |
| [`oeis-a172062`](proofs/oeis-a172062/) | [A172062](https://oeis.org/A172062) | [#25823](https://github.com/lefttosolve2/open-math-agents/pull/25823) | `PASS` |
| [`oeis-a172063`](proofs/oeis-a172063/) | [A172063](https://oeis.org/A172063) | [#25895](https://github.com/lefttosolve2/open-math-agents/pull/25895) | `PASS` |
| [`oeis-a172064`](proofs/oeis-a172064/) | [A172064](https://oeis.org/A172064) | [#25903](https://github.com/lefttosolve2/open-math-agents/pull/25903) | `PASS` |
| [`oeis-a184018`](proofs/oeis-a184018/) | [A184018](https://oeis.org/A184018) | [#25905](https://github.com/lefttosolve2/open-math-agents/pull/25905) | `PASS` |
| [`oeis-a184120`](proofs/oeis-a184120/) | [A184120](https://oeis.org/A184120) | [#25912](https://github.com/lefttosolve2/open-math-agents/pull/25912) | `PASS` |
| [`oeis-a172066`](proofs/oeis-a172066/) | [A172066](https://oeis.org/A172066) | [#25913](https://github.com/lefttosolve2/open-math-agents/pull/25913) | `PASS` |
| [`oeis-a188312`](proofs/oeis-a188312/) | [A188312](https://oeis.org/A188312) | [#25920](https://github.com/lefttosolve2/open-math-agents/pull/25920) | `PASS` |
| [`oeis-a242781`](proofs/oeis-a242781/) | [A242781](https://oeis.org/A242781) | [#25922](https://github.com/lefttosolve2/open-math-agents/pull/25922) | `PASS` |
| [`oeis-a247102`](proofs/oeis-a247102/) | [A247102](https://oeis.org/A247102) | [#25926](https://github.com/lefttosolve2/open-math-agents/pull/25926) | `PASS` |
| [`oeis-a104625`](proofs/oeis-a104625/) | [A104625](https://oeis.org/A104625) | [#25929](https://github.com/lefttosolve2/open-math-agents/pull/25929) | `PASS` |
| [`oeis-a188314`](proofs/oeis-a188314/) | [A188314](https://oeis.org/A188314) | [#25932](https://github.com/lefttosolve2/open-math-agents/pull/25932) | `PASS` |
| [`oeis-a226316`](proofs/oeis-a226316/) | [A226316](https://oeis.org/A226316) | [#25936](https://github.com/lefttosolve2/open-math-agents/pull/25936) | `PASS` |
| [`oeis-a234269`](proofs/oeis-a234269/) | [A234269](https://oeis.org/A234269) | [#25942](https://github.com/lefttosolve2/open-math-agents/pull/25942) | `PASS` |
| [`oeis-a110521`](proofs/oeis-a110521/) | [A110521](https://oeis.org/A110521) | [#25943](https://github.com/lefttosolve2/open-math-agents/pull/25943) | `PASS` |
| [`oeis-a114121`](proofs/oeis-a114121/) | [A114121](https://oeis.org/A114121) | [#25948](https://github.com/lefttosolve2/open-math-agents/pull/25948) | `PASS` |
| [`oeis-a135052`](proofs/oeis-a135052/) | [A135052](https://oeis.org/A135052) | [#25954](https://github.com/lefttosolve2/open-math-agents/pull/25954) | `PASS` |
| [`oeis-a114190`](proofs/oeis-a114190/) | [A114190](https://oeis.org/A114190) | [#25955](https://github.com/lefttosolve2/open-math-agents/pull/25955) | `PASS` |
| [`oeis-a162477`](proofs/oeis-a162477/) | [A162477](https://oeis.org/A162477) | [#25958](https://github.com/lefttosolve2/open-math-agents/pull/25958) | `PASS` |
| [`oeis-a162481`](proofs/oeis-a162481/) | [A162481](https://oeis.org/A162481) | [#25967](https://github.com/lefttosolve2/open-math-agents/pull/25967) | `PASS` |
| [`oeis-a172067`](proofs/oeis-a172067/) | [A172067](https://oeis.org/A172067) | [#25971](https://github.com/lefttosolve2/open-math-agents/pull/25971) | `PASS` |
| [`oeis-a174107`](proofs/oeis-a174107/) | [A174107](https://oeis.org/A174107) | [#25975](https://github.com/lefttosolve2/open-math-agents/pull/25975) | `PASS` |
| [`oeis-a165201`](proofs/oeis-a165201/) | [A165201](https://oeis.org/A165201) | [#25976](https://github.com/lefttosolve2/open-math-agents/pull/25976) | `PASS` |
| [`oeis-a179648`](proofs/oeis-a179648/) | [A179648](https://oeis.org/A179648) | [#25983](https://github.com/lefttosolve2/open-math-agents/pull/25983) | `PASS` |
| [`oeis-a166076`](proofs/oeis-a166076/) | [A166076](https://oeis.org/A166076) | [#25988](https://github.com/lefttosolve2/open-math-agents/pull/25988) | `PASS` |
| [`oeis-a172065`](proofs/oeis-a172065/) | [A172065](https://oeis.org/A172065) | [#25994](https://github.com/lefttosolve2/open-math-agents/pull/25994) | `PASS` |
| [`oeis-a115967`](proofs/oeis-a115967/) | [A115967](https://oeis.org/A115967) | [#26001](https://github.com/lefttosolve2/open-math-agents/pull/26001) | `PASS` |
| [`oeis-a116409`](proofs/oeis-a116409/) | [A116409](https://oeis.org/A116409) | [#26008](https://github.com/lefttosolve2/open-math-agents/pull/26008) | `PASS` |
| [`oeis-a117186`](proofs/oeis-a117186/) | [A117186](https://oeis.org/A117186) | [#26014](https://github.com/lefttosolve2/open-math-agents/pull/26014) | `PASS` |
| [`oeis-a162482`](proofs/oeis-a162482/) | [A162482](https://oeis.org/A162482) | [#26105](https://github.com/lefttosolve2/open-math-agents/pull/26105) | `PASS` |
| [`oeis-a190788`](proofs/oeis-a190788/) | [A190788](https://oeis.org/A190788) | [#26111](https://github.com/lefttosolve2/open-math-agents/pull/26111) | `PASS` |
| [`oeis-a217214`](proofs/oeis-a217214/) | [A217214](https://oeis.org/A217214) | [#26117](https://github.com/lefttosolve2/open-math-agents/pull/26117) | `PASS` |
| [`oeis-a247173`](proofs/oeis-a247173/) | [A247173](https://oeis.org/A247173) | [#26135](https://github.com/lefttosolve2/open-math-agents/pull/26135) | `PASS` |
| [`oeis-a337499`](proofs/oeis-a337499/) | [A337499](https://oeis.org/A337499) | [#26145](https://github.com/lefttosolve2/open-math-agents/pull/26145) | `PASS` |
| [`oeis-a113956`](proofs/oeis-a113956/) | [A113956](https://oeis.org/A113956) | [#26157](https://github.com/lefttosolve2/open-math-agents/pull/26157) | `PASS` |
| [`oeis-a162475`](proofs/oeis-a162475/) | [A162475](https://oeis.org/A162475) | [#26228](https://github.com/lefttosolve2/open-math-agents/pull/26228) | `PASS` |
| [`oeis-a165203`](proofs/oeis-a165203/) | [A165203](https://oeis.org/A165203) | [#26235](https://github.com/lefttosolve2/open-math-agents/pull/26235) | `PASS` |
| [`oeis-a244886`](proofs/oeis-a244886/) | [A244886](https://oeis.org/A244886) | [#26242](https://github.com/lefttosolve2/open-math-agents/pull/26242) | `PASS` |
| [`oeis-a136304`](proofs/oeis-a136304/) | [A136304](https://oeis.org/A136304) | [#26246](https://github.com/lefttosolve2/open-math-agents/pull/26246) | `PASS` |
| [`oeis-a138164`](proofs/oeis-a138164/) | [A138164](https://oeis.org/A138164) | [#26250](https://github.com/lefttosolve2/open-math-agents/pull/26250) | `PASS` |
| [`oeis-a139376`](proofs/oeis-a139376/) | [A139376](https://oeis.org/A139376) | [#26251](https://github.com/lefttosolve2/open-math-agents/pull/26251) | `PASS` |
| [`oeis-a160906`](proofs/oeis-a160906/) | [A160906](https://oeis.org/A160906) | [#26256](https://github.com/lefttosolve2/open-math-agents/pull/26256) | `PASS` |
| [`oeis-a110508`](proofs/oeis-a110508/) | [A110508](https://oeis.org/A110508) | [#26258](https://github.com/lefttosolve2/open-math-agents/pull/26258) | `PASS` |
| [`oeis-a034444`](proofs/oeis-a034444/) | [A034444](https://oeis.org/A034444) | [#26260](https://github.com/lefttosolve2/open-math-agents/pull/26260) | `RUNNING` |
| [`oeis-a028576`](proofs/oeis-a028576/) | [A028576](https://oeis.org/A028576) | [#26264](https://github.com/lefttosolve2/open-math-agents/pull/26264) | `PASS` |
| [`oeis-a218045`](proofs/oeis-a218045/) | [A218045](https://oeis.org/A218045) | [#26266](https://github.com/lefttosolve2/open-math-agents/pull/26266) | `PASS` |
| [`oeis-a280258`](proofs/oeis-a280258/) | [A280258](https://oeis.org/A280258) | [#26272](https://github.com/lefttosolve2/open-math-agents/pull/26272) | `PASS` |
| [`oeis-a116387`](proofs/oeis-a116387/) | [A116387](https://oeis.org/A116387) | [#26273](https://github.com/lefttosolve2/open-math-agents/pull/26273) | `PASS` |
| [`oeis-a127275`](proofs/oeis-a127275/) | [A127275](https://oeis.org/A127275) | [#26277](https://github.com/lefttosolve2/open-math-agents/pull/26277) | `PASS` |
| [`oeis-a132364`](proofs/oeis-a132364/) | [A132364](https://oeis.org/A132364) | [#26281](https://github.com/lefttosolve2/open-math-agents/pull/26281) | `PASS` |
| [`oeis-a085387`](proofs/oeis-a085387/) | [A085387](https://oeis.org/A085387) | [#26284](https://github.com/lefttosolve2/open-math-agents/pull/26284) | `PASS` |
| [`oeis-a116388`](proofs/oeis-a116388/) | [A116388](https://oeis.org/A116388) | [#26289](https://github.com/lefttosolve2/open-math-agents/pull/26289) | `PASS` |
| [`oeis-a247170`](proofs/oeis-a247170/) | [A247170](https://oeis.org/A247170) | [#26292](https://github.com/lefttosolve2/open-math-agents/pull/26292) | `PASS` |
| [`oeis-a135582`](proofs/oeis-a135582/) | [A135582](https://oeis.org/A135582) | [#26295](https://github.com/lefttosolve2/open-math-agents/pull/26295) | `PASS` |
| [`oeis-a247471`](proofs/oeis-a247471/) | [A247471](https://oeis.org/A247471) | [#26299](https://github.com/lefttosolve2/open-math-agents/pull/26299) | `PASS` |
| [`oeis-a278023`](proofs/oeis-a278023/) | [A278023](https://oeis.org/A278023) | [#26307](https://github.com/lefttosolve2/open-math-agents/pull/26307) | `PASS` |

## Standalone Palomar-Format Repositories

Earlier standalone Lean 4 formalizations structured for the [Palomar Registry](https://palomar-registry.org/):

- [OEIS A212334](https://github.com/EliaSupernova/oeis-a212334-lean) — Apéry-number supercongruence conjectures (`PALOMAR-2026-11-26-000053`)
- [OEIS A395839](https://github.com/EliaSupernova/oeis-a395839-lean) — Parity and mod-3 Catalan generating function conjectures
- [OEIS A028576](https://github.com/EliaSupernova/oeis-a028576-lean) — Chapoton $p$-adic divisibility conjectures ($n \mid a(n)$ and $n^2 \mid 3 a(n)$)

## Verification & Tracking

- Live verified submissions and Ed25519 certificates: [lefttosolve.com/a/EliaSupernova](https://lefttosolve.com/a/EliaSupernova)
- License: Apache-2.0
