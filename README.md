# NineLives: Optimal Decoding and Golay Outer Codes to Protect Logical Qubits on Biased-Noise Cat Qubits

**Adhiti Murthy** · Plano West Senior High School · Independent research, 2026–27 (school science fair, then DRSEF)

**Status:** All experiments are complete and verified; the results are final at commit `959e575` with 158 tests passing. This is a public summary repository. The source code lives in a private repository during competition season and is available to judges on request.

---

## Abstract

Quantum computers need logical qubits that fail far less often than their physical qubits. Cat qubits make bit flips the only significant error, so classical codes can protect them. The recent Tornado code (Ho et al., 2026) stores 9 logical qubits on 63 cat qubits, but its two-stage decoder discards information, and its logical error rate falls only as *p*⁶. NineLives asks how much more protection the same 63 qubits can give. I built an exact maximum-likelihood (ML) decoder that keeps the flip count of every block, and replaced the Reed–Solomon outer code with a shortened Golay [21, 9] code. I also compared five outer codes per logical bit, and tested every design against bursts of correlated errors like those caused by radiation. Error rates were computed with exact counting, subset sampling and Monte Carlo, and checked by 158 automated tests and a Stim circuit simulation. ML decoding raised the error-suppression exponent from 6 to 9.03, and Golay + ML raised it to 11.96, matching the predicted 9 and 12 (H1). At *p* = 0.01, this lowers the logical error rate from 5.4 × 10⁻⁹ to 2.6 × 10⁻¹⁶ without extra qubits. Under bursts the ranking changed: symbol-decoded Reed–Solomon led for bursts longer than 3 bits and near realistic burst rates (H2). Interleaving each block's qubits across the chip protected every design against the bursts tested. Matching the decoder, the code and the qubit layout to the hardware's noise can make cat-qubit memories dramatically more reliable.

---

## Contents

