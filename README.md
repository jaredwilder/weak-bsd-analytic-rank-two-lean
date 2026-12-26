# Weak Birch and Swinnerton-Dyer in Lean 4: 21 elliptic curves, six of them at rank two

**Jared Wilder**

An elliptic curve has a rank, which measures how many independent rational points it has, and an L-function, which is built by counting its points modulo each prime. The weak Birch and Swinnerton-Dyer conjecture says the L-function vanishes at s = 1 to exactly the order of the rank. This repository proves that statement for 21 specific curves, checked by the Lean 4 kernel.

Six of the curves have rank two. The theorems of Gross–Zagier and Kolyvagin settle the question when the L-function vanishes to order zero or one. Those theorems do not reach order two, so each rank-two proof here computes its own exact certificate.

The statement proved is `WeakBSD` from Google DeepMind's [formal-conjectures](https://github.com/google-deepmind/formal-conjectures). Each curve theorem has no hypotheses and depends only on Lean's three standard axioms: `propext`, `Classical.choice` and `Quot.sound`.

The [curve register](docs/CURVE_RECEIPTS.md) links every curve to its proof and to the saved Lean output for it.

**The full program is in [weak-bsd-analytic-rank-two](https://github.com/jaredwilder/weak-bsd-analytic-rank-two).** It holds these 21 curve theorems and the work on the strong conjecture: for every elliptic curve over ℚ, the Lean kernel proves that the strong Birch and Swinnerton-Dyer conjecture is equivalent to the arithmetic of one rational number, and the whole theorem compiles in one Lean file whose single open goal is the formula itself.

## The whole program: the ideas, at their real size

**The main repository builds the modern programme for the Birch and Swinnerton-Dyer conjecture inside the Lean kernel**, around Google DeepMind's word-for-word statement of strong BSD over $\mathbb Q$: the modular-symbol side, the Selmer and Iwasawa side and the $p$-adic $L$-function side, with the deductions that join them.

1. **Strong BSD localizes.** For every $E/\mathbb Q$, strong BSD holds exactly when $L^{(r)}(E,1)/r!=t\,\Omega_E\,\mathrm{Reg}(E)$ for a rational $t$ with the BSD ratio's $p$-adic valuation at finitely many primes (`fullBSD_iff_core_bad`, no hypotheses). The conjecture splits into one global rationality statement plus one local statement per prime.
2. **$L(E,1)/\Omega_E$ is rational for every elliptic curve over $\mathbb Q$.** `LC_rank0_value_den_all`, standard axioms: $L(E,1)=t\,\Omega_E$ with $t\in\mathbb Q$, and the denominator of $t$ divides $D\,(a_p-p-1)$ for every prime $p\equiv1\pmod N$. This is the Manin–Drinfeld / Eichler–Shimura theorem, the rank-0 half of BSD rationality, in one theorem for every curve. It was built twice, independently: through the modular lattice inside the curve's own lattice ([LC67a](https://github.com/jaredwilder/weak-bsd-analytic-rank-two/blob/main/solve/strongbsd/fullbsd-20261221/record-20261226/LC67a_fullBSD_Q.lean)), and through the real locus of $\wp$ (`S_symbol_rational`, [SOLVE7_36](https://github.com/jaredwilder/weak-bsd-analytic-rank-two/blob/main/solve/strongbsd/fullbsd-20261221/record-20261226/SOLVE7_36_fullBSD_Q.lean)).
3. **The analytic side of BSD is one modular form's moments.** At every rank $r$, $\frac{\sqrt N}{2\pi}L^{(r)}(E,1)=M_r=\int_0^\infty(\log x)^r f(ix/\sqrt N)\,dx$ (`LC_L_leading_integral`). The rank is the first $n$ with $M_n\ne0$ (`LC_rank_eq_first_moment`), and the root number is $(-1)^{\mathrm{rank}}$ (`LC_parity_of_rank`).
4. **The rank-two certificates of 2–3 December are the same idea, earlier.** E34's `certified_second_moment` ($\int_1^\infty(\log t)^2 f\ge 6821/100$) is the same integral as $M_2$ of `LC_L_leading_integral`, folded by the Fricke involution. The six analytic-rank-two curves are the general moment theory worked by hand, three weeks before it was written in general.
5. **The algebraic side of BSD, unconditional.** The descent sequence $0\to E(K)/nE(K)\to\mathrm{Sel}^{(n)}\to\text{Ш}[n]\to0$ with no hypothesis, Mazur's control theorem over any $\mathbb Z_p$-extension, and Mazur's Euler-characteristic formula for torsion $\Lambda$-modules (`mazur_euler`, SEL1–SEL14).
6. **The $p$-part of BSD from the Iwasawa main conjecture.** The curve's Mazur–Tate–Teitelbaum measure is a distribution with trivial-character value $(1-1/\alpha)^2\{0,i\infty\}_f$ (I150b). End to end (`end_to_end_p_part`, I149), Kato's and Skinner–Urban's divisibilities with Greenberg's condition give the exact $p$-part identity. The seams still named as hypotheses: the Mazur–Tate elements lie in $\Lambda$, the period normalization $\Omega_f^+$ against $\Omega_E$, and the points defect in the control map.
7. **Where all known mathematics stops, isolated exactly.** The whole proof owes four named statements (OM216a): rank-1 rationality (Gross–Zagier–Kolyvagin), the two $p$-part statements (Kato, Skinner–Urban), and rationality at rank $\ge2$. OpenAI's October 2026 preprint claims the exact formula at Selmer corank $\le1$. Rank $\ge2$ is where human mathematics and OpenAI both stop, and the six rank-two curves sit on that line.
8. **A specification science for famous conjectures.** `fc_modularity_false` proves the pinned FormalConjectures modularity statement false for every elliptic curve over $\mathbb Q$. The same discipline refuted about a dozen false, vacuous or circular statements inside this program before any could count.
9. **The congruent number problem.** With `LC_parity_of_rank` on OpenAI's weak BSD, "every squarefree $n\equiv5,6,7\pmod 8$ is a congruent number" (Stephens 1975, conditional on BSD until now) is one root-number lemma from a kernel proof. The campaign is live ([WP](https://github.com/jaredwilder/weak-bsd-analytic-rank-two/blob/main/solve/strongbsd/fullbsd-20261221/wilder/WP-bsd-congruent-567.md)). Its first theorems are kernel-checked on standard axioms with no hypotheses: for every $n>0$, **any rational point of infinite order on $y^2=x^3-n^2x$ gives a rational right triangle of area $n$** (`bsd-congruent-567-point`, through `-nontors` and `-bridge`). So the close is now exactly one fact: $y^2=x^3-n^2x$ has positive rank, which is what the parity theorem delivers once the root number is pinned. PARI confirms root number $-1$ exactly on $n\equiv5,6,7\pmod8$ for every squarefree $n<2000$.

**What is imported, what is built, what is assumed.** Imported from openai/math: modularity, weak BSD (analytic order = rank), finiteness of Sha, the $L$-function and its completion, modular symbols. Built here on the standard axioms: ideas 1–6 and 8 (except the hypotheses named in 6), the 21 curve theorems, heights and the regulator, compactness of $E(\mathbb Q_p)$ and finiteness of Tamagawa numbers. Assumed as named hypotheses: Gross–Zagier–Kolyvagin, and the Kato and Skinner–Urban divisibilities. Open: rationality at rank $\ge2$.

Every statement above links to its Lean file in [the main repository](https://github.com/jaredwilder/weak-bsd-analytic-rank-two).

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
