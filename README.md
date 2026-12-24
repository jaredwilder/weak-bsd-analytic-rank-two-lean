# Weak Birch and Swinnerton-Dyer in Lean 4: 21 elliptic curves, six of them at rank two

**Jared Wilder**

An elliptic curve has a rank, which measures how many independent rational points it has, and an L-function, which is built by counting its points modulo each prime. The weak Birch and Swinnerton-Dyer conjecture says the L-function vanishes at s = 1 to exactly the order of the rank. This repository proves that statement for 21 specific curves, checked by the Lean 4 kernel.

Six of the curves have rank two. The theorems of Gross–Zagier and Kolyvagin settle the question when the L-function vanishes to order zero or one. Those theorems do not reach order two, so each rank-two proof here computes its own exact certificate.

The statement proved is `WeakBSD` from Google DeepMind's [formal-conjectures](https://github.com/google-deepmind/formal-conjectures). Each curve theorem has no hypotheses and depends only on Lean's three standard axioms: `propext`, `Classical.choice` and `Quot.sound`.

The [curve register](docs/CURVE_RECEIPTS.md) links every curve to its proof and to the saved Lean output for it.

**The full program is in [weak-bsd-analytic-rank-two](https://github.com/jaredwilder/weak-bsd-analytic-rank-two).** It holds these 21 curve theorems and the work on the strong conjecture: for every elliptic curve over ℚ, the Lean kernel proves that the strong Birch and Swinnerton-Dyer conjecture is equivalent to the arithmetic of one rational number, and the whole theorem compiles in one Lean file whose single open goal is the formula itself.

## The 21 curves

### Rank two

| Curve | Theorem | Proof |
|---|---|---|
| y² = x³ − 1156x (n = 34) | `E34Cert.actual_E34_weakBSD` | [E34FullClose.lean](evidence/bsd-e34-full-close-20261203/E34FullClose.lean) |
| y² = x³ − 1681x (n = 41) | `E41_weakBSD_final` | [E41Final6.lean](oracle/evidence/lts-arena-20261128/weakbsd/solve/gapiso/E41Final6.lean) |
| y² = x³ − 18769x (n = 137) | `E137_weakBSD_final` | [E137Final_c.lean](oracle/evidence/lts-arena-20261128/weakbsd/solve/gapiso/e137final/E137Final_c.lean) |
| y² = x³ − 66049x (n = 257) | `E257_weakBSD_final` | [E257Final.lean](solve/gapiso/rank2final/E257Final.lean) |
| y² = x³ − 97969x (n = 313) | `E313_weakBSD_final` | [E313Final.lean](solve/gapiso/rank2final/E313Final.lean) |
| y² = x³ − 124609x (n = 353) | `E353_weakBSD_final` | [E353Final.lean](solve/gapiso/rank2final/E353Final.lean) |

### Rank one

| Curve | Theorem | Proof |
|---|---|---|
| y² = x³ − 25x (n = 5) | `E5_weakBSD` | [E5_weakBSD_CLEAN.lean](oracle/evidence/lts-arena-20261128/weakbsd/race/E5_weakBSD_CLEAN.lean) |
| y² = x³ − 169x (n = 13) | `E13_weakBSD` | [e13close.lean](oracle/evidence/lts-arena-20261128/weakbsd/solve/e13close/e13close.lean) |
| y² = x³ − 841x and y² = x³ − 1369x (n = 29, 37) | `E29_weakBSD`, `E37_weakBSD` | [close2937.lean](oracle/evidence/lts-arena-20261128/weakbsd/solve/close2937/close2937.lean) |
| y² = x³ − 2809x and y² = x³ − 3721x (n = 53, 61) | `E53_weakBSD`, `E61_weakBSD` | [close5361.lean](oracle/evidence/lts-arena-20261128/weakbsd/solve/close5361/close5361.lean) |

### Rank zero

| Curve | Theorem | Proof |
|---|---|---|
| y² = x³ + 4x (32a1) | `W32_weakBSD` | [W32a1_weakBSD_CLEAN.lean](oracle/evidence/lts-arena-20261128/weakbsd/race/W32a1_weakBSD_CLEAN.lean) |
| y² = x³ − x (32a2) | `E32_weakBSD` | [s7t4_E32_weakBSD_CLEAN.lean](oracle/evidence/lts-arena-20261128/weakbsd/solve/s7t4_E32_weakBSD_CLEAN.lean) |
| y² = x³ − 11x − 14 (32a3) | `W33_weakBSD` | [W32a3_weakBSD_CLEAN.lean](oracle/evidence/lts-arena-20261128/weakbsd/race/W32a3_weakBSD_CLEAN.lean) |
| 32a4 | `W34_weakBSD` | [W32a4_weakBSD_CLEAN.lean](oracle/evidence/lts-arena-20261128/weakbsd/race/W32a4_weakBSD_CLEAN.lean) |
| All four curves of class 36a: y² = x³ + 1, x³ − 27, x³ − 15x + 22, x³ − 135x − 594 | `class36_weakBSD` | [class36_weakBSD_CLEAN.lean](oracle/evidence/lts-arena-20261128/weakbsd/solve/class36_weakBSD_CLEAN.lean) |
| y² = x³ − 9x (n = 3) | `E9_weakBSD_v4` | [e9g_full.lean](oracle/evidence/lts-arena-20261128/weakbsd/solve/e9g/e9g_full.lean) |

## How a rank-two proof works

1. **The L-function vanishes at s = 1.** An exact finite sum of twisted modular periods is shown to be zero.
2. **Its first derivative vanishes too.** This follows from the functional equation.
3. **Its second derivative does not vanish.** The kernel checks an exact lower bound on an integral. For n = 34 the bound is 6821/100, built from 300 coefficients and 21 integration panels.
4. **The rank is exactly two.** A separate descent argument proves this from the points on the curve.

The order of vanishing and the rank are then both two, which is the conjecture for that curve.

## Theorems you can build on

| Theorem | What it gives you | Source |
|---|---|---|
| `weakBSD_rank_of_descent` | Weak BSD for a curve of any rank, from its analytic order, full rational 2-torsion and a descent bound | [E41Frozen12.lean](oracle/evidence/lts-arena-20261128/weakbsd/solve/gapiso/E41Frozen12.lean) |
| `Rat_weakBSD_of_modularity1_rank` | Weak BSD for any elliptic curve over ℚ, from two stated inputs: modularity, and analytic order equal to rank | [FullProofS105.lean](solve/gapiso/whole/FullProofS105.lean) |
| `fc_modularity_false` | A proof that the `modularityConjecture` statement in the pinned formal-conjectures commit is false as written for every curve over ℚ. The theorem above uses a corrected version. | [FullProofS105.lean](solve/gapiso/whole/FullProofS105.lean) |

Fourteen research packages, with 203 modules, sit in [`evidence/`](evidence). They cover Euler factors and base change over ℚ(√−31), the discriminant −31 class field, arithmetic Frobenius, and maps built from eta quotients. The [research atlas](docs/RESEARCH_ATLAS.md) describes them all. The [CM31 global product](evidence/bsd-cm31-global-product-20261204) and [exact class field](evidence/bsd-cm31-exact-class-field-20261205) packages are good places to start.

## Checking the proofs

| Component | Version |
|---|---|
| Lean | 4.33.1 |
| Mathlib | `0df444a360eaa60ab8c11dca51a86af692955474` |
| formal-conjectures | `9097e2f90e66d2f6244209cb1c07f7120d17ec53` |

The easiest proofs to check first are `E5_weakBSD`, `E13_weakBSD`, `W32_weakBSD`, `W33_weakBSD`, `W34_weakBSD` and `class36_weakBSD`. Each is one file that imports only `FormalConjectures.Millennium.BSD`. The rank-two proofs import other modules from this program, which have to be compiled first. They were checked against those compiled modules, and a single from-scratch build of everything is still to be done.

To see what a theorem rests on, run `#print axioms` on it. The E5 and E13 files still contain some early drafts that end in `sorry`. The finished theorems `E5_weakBSD` and `E13_weakBSD` use none of them, and `#print axioms` shows this, because it follows every step a proof depends on.

Files sit at the paths they have in the working repository, 5,223 Lean files in all. They include earlier attempts and work in progress, so use the tables above to find the finished theorems.

## Where this stands

The rank-two proofs here date from 2 and 3 December 2026. On 19 December 2026, OpenAI released a [general proof with a Lean formalization](https://github.com/openai/math/blob/main/lean/docs/386.md) of the rank statement for every elliptic curve over ℚ. The proofs here are separate from it and work one curve at a time.

The strong form of the conjecture also predicts the leading coefficient, and it is open in general. This program's work on it is in the main repository, [weak-bsd-analytic-rank-two](https://github.com/jaredwilder/weak-bsd-analytic-rank-two):

- **Strong BSD over ℚ is equivalent to its arithmetic core.** Three theorems, with no hypotheses and Lean's three standard axioms, prove for every elliptic curve over ℚ that the strong conjecture holds exactly when the leading coefficient over the period and regulator is a rational number with the predicted valuation at finitely many primes.
- **The whole theorem from four named statements.** The kernel derives the full formula for every curve from four statements, three of them published or proved for many primes, with 0 errors.
- **The whole theorem in one file.** A single 4,242-line proof of the frozen statement has one kernel error, at the formula itself. Analytic continuation, order of vanishing equal to the rank, finiteness of Sha and every local fact are proved inside it.
- **For every elliptic curve over ℚ:** $L(E,1)$ equals the modular symbol of the curve's newform, with Hecke's integral, the Manin identity and Manin–Drinfeld integrality, all kernel-checked.

The folder [`solve/strongbsd/`](solve/strongbsd) here holds the earlier route of 10 to 12 December 2026. The next curves in the weak-BSD program are n = 457 and n = 761, where the rank is already proved to be exactly two.

## Credits

Jared Wilder directs the program. The proofs were written with AI agents (Claude and GPT models) and checked by Lean. The rank arguments use Michael Stoll's formal proof of the Mordell–Weil theorem, and the wider program draws on David Kurniadi Angdinata's work on elliptic divisibility sequences. Mathlib and formal-conjectures supply the foundations.

Contact: [github.com/jaredwilder](https://github.com/jaredwilder)