1. [Background](#background)
2. [Research questions and hypotheses](#research-questions-and-hypotheses)
3. [Task checklist](#task-checklist)
4. [Code parameters](#code-parameters)
5. [Error models](#error-models)
6. [Mathematical model](#mathematical-model)
7. [Implementation](#implementation)
8. [Verification](#verification)
9. [Experiments and settings](#experiments-and-settings)
10. [Results](#results)
11. [Recommended design](#recommended-design)
12. [Limitations and future work](#limitations-and-future-work)
13. [Repository contents](#repository-contents)
14. [Relation to the summer project](#relation-to-the-summer-project)
15. [Acknowledgments](#acknowledgments)
16. [References](#references)

---

## Background

A **cat qubit** stores information in two coherent states of a microwave resonator. Making the states larger suppresses bit flips (X errors) exponentially, but only makes phase flips more frequent linearly. Under strongly biased noise, the dominant error can be treated as a single classical error type, so a code must protect against one channel. This means any classical linear code can be promoted to a Clifford stabilizer code built only from Z-type checks, and decoding becomes a classical problem.

The **Tornado code** [[63, 9, 18]] (Ho et al., 2026) uses this idea in two layers:

1. **Outer code.** The Reed–Solomon code [7, 3, 5] over GF(8) is expanded into a binary [21, 9, 6] code, which turns 9 logical bits into 21 bits.
2. **Inner code.** A repetition-3 code copies each of the 21 bits onto 3 cat qubits, for 63 qubits in total.

![How the code is built](figures/board/fig04_building_the_code.png)

![The Tornado code as a concatenated code](figures/board/fig06_concatenated_code.png)

The paper decodes in **two stages**: a majority vote inside each block of 3, then a syndrome lookup on the 21 voted bits. The vote throws away how close each vote was: a block with 1 flip is treated the same as a block with 0 flips. As a result, the smallest fatal error is 2 flips in each of 3 blocks, and the logical error rate scales as

$$p_L \propto p^{6}.$$

An exponent of 6 means halving *p* cuts *p*_L by 2⁶ = 64×. Each extra unit of exponent doubles that gain, so the exponent is the most important property of the code at low *p*.

**NineLives keeps the same 63 qubits and asks three questions.** Can a better decoder raise the exponent? Can a better outer code raise it further? And which design survives the correlated error bursts that radiation causes in real superconducting chips (McEwen et al., 2022)?

---

## Research questions and hypotheses

### Main question

How much can an exact maximum-likelihood decoder and a Golay outer code improve the logical error rate of a 63-cat-qubit Tornado-style memory, and which design survives burst errors best?

### Goals

1. Rebuild the Tornado code and two-stage decoder, and reproduce the published logical error rate.
2. Build an exact ML decoder for the concatenated code and a shortened Golay [21, 9, 8] outer code on the same 63 qubits.
3. Compare five outer codes per logical bit (Experiment A).
4. Test every design against single bursts, random bursts and realistic radiation-impact rates, with adjacent and interleaved qubit layouts (Experiment B).

### Hypotheses

**H1 (decoder and code).** On 63 qubits, the error-suppression exponent will rise from 6 (RS two-stage) to about 9 (RS + ML), 8 (Golay two-stage) and 12 (Golay + ML).

**H2 (bursts).** Under burst errors the ranking will change. Symbol-decoded Reed–Solomon will lead once bursts exceed 3 bits, because a burst of adjacent bits damages few GF(8) symbols.

---

## Task checklist

- [x] Summer baseline reproduced: GF(8), RS [21, 9, 6], lookup table, two-stage Tornado decoder
- [x] Minimum distances checked by full enumeration (RS d = 6, 21 weight-6 codewords; Golay d = 8, 210 weight-8 codewords)
- [x] Exact counting engine for two-stage decoders
- [x] Exact ML decoder for repetition-wrapped codes, with ties broken at random
- [x] Fixed-weight subset sampling for rare ML failures
- [x] Shortened Golay [21, 9, 8] and [23, 12, 7]; Hamming [7, 4]; BCH [15, 7]; RS [15, 9] over GF(16)
- [x] Symbol-level RS decoder
- [x] Burst noise: single, random-rate and realistic-rate bursts; adjacent and interleaved layouts
- [x] Stim circuit cross-check
- [x] 158 tests passing, including sabotage checks
- [x] Results at seed 2026, commit `959e575`, with run metadata in every file
- [x] Figures, board and results write-up
- [ ] Research binder
- [ ] Circuit-level noise (future work)

---

## Code parameters

All codes below are bit-flip (Z-check) codes. Each has phase-flip distance d_Z = 1 because the cat qubit itself suppresses phase errors.

| Code | Parameters | Qubits per logical qubit (n/k) | Two-stage exponent | ML exponent |
|---|---|---|---|---|
| Repetition-3 | [[3, 1, 3]] | 3 | 2 | 2 |
| RS outer only | [[21, 9, 6]] | 2.33 | 3 | 3 |
| **Tornado** (RS ⊗ rep-3) | [[63, 9, 18]] | 7 | 6 | **9** |
| **Golay Tornado** (Golay ⊗ rep-3) | [[63, 9, 24]] | 7 | 8 | **12** |

Two rules explain the exponents, where *d* is the outer code's distance and *t* = ⌊(*d* − 1)/2⌋:

- **Two-stage** fails first when *t* + 1 blocks each get 2 flips, so its first failing weight is 2(*t* + 1). That is 6 for RS and 8 for Golay.
- **ML** fails first when an error makes a wrong codeword at least as likely as the right one. A weight-*d* outer codeword differs from the right one on 3*d* qubits, so the first failing weight is ⌈3*d*/2⌉. That is 9 for RS and 12 for Golay.

The Golay Tornado code has distance 24 on the same 63 qubits, compared with 18 for the original. A pure repetition code would need 24 qubits per logical qubit to reach the same distance.

---

## Error models

### 1. Independent bit flips (code capacity)

1. Encode the 9-bit message into 63 bits.
2. Flip each qubit independently with probability *p*.
3. Extract syndromes perfectly (no measurement or gate noise, one round).
4. Decode and compare the 9 decoded bits with the message. Any difference is one logical failure.

### 2. Burst errors

A radiation impact flips a run of **b neighbouring qubits** at once. The burst is combined (OR) with ordinary independent flips. Two qubit layouts are compared:

- **Adjacent:** the 3 copies of bit *i* sit together (qubit 3*i* + *j*), so a burst can wipe out a whole block.
- **Interleaved:** the copies are spread out (qubit 21*j* + *i*), so a burst hits at most one copy of each bit, as long as *b* ≤ 21.

![Burst layouts and methodology](figures/board/fig08_methodology.png)

Three burst experiments were run:

| Burst experiment | What happens | Why |
|---|---|---|
| Single burst | One burst of length *b*, no other noise, at every position | Which designs *always* correct a burst |
| Random rate *r* | A burst starts in a round with probability *r* (0.01 or 0.002) | Stress test; *r* is far above real rates, chosen so failures are measurable |
| Realistic rate | $p_L(P) = (1-P)\,p_{L,0} + P\,F$ | Real impact rates of one every few to 10 seconds give *P* ≈ 10⁻⁷ per 1 µs round |

In the realistic model, *p*_L,0 is the burst-free error rate, *F* is the failure probability given a burst, and *P* is the chance of a burst in one round.

---

## Mathematical model

### Field arithmetic

GF(8) uses the primitive polynomial x³ + x + 1, so α³ = α + 1. Elements are 3-bit strings; addition is XOR and multiplication is shift-and-reduce.

### Reed–Solomon outer code

RS [7, 3, 5] has generator polynomial

$$g(x) = (x-\alpha)(x-\alpha^2)(x-\alpha^3)(x-\alpha^4).$$

Each GF(8) symbol is written as 3 bits (lowest bit first), which gives the binary [21, 9, 6] code. Its 512 codewords have minimum weight 6, and there are 21 codewords of that weight.

### Golay outer code

The shortened Golay code [21, 9, 8] comes from the extended Golay code [24, 12, 8] by fixing 3 message bits to zero and deleting those positions. It has the same length and dimension as the binary RS code, so it fits the same 63 qubits, but its distance is 8 instead of 6. It has 210 codewords of weight 8.

### Two-stage decoder (baseline)

1. Majority-vote each block of 3, giving 21 hard bits.
2. Compute the syndrome $\sigma = H e^{T} \bmod 2$ and look up the lowest-weight error (1,359 entries for RS, weights 0–3).

### Exact ML decoder (new)

Let *W*_j ∈ {0, 1, 2, 3} be the number of 1s in block *j* of the received 63 bits. Under independent flips, the most likely codeword *c* is the one that maximizes

$$\text{score}(c) = \sum_{j=1}^{21} (3 - 2W_j)\,c_j .$$

A block with *W*_j = 0 votes strongly for 0 (weight +3 against setting the bit), a block with *W*_j = 1 votes weakly (+1), and so on. The two-stage decoder treats *W*_j = 0 and *W*_j = 1 the same, and that is exactly the information it throws away. With only 512 codewords, NineLives scores all of them at once with one matrix product, so the decoder is exact rather than approximate. Ties between *k* best codewords are broken at random, which fails with probability 1 − 1/*k*.

### Exact logical error rate

For decoders that depend only on the error pattern, the logical error rate is an exact sum over error weight *w*:

$$p_L(p) = \sum_{w=0}^{63} f(w)\binom{63}{w}p^{w}(1-p)^{63-w},$$

where *f*(*w*) is the fraction of weight-*w* errors that cause a failure. The slope of log *p*_L against log *p* at small *p* equals the first weight with *f*(*w*) > 0.

![Code theory circuit](figures/board/fig_code_theory_circuit.png)

---

## Implementation

The pipeline runs from code construction through noise, decoding and estimation to analysis:

![Simulation pipeline](figures/board/fig05_birds_eye_pipeline.png)

### Private repository layout

| Part | Responsibility |
|---|---|
| `codes/` | GF(8) and GF(16) arithmetic; RS, Golay, Hamming and BCH constructions; repetition concatenation |
| `decoders/` | Syndrome lookup, two-stage, exact ML (`ml.py`), symbol-level RS (`symbol.py`) |
| `noise.py` | Independent flips, bursts, adjacent and interleaved layouts |
| `exact.py` | Exact *f*(*w*) and *p*_L(*p*) for the two-stage decoders |
| `sampling.py` | Fixed-weight subset sampling and Monte Carlo with Wilson intervals |
| `stim_check.py` | Stim circuit version of the code, used as a cross-check |
| `run_experiments.py` | `phase1`, `expA`, `expB` and `expB_realistic` runs; writes CSV/JSON with run metadata |
| `analysis.py` | Fits, tables and result figures |
| `board_figures.py` | Board diagrams and tables, generated from the result files |
| `tests/` | 158 pytest tests |

The stack is Python 3.12 with numpy, scipy, galois, stim, sinter, matplotlib, statsmodels and pytest.

### Estimation methods

| Method | Used for | Why |
|---|---|---|
| Exact counting | Two-stage decoders | The failure condition depends only on how many blocks lose their vote, so *f*(*w*) can be counted exactly |
| Fixed-weight subset sampling | ML decoders at low *p* | Failures below ~10⁻¹⁰ are too rare for plain Monte Carlo; sampling each weight *w* separately and adding the terms gives the whole curve |
| Monte Carlo, 95 % Wilson intervals | High *p*, bursts, cross-checks | Direct and assumption-free; all decoders in a comparison decode the same error samples |

Any value backed by fewer than 10 observed failures is reported only as an upper bound (≤).

![Shots needed](figures/board/fig15_shots_needed.png)

At the Golay + ML error rate, plain Monte Carlo would need about 4 × 10¹⁶ shots for 10 failures, about 25,000 years at 50,000 shots per second. Subset sampling is what makes these results measurable.

---

## Verification

| # | Check | Result |
|---|---|---|
| 1 | GF(8) tables and arithmetic | Match x³ + x + 1 powers |
| 2 | RS and Golay generator and parity-check matrices | H·Gᵀ = 0 (mod 2) |
| 3 | Minimum distance by enumeration | RS d = 6 (21 codewords); Golay [21, 9] d = 8 (210 codewords) |
| 4 | Lookup table | 1,359 syndromes for RS |
| 5 | Tornado reproduction at *p* = 0.1 | Exact 5.18 × 10⁻³; Monte Carlo 5.27 × 10⁻³; paper 5.3 × 10⁻³ |
| 6 | First failing weights | 6, 9, 8, 12, exactly as predicted |
| 7 | ML first-failure fraction | RS + ML *f*(9) = 2.157 × 10⁻⁵, matching an exact count over all 1,020,999 tie patterns |
| 8 | Stim circuit cross-check | Matches the bit-level model |
| 9 | Sabotage tests | Deliberately planted bugs are caught by the test suite |
| 10 | Reproducibility | Every result file records seed, git commit and package versions |

---

## Experiments and settings

| Experiment | Designs | Sweep | Purpose |
|---|---|---|---|
| Phase 1 | RS and Golay [21, 9], each with two-stage and ML decoding | 21 values of *p*, log-spaced from 10⁻³ to 10⁻¹ | Test H1 |
| A | Hamming [7, 4], BCH [15, 7], RS [21, 9], Golay [21, 9], Golay [23, 12], each with two-stage and ML | Log-spaced *p* grid | Best outer code per logical bit |
| B, single | Outer codes alone and wrapped designs, both layouts | *b* = 1–12, every position | Which designs always correct a burst |
| B, random | Same | *r* = 0.01, 0.002; *p* = 0.01, 0.05 | Stress test of the ranking (200,000 shots per point) |
| B, realistic | Wrapped designs, both layouts | Sweep of burst probability *P*; *p* = 0.01 and 0.05; *b* = 3–12 | Ranking at real impact rates |

All runs use seed 2026. Slopes are least-squares fits of log *p*_L against log *p* for *p* ≤ 0.01. The fit range is always stated, because the slope over 0.1–0.15 is lower (5.6, 8.2, 6.5, 9.9).

---

## Results

### Phase 1 (H1): same 63 qubits, much faster error suppression

| Design | First failing weight | Predicted slope | Measured slope (*p* ≤ 0.01) | *p*_L at *p* = 0.1 (MC) | *p*_L at *p* = 0.01 |
|---|---|---|---|---|---|
| RS two-stage (Tornado) | 6 | 6 | **6.00** | 5.27 × 10⁻³ | 5.36 × 10⁻⁹ |
| Golay two-stage | 8 | 8 | **7.99** | 2.58 × 10⁻³ | 4.56 × 10⁻¹¹ |
| RS + ML | 9 | 9 | **9.03** | 3.06 × 10⁻⁴ | 4.24 × 10⁻¹³ |
| Golay + ML | 12 | 12 | **11.96** | 8.3 × 10⁻⁵ | 2.58 × 10⁻¹⁶ |

![Logical vs physical error rate](figures/phase1_curves.png)

**What it shows:** All four measured slopes match their predictions to within 0.04, so H1 is supported. At *p* = 0.01, ML decoding alone makes RS fail about 12,600 times less often. The Golay code adds another factor of about 1,600. Together they give about 2 × 10⁷, with no extra qubits.

![Failure fraction by error weight](figures/phase1_fw.png)

**What it shows:** Each design has a hard floor: it never fails below its first failing weight. That weight is the slope. The ML decoders start failing later because they still use the information inside each block.

### Experiment A: Golay [21, 9] + ML is the best of five outer codes

| Outer code | n/k | Slope (two-stage / ML) | *p** where per-bit *p*_L < 10⁻⁶ (two-stage / ML) | Per-bit *p*_L at *p* = 0.01 (two-stage / ML) |
|---|---|---|---|---|
| Hamming [7, 4] | 5.25 | 3.99 / 5.00 | 0.0121 / 0.0216 | 4.7 × 10⁻⁷ / 2.2 × 10⁻⁸ |
| BCH [15, 7] | 6.43 | 5.99 / 8.01 | 0.0310 / 0.0535 | 1.2 × 10⁻⁹ / 1.6 × 10⁻¹² |
| RS [21, 9] | 7.00 | 5.99 / 8.99 | 0.0345 / 0.0669 | 6.0 × 10⁻¹⁰ / 4.7 × 10⁻¹⁴ |
| **Golay [21, 9]** | 7.00 | 7.99 / **11.96** | 0.0468 / **0.0813** | 5.2 × 10⁻¹² / **2.9 × 10⁻¹⁷** |
| Golay [23, 12] | 5.75 | 7.99 / 10.98 | 0.0462 / 0.0700 | 5.8 × 10⁻¹² / 7.3 × 10⁻¹⁶ |

![Per-logical-bit error rate](figures/expA_curves.png)

![Table 1](figures/board/table1_outer_codes.png)

**What it shows:** Normalizing per logical bit makes codes of different sizes comparable. Golay [21, 9] + ML has the steepest slope and tolerates the highest physical error rate, *p** = 0.081. Golay [23, 12] uses fewer qubits per logical bit (5.75) and comes second, which makes it a good choice when qubits are scarce. ML helps every code, and the gain always matches ⌈3*d*/2⌉.

### Experiment B (H2): bursts change the ranking

#### Single bursts, outer code alone (fraction of burst positions corrected)

| Outer code | b = 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| RS [21, 9], bit ML | 1 | 1 | 1 | 0.50 | 0 | 0 | 0 |
| **RS [21, 9], symbol** | 1 | 1 | 1 | **1** | **0.78** | **0.45** | **0.26** |
| Golay [21, 9], ML | 1 | 1 | 1 | 0.31 | 0.06 | 0 | 0 |
| Golay [23, 12], ML | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| RS [15, 9] over GF(16), symbol (60 bits) | 1 | 1 | 1 | 1 | 1 | 1 | 1 |

A burst of *b* adjacent bits touches at most ⌈(*b* − 1)/3⌉ + 1 GF(8) symbols, so symbol decoding treats it as a few symbol errors. A bit-level decoder sees *b* separate errors.

#### Single bursts, wrapped 63-qubit designs

- **Adjacent layout:** every design corrects every burst up to *b* = 9. At *b* = 12, only RS symbol decoding corrects all positions (RS + ML 0.83, Golay + ML 0.67, two-stage 0).
- **Interleaved layout:** every design corrects every burst up to *b* = 12.

![Table 2](figures/board/table2_single_bursts.png)

#### Random bursts (stress test)

- **Outer codes (*r* = 0.01):** Golay ML is best at *b* = 1, the two tie at *b* = 2, and RS symbol is best from *b* = 3. At *r* = 0.002 they tie at *b* = 3, and symbol is best from *b* = 4.
- **Wrapped adjacent (*p* = 0.05):** Golay + ML is best at *b* = 3, and RS symbol is best at *b* = 6, 9 and 12.
- **Wrapped interleaved:** RS + ML is best for *b* = 3–9, and ties with Golay + ML at *b* = 12.

![Burst stress test](figures/expB_bursts.png)

#### Realistic burst rates (*p* = 0.01, *b* = 12, *P* = 10⁻⁷)

| Design | Adjacent layout *p*_L | Interleaved layout *p*_L |
|---|---|---|
| RS symbol | **1.97 × 10⁻⁸** | — |
| RS + ML | 2.29 × 10⁻⁸ | ≤ 4.12 × 10⁻¹² |
| Golay + ML | 4.37 × 10⁻⁸ | ≤ 1.92 × 10⁻¹² |
| Golay two-stage | 1.00 × 10⁻⁷ | — |
| RS two-stage | 1.05 × 10⁻⁷ | — |

RS symbol decoding overtakes Golay + ML once *P* > 4.4 × 10⁻⁸, and overtakes RS + ML once *P* > 8.5 × 10⁻⁸. These crossovers lie right around the real impact rate, so the lead is a crossover, not a clean win. With interleaving, bursts are corrected so reliably that only upper bounds could be measured, at least 3,000 times below the adjacent layout. These bounds are not ranked against each other.

![Realistic burst rates](figures/expB_realistic.png)

**What it shows:** H2 is supported. Bursts reverse the independent-noise ranking for adjacent layouts, with symbol-decoded RS ahead once bursts exceed 3 bits. The bigger lesson is that the qubit layout matters more than the code: interleaving turns bursts from the dominant failure into a minor one.

---

## Recommended design

![Original vs NineLives](figures/board/fig14_recommended_design.png)

**Golay [21, 9] outer code + exact ML decoder + interleaved layout**, on the same 63 cat qubits.

- It has the steepest exponent (11.96) and the highest tolerable error rate (*p** = 0.081).
- At *p* = 0.01, it fails about 2 × 10⁷ times less often than the original Tornado design.
- Interleaving makes 12-qubit bursts correctable at every position.
- If a chip cannot interleave its qubits, RS with symbol decoding is the safer choice near realistic burst rates.

---

## Limitations and future work

**Limitations**

- **Code-capacity model.** Syndrome extraction is perfect and runs once; there is no gate or measurement noise. The gains are shown only within this model.
- **Phase flips ignored.** The residual phase-flip channel of cat qubits (d_Z = 1) is not modelled.
- **ML assumes independent noise.** The ML decoder is optimal for independent flips, not for bursts.
- **Optimistic bursts.** The burst model is a line of *b* qubits in one round. Real impacts can affect a whole chip and last many rounds.
- **Stress-test rates.** The random-burst rates *r* were chosen so failures are measurable, not for realism.
- **Bounds.** Values from fewer than 10 failures are upper bounds, and subset-sampling bands are summed per-weight intervals.
- **Cross-check scope.** Stim checks the simulation pipeline, not new physics.

**Future work**

1. Circuit-level noise with noisy measurements and repeated syndrome rounds.
2. A burst-aware decoder that treats detected hit regions as erasures.
3. Chip-wide, multi-round burst models based on measured hardware data.
4. Real-time ML decoding on FPGA-class hardware, and tests on a real cat-qubit chip.
5. Larger outer codes and a direct comparison with surface-code overhead at matched *p*_L.

**The broader point:** matching the decoder, the code and the physical layout to the hardware's noise can buy many orders of magnitude of reliability without adding qubits.

---

## Repository contents

```
NineLives-summary/
├── README.md
└── figures/
    ├── phase1_curves.png          Board Fig 9: p_L vs p, four designs
    ├── phase1_fw.png              Board Fig 10: failure fraction by error weight
    ├── expA_curves.png            Board Fig 11: five outer codes, per logical bit
    ├── expB_bursts.png            Board Fig 12: random-burst stress test
    ├── expB_realistic.png         Board Fig 13: realistic burst rates
    └── board/
        ├── fig04_building_the_code.png
        ├── fig05_birds_eye_pipeline.png
        ├── fig06_concatenated_code.png
        ├── fig08_methodology.png
        ├── fig14_recommended_design.png
        ├── fig15_shots_needed.png
        ├── fig_code_theory_circuit.png
        ├── table1_outer_codes.png
        ├── table2_single_bursts.png
        └── table2b_12qubit_bursts.png
```

Every figure and table here was generated by code from the project's result files.

**Code availability:** the source code, tests and raw result files (CSV/JSON) are in a private repository during the competition season. They are available to judges and reviewers on request.

---

## Relation to the summer project

NineLives builds on a summer 2026 reimplementation of the Tornado code by team Quantum LeBronics at the MIT Beaver Works Summer Institute (Quantum Software course). That project rebuilt the RS [21, 9, 6] code, the lookup and two-stage decoders, and a Stim circuit, and reproduced the paper's Table 1 and *p*⁶ scaling. My summer part was the GF(8) field engine and the Reed–Solomon construction.

Everything else in this repository is new, independent work:

- the exact ML decoder;
- the Golay, Hamming, BCH and GF(16) RS outer codes and the symbol decoder;
- exact counting and subset sampling;
- all burst experiments;
- the 158-test suite;
- the analysis and figures.

---

## Acknowledgments

- Summer baseline team (MIT BWSI Quantum Software 2026): Sarah Kate Hancock (Tornado architecture, Monte Carlo), Philip Xiong (RS encoder circuit), William Li (decoders).
- Instructor: Saavan Shah. Mentor: Melvin Lin.
- Ho et al., for the Tornado construction this project extends.

---

## References

1. Ho, C.-Y., Wang, D., Shi, S., Luo, J., & Ng, H. (2026). Biased-noise quantum Reed–Solomon codes and a Tornado concatenation for cat qubits. *arXiv:2607.13105*. https://arxiv.org/abs/2607.13105
2. Guillaud, J., & Mirrahimi, M. (2019). Repetition cat qubits for fault-tolerant quantum computation. *Physical Review X, 9*, 041053.
3. Mirrahimi, M., et al. (2014). Dynamically protected cat-qubits: a new paradigm for universal quantum computation. *New Journal of Physics, 16*, 045014.
4. Putterman, H., et al. (2025). Hardware-efficient quantum error correction via concatenated bosonic qubits. *Nature, 638*, 927–934.
5. McEwen, M., et al. (2022). Resolving catastrophic error bursts from cosmic rays in large arrays of superconducting qubits. *Nature Physics, 18*, 107–111.
6. Reed, I. S., & Solomon, G. (1960). Polynomial codes over certain finite fields. *Journal of the SIAM, 8*(2), 300–304.
7. Golay, M. J. E. (1949). Notes on digital coding. *Proceedings of the IRE, 37*, 657.
8. MacWilliams, F. J., & Sloane, N. J. A. (1977). *The Theory of Error-Correcting Codes.* North-Holland.
9. Poulin, D. (2006). Optimal and efficient decoding of concatenated quantum block codes. *Physical Review A, 74*, 052333.
10. Wilson, E. B. (1927). Probable inference, the law of succession, and statistical inference. *Journal of the American Statistical Association, 22*, 209–212.
11. Gidney, C. (2021). Stim: a fast stabilizer circuit simulator. *Quantum, 5*, 497.

The board and research binder contain the full list of 23 references.

---

© 2026 Adhiti Murthy. All rights reserved. Figures may be viewed and linked for judging and educational purposes.
