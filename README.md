<a name="readme-en"></a>

# From Theta Periods to the Riemann Hypothesis

[<kbd>简体中文</kbd>](#readme-zh)

## How to contribute

- **AI4Math practitioners** can start with the [method in this README](#method) and the repository’s [AGENTS.md](AGENTS.md). Choose a step in the proof map and fill in a derivation or shorten its proof with a theorem from the literature. Update the paper and the map together, checking that the upstream conclusions still supply every input needed downstream.
- **Mathematicians** can start with the catalogue of twenty-two AI-proposed candidates, grouped by subject. Each entry states the mathematics, gives its proof evidence in one sentence, and explains what may be of independent interest in light of the literature. We invite specialists to identify a known result that covers a candidate or explain what they find new or interesting. Please open an issue with the candidate title and a precise reference or mathematical reason. [Candidate catalogue](#ai-proposed-candidates-for-new-mathematics) · [Open a GitHub issue](https://github.com/adjoint-functor/theta-periods-to-rh-reader/issues/new)

For a proof or map improvement, [open a GitHub issue](https://github.com/adjoint-functor/theta-periods-to-rh-reader/issues/new) and point to the relevant step in the proof map or passage in the paper.

## About the reading edition

Our two goals are to reconstruct and check Levent Alpöge’s announced argument for the classical Riemann hypothesis in ordinary mathematical language and to identify results, methods or connections that may be new relative to what mathematicians have already established and that have mathematical value or intrinsic interest. Alpöge formalized the original argument in Lean with Claude. The English integrated reader traces two routes from theta lifts to classical RH. The Dirichlet extension gives the Mellin sign-change argument under the corresponding window estimate for each primitive character.

**[Open the interactive proof map online](https://adjoint-functor.github.io/theta-periods-to-rh-reader/)** · **[Read the integrated edition online (824-page PDF)](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf)** · **[Download the offline reading edition with source (ZIP)](https://github.com/adjoint-functor/theta-periods-to-rh-reader/archive/refs/heads/main.zip)** · **[View the Hexagon record](https://hexagonmath.org/2611.01238)** · **[Download the v2 submission (335-page PDF)](https://github.com/adjoint-functor/theta-periods-to-rh-reader/releases/download/paper-v2026.11.30/rh-natural-language-proof.pdf)** · **[Download the v2 LaTeX source (ZIP)](https://github.com/adjoint-functor/theta-periods-to-rh-reader/releases/download/paper-v2026.11.30/rh-natural-language-proof-source.zip)** · [View the proof map source](https://github.com/adjoint-functor/theta-periods-to-rh-reader/blob/main/proof-map.html)

For offline reading, extract the ZIP and open `proof-map.html` in your browser with `reading-guide.pdf` in the same folder.

Jiewen Wang’s 335-page v2 submission has three parts. Part I describes proof reconstruction and candidate selection. Part II presents the twenty-two AI-proposed candidates. Part III gives the weighted proof of the classical Riemann hypothesis, which readers can check from the paper and the cited mathematical literature.

## Method

From our work on this and many other mathematical projects, we have drawn principles for organizing, simplifying and checking proofs. Jiewen Wang built the project’s multi-agent system, drawing on Danus for key mechanisms, including the directed acyclic graph (DAG) of proof dependencies.

The reconstruction draws only on pinned formal arguments, results from primary sources and independently checked derivations. We look for relevant results in the literature through Codex’s built-in search and Matlas, then verify their precise hypotheses and conclusions in the original sources. [Matlas](https://matlas.ai) · [Matlas paper by Ju et al.](https://arxiv.org/abs/2604.17484)

The DAG for each route tracks the actual dependencies of that proof at every level of detail. AI agents choose a step in the overview, refine it as needed and write its proof in the paper. Each substep records its precise inputs, conclusions and links to the paper. At each level the stated premises and upstream conclusions must jointly supply every downstream input. The objects, witnesses, data, normalizations and order of quantifiers must agree. The substeps must recover the parent conclusion on the same data under the original hypotheses. When a mathematical dependency changes, we revise the paper and graph together and check the implications at every affected level.

The six principles apply when revising mathematical arguments already written in a natural-language proof.

**Comparing arguments and results**

1. **Reuse equivalent arguments**

   We compare deductions across sections of the same manuscript and across routes at several levels of the proof graph. Putting statements and calculations in common notation lets us check which objects and hypotheses agree. When the same deduction recurs, we refer to its earlier proof.

2. **Use established results**

   We use an established result in place of a new proof when the objects satisfy its hypotheses, the normalizations agree and its conclusion supplies the required input. We cite the precise result at its point of use and give the short specialization or deduction where needed.

3. **Extract common lemmas**

   Steps with incomparable overall statements can still share a deduction. We formulate the shared deduction with its common hypotheses and prove it once as a lemma. At each use we give the specialization and check the required witnesses, quantifier order and bounds on constants.

**Estimates, cases and realizations**

4. **Estimate the quantity needed**

   The quantity used downstream and the precision required there determine the strength of the bound. A bound on the combined contribution can replace separate estimates at that use if it is uniform over the required range of parameters, preserves the necessary sign information and leaves enough margin for any strict inequality needed later. Other uses of the separate estimates still need to be justified.

5. **Limit the scope of case distinctions**

   Each additional hypothesis is confined to the deductions that need it. The cases can share the proof up to the first inference that depends on a case-specific hypothesis. They can share the subsequent argument as soon as every branch supplies the same sufficient statement on the data and witnesses required downstream, even if their full conclusions differ.

6. **Preserve the structure used later**

   We compare and choose descriptions of the same object according to the structure the later argument needs to retain. A justified direct map or identification can replace intermediate conversions if it preserves all the data needed at the affected uses. Any other use of an intermediate object must still be accounted for.

We revise the prose alongside the proof so readers can see what justifies each deduction.

The S/W principle applies both when reconstructing a formal proof in natural language and when revising an existing natural-language argument. Proved optional strengthenings appear in the relevant thematic sections.

For a formal claim, we identify the statement, proof and application at the relevant revision. The Lean rewrite by Luke Sernau and collaborators at `72fead1` is the formal source for the weighted route. We aim to make the argument checkable from the exposition and its primary mathematical references alone. [Pinned weighted argument](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Main.lean)

Alpöge’s announcement and Sahibzada Allahyar’s public reconstruction guided the initial reading. The earlier route identifies the exact inputs it uses from the original pinned Lean release. [Alpöge’s announcement](https://alpo.ge/remark.pdf) · [Allahyar’s public reconstruction](https://github.com/sahibzada-allahyar/math/blob/rh-exposition-2026-11-20-r2/preprint/alpoge-riemann/reconstruction.pdf) · [Original pinned Lean source](https://github.com/TomasOrtega/RH/tree/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean)

A result can merit a separate entry if it introduces a substantive idea, establishes a new connection or extends the range of a uniform estimate, even when its proof is short. Routine calculations, restatements and immediate corollaries belong at their point of use.

An independent subagent checks each new or revised proof. Usually, one independent Astra subagent works backward from the RH conclusion to identify the required inputs, prune unused dependencies, simplify the proof and check the inferences. A separate Astra reviewer assesses each proposed candidate against earlier mathematics in a fresh context without project memory or prior verdicts.

### The S/W principle

In reconstruction, $`S`$ is a stronger claim attributed to the formal source, and we check what the source proof actually establishes. In revision, $`S`$ is a stronger claim used in the current draft. In either setting, a proposed weaker statement $`W`$ can replace $`S`$ if it has a proof independent of $`S`$ and supplies every input needed at that step on the same data. We also trace any other uses of $`S`$.

1. **Establish what the source proves.**
2. **Check sufficiency and independent proof.**
3. **Use $`W`$ on the verified route.**
4. **Record unfinished proofs and review candidacy.**
5. **Withdraw an unsupported or refuted $`S`$.** Record whether the attribution is mistaken, the hypotheses are too broad or a counterexample satisfies them. Use an independently proved $`W`$ where it supplies every required input, and recheck the other uses of $`S`$.
6. **Recheck the enclosing step if both routes fail.** Mark the missing input and the conclusions it affects. At the next coarser level, check what the child steps jointly supply.

## Reading the proof map

Part I of the 824-page integrated reader gives the weighted square-scale argument. Once the auxiliary prime for the chosen precision has been fixed, the arithmetic estimate applies at every sufficiently large integer square. Part II retains six sections on the earlier zeta window argument. Part III groups twenty-two AI-proposed candidates by subject.

The map opens on **Weighted square-scale route**. Select **Earlier window route** to switch routes. Select a step to see its inputs and conclusions, use **+** to expand it, and choose **Periods, trace and rank** to expand those estimates together. **Article** opens the relevant passage, and **Known results** lists the earlier theorems used there. The **weighted proof map** link on the first page of the PDF returns to the weighted route. [Weighted route](https://adjoint-functor.github.io/theta-periods-to-rh-reader/proof-map.html#weighted) · [Earlier window route](https://adjoint-functor.github.io/theta-periods-to-rh-reader/proof-map.html#window)

## Progress to date

### 22 November 2026 · Initial edition

We began by organizing the argument into a proof map that readers can expand step by step. At the levels shown in the map, we checked whether upstream conclusions and stated premises supply all the inputs needed downstream on the same data, with compatible normalizations and the required order of quantifiers. We then worked to fill in the arguments surrounding the candidates, giving direct derivations and citing the precise results from the primary literature wherever they apply. For example, Section 2 computes the auxiliary theta lift on the arithmetic columns, expressing each image in the prescribed basis of cusp forms. The resulting 448-page edition groups nineteen AI-proposed candidates by mathematical topic. [First public edition (v2026.11.22)](https://github.com/adjoint-functor/theta-periods-to-rh-reader/tree/v2026.11.22)

### 25 November 2026 · Revised edition

The 485-page revision addresses DavetheSlayer’s questions about the window argument and zero exclusion, draws on josephuniverse01-create’s coefficient-field and local-index arguments and foocker’s elementary-divisor comparison for the integral ramified kernel, and uses 仿射变换’s AI-assisted assessment of all nineteen candidates to check their scope. [Issue #1](https://github.com/adjoint-functor/theta-periods-to-rh-reader/issues/1) · [PR #2](https://github.com/adjoint-functor/theta-periods-to-rh-reader/pull/2) · [PR #3](https://github.com/adjoint-functor/theta-periods-to-rh-reader/pull/3)

The revision identifies both auxiliary section systems and the undivided ramified period lattice on one selected family. Under the S/W principle, the required lower slope bound follows directly from a quotient-lattice estimate. Fourier inversion uses the signed mean and the sampling estimates on the same translates at each real scale of the interval. These derivations simplify the proof of classical RH in the reading edition and narrow the remaining gaps in the natural-language proof. The paper marks the inputs that still come from the pinned Lean proof. [The two section systems](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=proof.section-run-family-identification) · [Lower slope bound](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=proof.ramified-kernel-lower-mean) · [Signed mean](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=proof.classical-signed-mean)

### 26–27 November 2026 · The weighted prime-power argument

On 26 November we adopted the Lean revision of Alpöge’s argument by Luke Sernau and collaborators. On 27 November we completed the natural-language reconstruction of its weighted route. After fixing the precision and choosing an auxiliary quadratic character for the zero test, the argument needs an arithmetic estimate at just one square in each covering interval. At that square, the period and relative trace estimates enter a volume comparison on the same rows, giving a one-sided bound for the remainder in a weighted prime-power sum. Maximality and interpolation extend the estimates to all sufficiently large real scales, giving the bound used to exclude nontrivial zeta zeros off the critical line. [Formal source](https://github.com/lsernau/grh-lean/tree/72fead102f663d5c7a407964a13dc0cf9d977207)

The argument formed Part I of the 825-page integrated reader published at the time. Readers can check its derivations from the text and the cited primary literature. The Lean references identify their formal sources. Independent AI readers reviewed the key deductions, and we checked at each level of the map that the upstream conclusions and stated premises together supply every downstream input. Part II retains the earlier window argument. Both routes can be explored in the same map. The originality and mathematical significance of the nineteen AI-proposed candidates in Part III still await assessment by human specialists. [Nineteen-candidate catalogue in the published edition](https://github.com/adjoint-functor/theta-periods-to-rh-reader/blob/a339c36d4a3b663f7c617dff385816b5a385e007/README.md#ai-proposed-candidates-for-new-mathematics) · [825-page edition and source](https://github.com/adjoint-functor/theta-periods-to-rh-reader/tree/a339c36d4a3b663f7c617dff385816b5a385e007)

### 28 November 2026 · Standalone English paper

We prepared the weighted argument as a standalone English paper. Part I describes how a multi-agent AI system starts with the high-level proof dependency graph, writes out proofs at successive levels of detail, and checks that upstream conclusions supply every premise required at each step. Part II gives a self-contained natural-language proof of the classical Riemann hypothesis along the weighted route. Readers can check every step from the paper and the cited mathematical literature without consulting Lean code.

The 347-page paper by Jiewen Wang is publicly available on Hexagon as version 1 of the preprint. [*From Lean to a Natural-Language Proof of the Riemann Hypothesis: A Multi-Agent AI Approach Using a Proof Dependency Graph* (Hexagon 2611.01238v1)](https://hexagonmath.org/2611.01238v1) · [v1 paper (347-page PDF)](https://github.com/adjoint-functor/theta-periods-to-rh-reader/releases/download/paper-v2026.11.28/rh-natural-language-proof.pdf) · [v1 LaTeX source (ZIP)](https://github.com/adjoint-functor/theta-periods-to-rh-reader/releases/download/paper-v2026.11.28/rh-natural-language-proof-source.zip)

### 29–30 November 2026 · The natural-language proof and candidate catalogue

We simplified the natural-language proof of the weighted route, clarified the exposition and updated the proof map where dependencies changed. Jiewen Wang submitted a 335-page, three-part revision to Hexagon as v2. Part III of the new 824-page integrated reader and Part II of that revision both group 22 AI-proposed candidates by subject. Each entry states the mathematics, gives the proof evidence in one sentence and explains its possible mathematical value or intrinsic interest in light of the literature. The candidates await specialist assessment.

### 30 November 2026 · The target premise and passage links for the Dirichlet extension

The Dirichlet extension now specifies that a character modulo any integer needs the window estimate for its inducing primitive character. The common Mellin calculation counts zeros of that primitive character and its conjugate with positive weights, supplying the two exclusions used in reflection. The window proof map links to the target premise and its zero-exclusion argument. An independent AI reader checked the deduction and the linked hypotheses. [Target window and weights](reading-guide.pdf#nameddest=proof.dirichlet-target-window) · [Zero exclusion and change of conductor](reading-guide.pdf#nameddest=proof.dirichlet-single-window-exclusion)

## AI-proposed candidates for new mathematics

The twenty-two AI-proposed candidates are grouped by subject. Each entry identifies a result, method or phenomenon worth comparing with earlier work. Several comparisons draw on 仿射变换’s AI-assisted assessment of the original nineteen. Novelty and mathematical significance await specialist review. [Community contributions](https://github.com/adjoint-functor/theta-periods-to-rh-reader/pull/4)

The evidence identifies what the pinned Lean version and the written argument each establish. The reader links open the corresponding entries in Part III of the integrated reader.

### Selmer groups and torsion specialization

#### One integer bounding finite Tate-twisted cocycles

**Statement.** Fix $`t\ge1`$ and a CM field $`E\subseteq\mathbf Q(\mu_N)`$ containing $`i`$, with $`E/E^+`$ unramified at finite places. One positive integer $`X`$ bounds normalized lengths by $`v_\ell(X)`$ for every prime $`\ell`$, depth $`\nu`$, index $`0\le e\lt t`$ and finite coefficient extension $`O/\mathbf Z_\ell`$. The cocycles in $`(O/\ell^\nu O)(-e)`$ are unramified away from $`\ell`$. At $`e=0`$ they vanish on inertia above $`\ell`$. At $`e\gt0`$ they are odd under complex conjugation of the argument and vanish on local cyclotomic kernels above $`\ell`$. With $`n=[E:\mathbf Q]`$, the size is bounded by $`\log X\ll n^2\log(2N)+nt^2\log(2ntN)`$.

**Evidence.** Lean proves a bound with the required roots of unity in the coefficients, and the reader proves the stated estimate including at $`2`$. [Reader](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.21) · [Lean](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/OddSha/OddShaBound.lean#L63-L134)

**Mathematical interest.** Lim’s fine Selmer description and the critical-value formulas of Huber–Kings and Kolster give bounds for the classes. For $`e\gt0`$ and positive depth over $`\mathbf Z_2`$, the map to divisible-coefficient cohomology has a kernel of order two, adding one unit of length. [Literature](https://arxiv.org/pdf/2101.06695v2#page=8)

#### Uniform higher fine Selmer bounds on arithmetic windows

**Statement.** Fix the precision and dyadic profile. For each primitive Dirichlet character and admissible prime pair there is a window $`[W,W^2]`$. At every real $`y`$ in it, sum the fine Selmer lengths on the corresponding CM field over Tate twists $`(-r)`$, $`1\le r\lt\lfloor y^{401}\rfloor`$, and over any finite prime set with weights $`\log\ell`$. The weighted sum is at most $`\exp(y^\varepsilon/2)`$.

**Evidence.** Lean proves the full window bound, and the reader’s conductor-one estimate on $`[U,U^{3/2}]`$ at cutoff $`\lfloor y^{400}\rfloor`$ combines its dyadic and odd-primary component estimates with Lean’s bound for the remaining odd plus sum. [Reader](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.01) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AutomorphicArithmetic/CharacterBoxes/MainConclusion.lean#L7-L11)

**Mathematical interest.** Lim’s Proposition 5.1 gives wild-kernel asymptotics at a fixed prime and twist in one tower. The window bound gives one estimate as primes, twists and fields vary together. [Literature](https://arxiv.org/pdf/2101.06695v2#page=20)

#### Simultaneous finite-level torsion specialization

**Statement.** Fix a prime $`\ell`$, integers $`q,m,L\ge0`$ and $`a\ge1`$, tolerance $`\delta\gt0`$, and finitely many $`B_i\ge0`$. Choose any sufficiently large $`N`$ in terms of these parameters. Over the valuation ring of $`\overline{\mathbf Q}_\ell`$, take $`F_{i,j}`$ in at most $`q`$ variables with $`1\le j\le m`$, and monic univariate $`D_b`$ of total degree at most $`L`$. Suppose each $`F_{i,j}`$ has a witness $`u_{i,j}`$ with $`v_\ell(F_{i,j}(u_{i,j}))\le B_i`$ and coordinatewise $`v_\ell(u_{i,j,v}-1)\ge1/a`$. One tuple $`\zeta`$ then satisfies $`\zeta_v^{\ell^N}=1`$ and $`\sum_bv_\ell(D_b(\zeta_v))\le\delta`$ at every coordinate, and $`v_\ell(F_{i,j}(\zeta^j))\le B_i+\delta`$ for all $`i,j`$, including $`j`$ divisible by $`\ell`$.

**Evidence.** Lean proves specialization over a coefficient ring large enough for the chosen level, and the reader gives a direct bound. [Reader](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.20) · [Lean](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/RootsOfUnityPoints.lean#L66-L105)

**Mathematical interest.** Fresnel and de Mathan’s character expansions imply existence, and Berger bounds distances within primitive torsion layers. Once the auxiliary degree bound and the other parameters are fixed, the cutoff allows test polynomials of arbitrary degree. [Literature](https://www.numdam.org/article/AST_1975__24-25__139_0.pdf#page=11)

#### Simultaneous Selmer bounds for tame anticyclotomic twists

**Statement.** Fix the prescribed finite list of polarized odd-rank lattices. A single tamely ramified anticyclotomic character of $`\ell`$-power order, trivial at all decomposition groups above $`\ell`$, makes the sum of the positive excesses of the normalized Selmer lengths over $`\nu_\ell`$ and the tame inertia cost arbitrarily small for every primitive power.

**Evidence.** Lean proves the bound, supplying the dyadic dual class with its nonzero pairing and the bounded-degree, low-valuation determinant coefficients used in the reader’s specialization. [Reader](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.05) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/TwistAllPowersOfGaloisCohomologyClassField.lean#L20-L30)

**Mathematical interest.** Mazur–Rubin’s Proposition 9.17 lowers residual relative Selmer lengths for an abelian variety in cyclic extensions. The bound here controls full discrete groups. The ray relation $`(1+X)^{\ell^M}-1`$ has leading coefficient $`1`$ in degree $`\ell^M`$ growing with $`M`$, and vanishes at all $`X=\zeta-1`$ with $`\zeta^{\ell^M}=1`$. This explains the degree condition on the low-valuation coefficient. [Literature](https://arxiv.org/pdf/1503.04642v3#page=23)

### Crystalline extensions and integral lifting

#### A crystalline lattice quotient test for the finite condition

**Statement.** Let $`K/\mathbf Q_\ell`$ be unramified with $`\ell\ge5`$, and take coefficients containing every conjugate of $`K(\mu_\ell)`$. Fix a crystalline lattice and consecutive cyclotomic twists $`\chi_c`$ of a crystalline character under the stated separation and residue conditions. For a finite coefficient module with trivial Galois action, the crystalline lattice quotient test with prescribed labelled jumps and residual characteristic polynomials gives the integral finite image. For lattices in $`\chi_c`$ it gives zero when $`c\ge2`$ and the unramified subgroup when $`c=1`$.

**Evidence.** Lean and the reader’s Wach argument both prove the three equalities for these finite coefficient modules. [Reader](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.03) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/BlochKatoTopOfLocalTateDualityEulerChar.lean#L25-L42)

**Mathematical interest.** Atobe et al. choose endpoint lifts for short crystalline subquotient extensions over the residue field (Lemma 7.6). At fixed characters and common qualifying type, the quotient test identifies the finite images of congruent lattices at that precision, including some profiles outside the Fontaine–Laffaille range. [Literature](https://arxiv.org/pdf/2306.07582v4#page=25)

#### Integral lifting with separated signed Hodge jumps

**Statement.** Take a crystalline lattice surjection over unramified $`K/\mathbf Q_\ell`$ with $`\ell\ge11`$ and a coefficient field splitting $`K`$. Labels with comparably large signed jump intervals occur singly or in pairs at distance at most $`j`$, with at least $`j`$ small labels between groups in cyclic order and $`1\le j\lt[K:\mathbf Q_\ell]`$. Under the prescribed size separation, the normalized length bound for the cokernel on integral $`H_f^1`$ has a term proportional to $`H/(\ell-1)^{j+1}`$.

**Evidence.** Lean and the reader’s Wach-coordinate argument both give the full bound for all allowed multiplicities. [Reader](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.02) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/TheoremECorollaryAClosingAllData.lean#L17-L31)

**Mathematical interest.** Zhu’s Theorem B classifies lattices below an average-width threshold. The lifting bound reaches some profiles beyond it, and the term linear in $`H`$ can change with cyclic order even at the same multiset of widths. [Literature](https://arxiv.org/pdf/0807.1078v3#page=3)

#### Integral lifting for tame inertial types

**Statement.** For a surjection of potentially crystalline lattices over $`\mathbf Q_p`$, assume both tame inertia types draw their characters from one Frobenius-stable set of size at most $`N`$ containing the trivial character. Assume all filtration jumps lie in one set of at most $`N+1`$ values in $`[-\eta,H]`$ containing zero. Let $`q`$ be the largest Frobenius period of a character ratio. If $`N\ge2`$, $`1\le\eta\lt H`$ and $`p\gt40(HN^2+N^3)`$, then $`p^{7(Nq+\eta(N+q))}`$ annihilates the cokernel on integral $`H_f^1`$.

**Evidence.** Lean and the reader’s lifting argument both give the stated exponent over the original coefficients. [Reader](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.04) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/LiftSurjectionGoodCrystallineLattices.lean#L27-L43)

**Mathematical interest.** Čoupek–Gazaki–Marmora’s Proposition 3.4 shows that some power of $`(p,u)`$ kills the module cokernel. For $`\{1,\omega\}`$ with $`\omega`$ of order $`p-1`$, the cohomological bound uses $`q=1`$ since Frobenius fixes every ratio. Every tame base-field extension that trivializes this inertia action has ramification index divisible by $`p-1`$. [Literature](https://arxiv.org/pdf/2603.26035v3#page=24)

### Theta lifts and period tests

#### Galois transport of one-sided split residue tests in a rank-one theta lift

**Statement.** Let $`\sigma`$ fix the specified imaginary quadratic field $`K`$, with $`c`$ complex conjugation. Put the modulus on one side of each chosen split pair and take the vacuum elsewhere. Multiply each residue-matrix indicator by the vacuum. Transport sends the resulting test to its central translate times a vacuum scalar. For the prescribed standard column of the untwisted $`U(1)\to U(n)`$ lift $`F_1`$, with even $`n\ge4`$, the full source torus class sum absorbs the translations. Both $`\sigma`$ and $`c\sigma c`$ give the same ordinary lift $`Y`$ and the same unitary target character. The target factors cancel in the mixed pairing, giving $`|\sigma(\|F_1\|^2)|=C\|Y\|^2`$, with explicit $`C\gt0`$.

**Evidence.** Lean proves the local transport and mixed identity, and the reader proves both directly and computes the normalization. [Reader](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.22) · [Lean](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/OneLift/HeckeValues/AlgebraicPartSize.lean#L212-L277)

**Mathematical interest.** Harris’s corrected Theorem E.2.1 transports the finite Schwartz test, splitting characters and finite additive character. Bengoechea’s Proposition 4.1 treats scalar CM values. The Fourier coefficients and the dual translations of the one-sided split test undergo the same permutation. [Literature](https://webusers.imj-prg.fr/~michael.harris/periodrelations.pdf#page=5)

#### Complementary-frame transfer at a split place

**Statement.** At a prescribed split finite place, take any admissible test supported on the integral lattice at depth $`e`$. Let the determinant ratio $`\nu=\alpha/\beta`$ be unitary and ramified, with conductor exponent at most $`e`$. Transfer to the opposite path of the theta-grid square preserves integral support and depth, gives the prescribed level and character actions, and matches the complementary zeta sections in the stated Haar measures.

**Evidence.** Lean proves the local section identity and the level and character actions, and the reader gives the local proof of the transfer. [Reader](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.07) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/PrimitiveFrameDatumZetaIntegralEqSmaller.lean#L143)

**Mathematical interest.** Kudla and Rallis realize a prescribed standard section by a rectangular zeta integral with primitive-frame support and volume one on the integral row group in (5.3), p. 29, and Lemma 5.4(i), pp. 35–36. Eischen, Harris, Li and Skinner construct a split doubling section by partial Fourier transform in §4.3.1, (55)–(58), and describe its support and character actions in Lemma 4.3.2. Here one transfer matches sections of complementary ranks at the same depth with the prescribed determinant characters for every admissible starting test. [Literature](https://doi.org/10.1515/crll.1988.387.1)

#### Simultaneous comparison of theta and Bessel periods

**Statement.** At a selected translate with bottom rank difference $`2r_S+1`$, all prescribed lift words use the same finite central placement and conjugate-linear row isometry. Each word uses one unitary column map and one nonzero scalar for every allowed twisting tuple on the ramified columns and projected top rows. A positive integer power of each relative factor is rational and supported at the tuple’s twisting primes. On these tests the factors are roots of unity.

**Evidence.** Lean proves the identity on coefficient-field tests, and the reader extends it by bilinearity and proves the root-of-unity conclusion. [Reader](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.06) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/ThirdPlaceSeries/MiStar2AtRealisation.lean#L84)

**Mathematical interest.** Beuzart-Plessis and Chaudouard’s Theorem 1.3.6.1 gives normalized squared periods for factorizable vectors in a fixed tempered cuspidal representation with discrete Hermitian weak base change. The identities for the prescribed twists share one row dual over the coefficient field, and every relative factor has valuation zero at each finite place. [Literature](https://arxiv.org/pdf/2302.12331#page=9)

#### Period detection at the prescribed principal level

**Statement.** Above a common threshold, fix any admissible grid with principal levels $`(g_0g_1)`$ on the bottom group and $`\mathfrak m`$ on the group one rank larger, both with trivial level characters. Take any nonzero bottom cuspidal multiplicity map of the prescribed real type and any nonzero vector in its smooth real tensor space. The resulting cusp form has nonzero bilinear period against a cusp form of the prescribed larger real type with a $`K_\infty`$-finite vector.

**Evidence.** Lean proves detection at the prescribed level, and the reader gives the Poincaré argument using Lean’s branching and lattice bounds. [Reader](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.08) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AutomorphicArithmetic/ThetaCorrespondence/RealBands/BranchPeriod.lean#L14)

**Mathematical interest.** Harris’s Proposition 2.6 fixes a sufficiently regular cuspidal representation of the larger group and obtains a nonzero period against a representation of the smaller group. Here the grid fixes the upper level before the smaller-group form is chosen, with a depth formula uniform in the field, rank and weights. [Literature](https://webusers.imj-prg.fr/~michael.harris/testing.pdf#page=7)

### Relative traces and automorphic multiplicities

#### Same-word Gram defect on the full column space

**Statement.** Beyond one threshold, at every selected translate the full column space of every word satisfies $`\lVert L_w^*L_w-I\rVert_{\mathrm{HS}}^2/d_w\le 2e^{-kf\log k}+2C_0/\Gamma`$, with $`\Gamma=\exp(C_\Gamma m^5 f\log b)`$.

**Evidence.** Lean proves the full-column defect bound, and the reader derives it from the pinned equal-word orbital estimates. [Reader](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.10) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Formalism/SharpRestriction/CuspSpanNormBounds/StandingHypothesesHoldFamily.lean#L144)

**Mathematical interest.** Wei’s Lemma 2.3 estimates individual entries in a growing Fourier-coefficient matrix for full-level genus-two Siegel Poincaré series. The bound controls the mean-square deviation of all squared singular values from 1, counting any zeros, uniformly in rank, field and level. Can one obtain a comparable bound per retained dimension on the steps of the column height filtration? [Literature](https://numdam.org/item/10.5802/jtnb.1226.pdf#page=7)

#### Mixed Gram bounds for distinct lift words

**Statement.** Beyond one threshold, at every selected translate and for each ordered pair of distinct words, the normalized Poincaré operators on the full column spaces satisfy $`\lVert L_w^*L_v\rVert_{\mathrm{HS}}^2\le(1+b^{-6})d_wd_v/D_\star`$.

**Evidence.** Lean proves the bound for each ordered pair, and the reader describes the orbital estimates on the full column spaces. [Reader](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.09) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AbelianVarietyTheory/Proofs/FlagMeasures/OffK0Closed.lean#L673)

**Mathematical interest.** Kowalski, Saha and Tsimerman’s Proposition 3.3 estimates individual Fourier coefficients of genus-two Siegel Poincaré series. Here the bound controls each full mixed block at its formal-degree scale as fields, ranks and word primes vary. Can one bound the orbital sum directly after summing over word labels, at the same scale $`\sum_{w\ne v}d_wd_v/D_\star`$, independently of pairwise estimates? [Literature](https://arxiv.org/pdf/1010.3648v4#page=18)

#### Uniform multiplicity for finite projectors on unitary groups

**Statement.** Let the unitary group have real factors $`U(p,q)`$ with $`q^2\le r=p+q`$ and a CM extension unramified at finite places. Under the stated support and gap conditions, the full projected multiplicity for the prescribed finite projector and real discrete series satisfies $`|D-D_\star|\le e^{-rf\log r/16}D_\star`$. With consistent Haar measures, the main term is the product of the adelic quotient volume, the formal degrees and $`\Re e(1)`$.

**Evidence.** Lean proves the two-sided count, and the reader gives the upper count on the selected family using Lean’s orbital bounds and a cusp estimate. [Reader](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.11) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AbelianVarietyTheory/Proofs/FlagMeasures/UnitaryAutomorphicCountingUnbundled.lean#L40)

**Mathematical interest.** Shin and Templier’s Theorems 9.16 and 9.19 treat level and weight over a fixed group and field. For each prescribed real discrete-series tensor, the estimate here is uniform as rank, CM extension and finite projector vary together, including on noncompact quotients under the stated hypotheses. Large gaps are required between parameters bearing opposite signature labels. Parameters with the same label can lie close together. [Literature](https://link.springer.com/content/pdf/10.1007/s00222-015-0583-y.pdf#page=111)

### Integral lattices, Frobenius and determinant derivatives

#### Short intervals for perturbed determinant jets

**Statement.** Let $`v`$ be a real-valued nonarchimedean valuation on a characteristic-zero field, normalized by $`v(p)=1`$ at a prime $`p\ge5`$. Take odd $`h\ge1`$ and matrix size $`r\ge1`$. If every perturbation term obeys the specified coefficient weights and has positive right degree, every interval of $`\lceil64r^2(h+3+3\log_p(r+1))\rceil`$ consecutive nonnegative orders contains an ordinary determinant jet of the perturbed Frobenius exponential with nonpositive valuation after the prime-power and Cayley normalization. At $`r=0`$ every jet equals one.

**Evidence.** Lean and the reader prove the normalized window bound. [Reader](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.12) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AbelianVarietyTheory/Proofs/UnramifiedDepth/SumEqOfIsHomogeneous.lean#L917-L963)

**Mathematical interest.** Krattenthaler and Müller, Theorem 2, give scalar congruences at step $`p^\ell`$. The optimal universal scalar window has three consecutive orders, sharp at $`p=5,h=1`$. In rank two at $`p=5`$, for every $`N`$ some odd distance and a perturbation coupling rows give zero jets at orders $`1,\ldots,N`$. Which cancellations can occur when the phase is a sum of terms in disjoint sets of row variables? [Literature](https://arxiv.org/pdf/1412.7014v2#page=4)

#### Divisibility of mixed-type determinant derivatives

**Statement.** Let $`G`$ be a commutative formal group over the valuation ring of an algebraically closed characteristic-zero field with $`v(p)=1`$, for an odd prime $`p`$. Suppose $`\mu_{p^h-1}`$ acts integrally, with $`h`$ positive even and odd-type dimensions at most $`j`$. Fix a saturated rank-$`i`$ frame in one even type. Let $`\delta_c`$ be the minimum valuation at the identity of the $`c`$-th power of the invariant determinant operator on integral germs. For every integer $`c\ge1`$, $`\delta_c\ge icp/(p^2-1)-jcp^3/(p^2-1)^2-i^2\log_p(c+1)`$.

**Evidence.** Lean gives an order-dependent bound, and the reader proves the stated bound on the same frame. [Reader](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.15) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/DetDepthLowerBoundSaturatedEvenType.lean#L199-L283)

**Mathematical interest.** Translation and composition make $`\delta_c`$ superadditive, and an adapted diagonal monomial gives $`\delta_c\le iv_p(c!)`$, hence a finite slope $`\lim_{c\to\infty}\delta_c/c`$. At $`h=2`$, an unramified quadratic Lubin–Tate factor times the formal torus with regular quadratic action has even and odd ranks $`2,1`$. The scalar lower bound (Bannai–Kobayashi, Proposition 3.5) and character upper test (Schneider–Teitelbaum, Appendix, Theorem (c)) give split slope $`p/(p^2-1)`$. Can a nonsplit group of the same ranks have a smaller slope? [Literature](https://ems.press/content/serial-article-files/25890#page=31)

#### Integral Weyl comparison at a weight and a prime

**Statement.** For $`\lambda=(a^t,\kappa)`$ and under the common depth cutoff, $`p^{e_L+v_p(D_i(a))}`$ sends the dual Weyl lattice into the Weyl lattice at each grade-$`i`$ weight. $`p^{e_L}`$ kills the Levi lattice quotient within that cutoff. $`D_i(T)`$ is the monic least common multiple of the allowed content polynomials $`P_\tau(T)`$ with $`P_\tau(a)\ne0`$. This includes singular $`a`$ and primes dividing $`i!`$.

**Evidence.** Lean and the reader prove the same weightwise inclusion. [Reader](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.14) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Formalism/PieriBlockIdeals/PieriColumnMinors/RealOfSkeleton.lean#L46-L84)

**Mathematical interest.** Nakahama's Theorem 1.2 gives the rational isotypic scalars. At a grade-one weight, two scalars of valuation one can give a largest Smith factor of valuation two. The polynomial least common multiple retains both content factors. [Literature](https://arxiv.org/pdf/1506.05919#page=5)

#### Frobenius pairings on prescribed tangent planes

**Statement.** At $`p\ge5`$, take a Raynaud chart with unramified CM and alternating tangent ranks $`n+j,j'`$, with the biextension from the principally polarized abelian part. Fix saturated rank-$`n`$ planes in the paired large types at odd distance $`0<i<D`$ in a cycle of length $`D`$. They contain saturated subplanes of common rank $`n_0\ge\max(0,n-(i+1)j'-j)`$. In formal logarithm coordinates the scaled biextension coefficient of bidegree $`(p^i,1)`$ reduces to a perfect Frobenius-semilinear pairing, with a weighted remainder bound for the gauge.

**Evidence.** The Lean proof gives $`n_0\ge\max(0,n-ij'-j)`$ on the same subplanes, and the reader identifies the residue with normalized invariant derivatives. [Reader](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.16) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AbelianVarietyTheory/Proofs/UnramifiedDepth/RowDataMainTermNormalFormAndLevelOne.lean#L98-L204)

**Mathematical interest.** Weinstein's Proposition 5.3.1 gives the related leading term on the height-two Lubin–Tate universal cover. When the same type recurs after one period, can several Frobenius terms be controlled on common subplanes? [Literature](https://arxiv.org/pdf/1010.4241v3#page=44)

#### Frobenius gains realized by integral division

**Statement.** At each admitted translate and sufficiently large scale, the Frobenius valuation bounds on integral period tests allow rescaling the source lattice by fractional ideals with signed exponents. The signed ramp deficit and weighted index allowance are each at most $`C_{\rm loss}|T|mb`$, with sampling set $`T`$, $`m`$ stages, and $`b=\exp(x^\varepsilon)`$.

**Evidence.** Lean proves integrality and both bounds on matched local data at each admitted translate, and the reader proves a signed-deficit bound and a weighted donor-index bound for the classical family. [Reader](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.13) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Formalism/LocalToGlobal/GlobalTheory/LossRequirementsOfSmallShares.lean#L86-L161)

**Mathematical interest.** Bost's Propositions 3.9(2) and 4.5–4.6 bound local jets and relate evaluation heights to slopes. Division preserves the restricted period lattice's archimedean metric. At each finite place the length of $`H_w/N_w`$ records the lattice index, and the rounded Frobenius exponent specifies the fractional-ideal rescaling. [Literature](https://www.numdam.org/item/PMIHES_2001__93__161_0.pdf#page=32)

### Heights, section lattices and boundary coefficients

#### Detection of a prescribed Fourier–Jacobi coefficient at a CM boundary

**Statement.** On a marked nonterminal principal-level cover, fix a cusp and a totally nonnegative frequency in the trace dual of its period lattice. Its trace from the maximal real subfield lies in $`(0,c_1]`$. For each section with a nonzero Fourier–Jacobi coefficient there, choose a suitable CM degeneration and take a Laurent coefficient followed by a monomial coefficient in the tangent-frame variables. The resulting functional detects that section and vanishes on the entire kernel of the prescribed coefficient. On one metrized value line the functional has bounded denominators on the integral cusp lattice at every finite place and bounded norm at every complex embedding. The line’s normalized degree is bounded above. The logarithms of the arc’s torsion denominator and tangent length factor are at most $`200X^2`$ for the stated size bound $`X`$.

**Evidence.** Lean proves detection at the prescribed cusp and frequency with bounded arc constants, and the reader establishes the estimates on the same value line. [Reader](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.19) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AbelianVarietyTheory/Proofs/ThetaShiftProofs/ExistsFamilyMemberFunctionalNeZero.lean#L184-L208)

**Mathematical interest.** Richter and Westerholt-Raum use a torsion evaluation matrix invertible modulo a prime to test vanishing of scalar Jacobi forms in the proof of Proposition 2.4. For a nonzero algebraic value of the chosen CM functional on an integral section, the denominator bounds at every finite place and the bounds relative to the section norm at every complex embedding concern that same value in the functional’s metrized line. [Literature](https://arxiv.org/pdf/1501.07733v1#page=5)

#### A finite-degree bound for an adjoint section lattice

**Statement.** On an $`s`$-dimensional flag component over a totally complex field, use degree $`\ell\ge3s+5`$. Require short integral families spanning the section spaces over the coefficient field, the stated bounds on residues and lattice comparison, and $`(1-z)r_Z\le q_Z=\binom{\ell-1}{s}d_Z\le r_Z`$. The normalized Arakelov degree of the adjoint cusp lattice has a lower bound with leading Chow term $`q_Z\ell h_Z`$.

**Evidence.** Lean proves the finite-degree bound, and the reader sharpens it under the stated rank and metric bounds. [Reader](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.17) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/DegBoundOfClaimNumbers.lean#L9)

**Mathematical interest.** Chen’s Theorem 4.8 bounds slopes of symmetric-power coordinate quotients with their quotient metrics at degrees meeting a threshold set by the image. The adjoint estimate at the prescribed degree uses the cover’s rank and metric conditions on the cusp lattice. The cofactor has degree at most $`\ell(r_Z-q_Z)`$, and the cost of the remaining short columns scales with their number. Comparing with the target lattice adds a cost across the full rank. [Literature](https://webusers.imj-prg.fr/~huayi.chen/Recherche/effunifI.pdf#page=22)

#### Arithmetic height of a metrized full flag at finite cutoff

**Statement.** Fix compatible good-level models with the prescribed CM type. Choose an integral weight with entries of any sign and the required gap $`g`$. For a cutoff satisfying $`B+1\gt4fN^2(1+\lVert u\rVert_\infty/g)`$, the mean arithmetic height weighted by the component geometric volumes is at least $`-C(\Lambda_B\lVert u\rVert_1+q\sum_\tau\Delta_\tau)`$.

**Evidence.** Lean proves the height bound for the stated CM fields and compatible models, and the reader proves it for the classical CM field. [Reader](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.18) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AutomorphicSpectrum/Proofs/GeometryProofs/FullIntersectionGoodLevel.lean#L18-L45)

**Mathematical interest.** At a cutoff admissible for both weights, adding the same integer to all entries at one embedding preserves the gaps and geometric degrees. It changes the mean height by a signed contribution from the full determinant, so the bound also uses absolute weights. The integral flag changes when a good prime enters the cutoff. Bruinier and Howard compute the arithmetic volume of a fixed metrized Hodge line in Theorem 8.6.1. [Literature](https://arxiv.org/pdf/2105.11274v3#page=117)

## Rebuilding the PDF

Run `python build.py` in this folder to compile `tex/article.tex` into `reading-guide.pdf`. The build uses Python 3.9 or later and TeX Live with XeLaTeX, Libertinus, `libertinust1math` and PGF/TikZ.

## License and attribution

Future revisions to the paper and proof map will appear on `main`. Cite the first edition of this reconstruction as *From Theta Periods to the Riemann Hypothesis*, by the Theta Periods to RH Reading Edition contributors (22 November 2026). [Dated first edition](https://github.com/adjoint-functor/theta-periods-to-rh-reader/tree/v2026.11.22)

The reading edition’s original paper, TeX sources and figures, the prose in `README.md` and `AGENTS.md`, and the mathematical graph and index content in the `proof-data` block of `proof-map.html` are available under Creative Commons Attribution 4.0 International (CC BY 4.0). The original code in `build.py`, the static entry page `index.html`, and the proof map’s HTML, CSS and JavaScript viewer are available under the MIT License. [CC BY 4.0 legal code](LICENSES/CC-BY-4.0.txt) · [MIT License](LICENSES/MIT.txt)

These licenses apply to the extent the contributors hold rights to license the material. Third-party sources, quotations and fonts remain subject to their respective terms. [License scope](LICENSE)

<a name="readme-zh"></a>

# 从 theta 周期到黎曼猜想

[<kbd>English</kbd>](#readme-en)

## 如何参与

- **AI4Math 工作者**可参照本 README 的[工作方法](#method-zh)和仓库中的 [AGENTS.md](AGENTS.md)，选取证明图中的一步，补全推导，或用文献中适用的定理简化证明。请同步更新正文和证明图，并核对上游结论是否仍能给出下游所需的全部输入。
- **数学同行**可评议按主题排列的二十二项 AI 建议的新数学候选。每项给出数学陈述，用一句话说明证明依据，再结合已有文献指出可能具有独立意义之处。欢迎同行指出哪项已有结果涵盖了候选命题，或说明其中哪个想法新颖、哪个现象值得研究。请在 Issue 中写明候选标题，并给出确切的文献出处或数学理由。[候选目录](#candidates-zh) · [新建 GitHub Issue](https://github.com/adjoint-functor/theta-periods-to-rh-reader/issues/new)

如有证明或证明图的改进建议，请[新建 GitHub Issue](https://github.com/adjoint-functor/theta-periods-to-rh-reader/issues/new) 并注明对应的证明图节点或正文段落。

## 关于本阅读版

我们的两个目标是用通常的数学语言重构并核查 Levent Alpöge 公布的经典黎曼猜想论证，并筛选相对于人类已知数学可能有新意、同时具有数学价值或内在趣味的结果、方法或联系。Alpöge 借助 Claude 在 Lean 中完成了原论证的形式化。英文综合读本从 theta 提升出发，沿两条路线推导经典黎曼猜想。Dirichlet 推广给出 Mellin 变号论证，对每个本原特征都以相应的窗口估计为前提。

**[在线打开交互式证明图](https://adjoint-functor.github.io/theta-periods-to-rh-reader/)** · **[在线阅读综合读本（PDF，824 页）](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf)** · **[下载综合读本离线版及源码（ZIP）](https://github.com/adjoint-functor/theta-periods-to-rh-reader/archive/refs/heads/main.zip)** · **[查看 Hexagon 记录](https://hexagonmath.org/2611.01238)** · **[下载 v2 投稿版（PDF，335 页）](https://github.com/adjoint-functor/theta-periods-to-rh-reader/releases/download/paper-v2026.11.30/rh-natural-language-proof.pdf)** · **[下载 v2 的 LaTeX 源码（ZIP）](https://github.com/adjoint-functor/theta-periods-to-rh-reader/releases/download/paper-v2026.11.30/rh-natural-language-proof-source.zip)** · [查看证明图源码](https://github.com/adjoint-functor/theta-periods-to-rh-reader/blob/main/proof-map.html)

离线阅读时，解压 ZIP 后用浏览器打开 `proof-map.html`，并将 `reading-guide.pdf` 留在同一目录。

Jiewen Wang 署名的 335 页 v2 投稿版分为三部分。第一部分介绍证明重构和候选遴选方法，第二部分呈现二十二项 AI 建议的新数学候选，第三部分沿加权路线给出经典黎曼猜想的证明，读者可凭正文和所引数学文献核查。

<a name="method-zh"></a>

## 工作方法

我们从本项目及许多其他数学项目的实践中，归纳出若干整理、简化和核查证明的原则。Jiewen Wang 搭建了本项目的多智能体系统，在设计记录证明依赖的有向无环图（DAG）等关键机制时参考了 Danus。

重构以固定版本的形式化论证、原始文献中的数学结果和经独立核查的推导为依据。我们用 Codex 内置搜索和 Matlas 两种途径检索数学文献，并对照原文核查所用结果的假设与结论。[Matlas 检索](https://matlas.ai) · [Ju 等人的 Matlas 论文](https://arxiv.org/abs/2604.17484)

每条路线的 DAG 都按该路线的实际依赖绘制。AI 智能体先从总览中选取一步，按需细化，在正文写出证明。图中列出各子步骤的确切输入、结论及正文链接。无论展开到哪一层，所列前提与上游结论合起来都须给出下游所需的全部输入。所用对象、具体选取、数据、归一化及量词顺序须相符。细化后的子步骤须使用相同数据，在原假设下推出原结论。数学依赖发生变化时，同步修订正文和证明图中相应的部分，并核对各个受影响层级上的推导关系。

以下六条原则用于修订自然语言证明中已经写出的数学论证。

**论证与文献的比对和复用**

1. **统一记号，复用实质相同的推导**

   我们对照同一篇论文各节的推导，也在证明图的不同层级比较两条路线。把命题和计算写成同一套记号，逐项核对所用对象和假设。若实质上是同一推导，便引用已有证明。

2. **用已有结果替代重复证明**

   所用对象满足定理的假设、归一化相符，且结论能给出所需输入时，便采用该结果，在使用处注明定理及其原文位置。必要时，写出所用的特例或简短推导。

3. **将共同结构提炼为引理**

   整步命题即使互不蕴含，也可能共用一段推导。我们把这段推导连同所用的共同假设写成引理并给出证明。各处说明怎样取特例，并核对具体选取、量词顺序和所需的常数界。

**估计、分情形与表示**

4. **按所需结论确定估计的对象和精度**

   估计做到什么程度，取决于后文用到的量和所需的精度。若各项合起来的界在要求的参数范围内一致，保留所需的正负信息，并为严格不等式留足余量，就可在该处代替逐项估计。别处单独用到的估计仍须有依据。

5. **按附加假设的用途限定分情形的范围**

   各情形在用到各自的附加假设之前共用证明，只有依赖这些假设的推导才分别写出。即使各分支的完整结论不同，只要都对后文所用的数据和具体选取给出同一个足以继续推导的命题，便可共用后续论证。

6. **按后文所需的结构选择表示**

   同一对象采用哪种表述，取决于后文需要保留的结构。若能证明直接映射或两种表述间的对应保留了受影响的各处推导要用到的全部数据，便可省去中间转换。中间对象若还在别处用到，那些推导仍须有相应的依据。

改写证明时，也把各步依据写清楚。

S/W 原则既用于把形式化证明重构为自然语言证明，也用于修订已有的自然语言论证。相应专题另列已证的加强结论，供选读。

调用形式化论证时，注明对应版本中的命题、证明及应用。加权路线以 Luke Sernau 等人的 Lean 重写稿 `72fead1` 为形式化依据。我们的目标是让读者最终可以凭正文和所引原始文献核查整套论证。 [固定版本的加权论证](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Main.lean)

初读时参考了 Alpöge 的公告和 Sahibzada Allahyar 的公开重构稿。原有窗口路线标明了从原版 Lean 论证中调用的具体输入。 [Alpöge 的公告](https://alpo.ge/remark.pdf) · [Allahyar 的公开重构稿](https://github.com/sahibzada-allahyar/math/blob/rh-exposition-2026-11-20-r2/preprint/alpoge-riemann/reconstruction.pdf) · [原版 Lean 源码的固定版本](https://github.com/TomasOrtega/RH/tree/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean)

一个结果即使推导简短，只要引入有分量的新思路、建立新的数学联系，或扩大一致估计的适用范围，就可以单列为候选。例行计算、改述和直接推论放在用到它们的地方。

新增或改写的证明由独立子智能体复核。通常由一名独立的 Astra 子智能体从 RH 结论逆推所需输入，据此剪去无关依赖、简化论证并核查推理。每项新数学候选另由 Astra 审阅者在不带项目记忆或先前判断的新上下文中对照已有数学成果评议。

### S/W 原则

重构时，$`S`$ 是归于形式化论证的较强命题，须核对该论证实际证明了什么。修订时，$`S`$ 是当前文稿采用的较强命题。两种情形下，只有拟改用的较弱命题 $`W`$ 有独立于 $`S`$ 的证明，并能在同一组数据上给出该步所需的全部输入，才可用它代替 $`S`$。还须追踪 $`S`$ 的其他用途。

1. **核对原论证证明了什么。**
2. **核对 $`W`$ 是否够用，以及能否独立推出。**
3. **在核实的推导中采用 $`W`$。**
4. **记录待补的证明，另行评议候选。**
5. **撤下缺乏依据或已被反例否定的 $`S`$。** 分别记录出处归错、命题的假设过宽和满足所列假设的反例。如果有独立证明的 $`W`$ 能给出该处的全部输入，就采用 $`W`$，并复查 $`S`$ 的其他用途。
6. **两种命题都无法给出所需输入时，复查上一级推导。** 标明缺失的输入及受影响的结论，再检查上一级的各子步骤合起来能给出哪些输入。

## 阅读证明图

824 页综合读本的第一部分给出加权平方尺度论证。给定精度并选定相应的辅助素数后，算术估计在每个充分大的整数平方处成立。第二部分保留原有 ζ 函数窗口论证的六个专题，第三部分按主题汇集二十二项 AI 建议的新数学候选。

证明图默认打开 **Weighted square-scale route**。选择 **Earlier window route** 可切换路线。点开一步可查看输入与结论，用 **+** 展开推导，点击 **Periods, trace and rank** 可同时展开周期、迹和秩的估计。**Article** 栏链接到正文段落，**Known results** 栏列出用到的已有定理。PDF 首页的 **weighted proof map** 链接可返回加权路线。[加权路线](https://adjoint-functor.github.io/theta-periods-to-rh-reader/proof-map.html#weighted) · [原有窗口路线](https://adjoint-functor.github.io/theta-periods-to-rh-reader/proof-map.html#window)

## 当前进展

### 2026 年 11 月 22 日 · 首版

我们先把论证整理成可逐层展开的证明图，在目前展示的各层核对上游结论与所列前提能否在同一组数据下给出下游所需的全部输入，并检查归一化与量词顺序是否相符。随后，我们着重补写候选命题以外的推导，对可由已有定理给出的步骤注明原始文献中的确切出处。例如，第 2 节逐列计算辅助 theta 提升，以指定的尖点形式为基写出各算术列向量经提升后的坐标。这份阅读版共 448 页，按数学主题列出 AI 提出的十九项候选。 [公开首版（v2026.11.22）](https://github.com/adjoint-functor/theta-periods-to-rh-reader/tree/v2026.11.22)

### 2026 年 11 月 25 日 · 修订版

485 页版回应了 DavetheSlayer 关于区间估计和零点排除的疑问，采用了 josephuniverse01-create 关于系数域和局部指数的论证、foocker 对分歧整核所作的初等因子比较，并参考了仿射变换借助 AI 对全部十九项候选所作的评议，核对各命题的适用范围。[Issue #1](https://github.com/adjoint-functor/theta-periods-to-rh-reader/issues/1) · [PR #2](https://github.com/adjoint-functor/theta-periods-to-rh-reader/pull/2) · [PR #3](https://github.com/adjoint-functor/theta-periods-to-rh-reader/pull/3)

修订稿在同一个选定的算术族上确定了两套辅助截面和除法前用于周期配对的分歧格。按照 S/W 原则，所需的斜率下界可直接由商格估计推出。对区间内每个实尺度，Fourier 反演在同一组平移上使用带符号均值和采样估计。这些推导简化了阅读版中的经典黎曼猜想证明，进一步缩小了自然语言证明中尚存的缺口。正文标明了仍由固定版本的 Lean 证明给出的输入。[两套辅助截面](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=proof.section-run-family-identification) · [斜率下界](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=proof.ramified-kernel-lower-mean) · [带符号均值](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=proof.classical-signed-mean)

### 2026 年 11 月 26–27 日 · 加权素数幂和路线

11 月 26 日，我们引入 Luke Sernau 等人对 Alpöge 论证的 Lean 改写，27 日完成了加权主线的自然语言重构。给定精度后，先选定零点检验所用的辅助二次特征，再在每个覆盖区间选一个平方数作算术估计。在这个平方点上，周期与相对迹的估计通过同一组行进入体积比较，给出加权素数幂和余项的单侧上界。利用选点的极大性和插值，可将估计推广到所有充分大的实数尺度，进而排除临界线外的非平凡 ζ 零点。[形式化来源](https://github.com/lsernau/grh-lean/tree/72fead102f663d5c7a407964a13dc0cf9d977207)

这条论证列在当时公开的 825 页综合读本的第一部分，读者可以凭正文和所引原始数学文献逐段核查。Lean 引用标明形式化来源。独立的 AI 审读者复核了关键推导，我们也逐层核对了证明图中上游结论和已列明的前提能否共同给出下游所需的全部输入。第二部分保留原有的窗口路线，两条路线可在同一张互动图中切换阅读。第三部分列出的十九项新数学候选由 AI 提出，其原创性和数学价值仍待人工审核。[当时的十九项候选目录](https://github.com/adjoint-functor/theta-periods-to-rh-reader/blob/a339c36d4a3b663f7c617dff385816b5a385e007/README.md#candidates-zh) · [825 页版及源码](https://github.com/adjoint-functor/theta-periods-to-rh-reader/tree/a339c36d4a3b663f7c617dff385816b5a385e007)

### 2026 年 11 月 28 日 · 独立英文论文

我们把加权路线整理成一篇独立的英文论文。第一部分介绍多智能体 AI 系统如何从证明依赖图的整体框架入手，逐层写出证明，并核对每一步所需的前提是否都由上游结论给出。第二部分沿加权路线给出经典黎曼猜想的自洽自然语言证明。每一步均可凭正文和所引数学文献核查，无须查阅 Lean 代码。

Jiewen Wang 署名的 347 页论文已在 Hexagon 发布第一版预印本。[*From Lean to a Natural-Language Proof of the Riemann Hypothesis: A Multi-Agent AI Approach Using a Proof Dependency Graph*（Hexagon 2611.01238v1）](https://hexagonmath.org/2611.01238v1) · [v1 论文（PDF，347 页）](https://github.com/adjoint-functor/theta-periods-to-rh-reader/releases/download/paper-v2026.11.28/rh-natural-language-proof.pdf) · [v1 的 LaTeX 源码（ZIP）](https://github.com/adjoint-functor/theta-periods-to-rh-reader/releases/download/paper-v2026.11.28/rh-natural-language-proof-source.zip)

### 2026 年 11 月 29–30 日 · 自然语言证明与候选目录

我们简化了加权路线的自然语言证明，理顺表述，并在依赖关系变化处同步更新了证明图。Jiewen Wang 将 335 页的三部分论文新版作为 v2 提交至 Hexagon。新版 824 页综合读本的第三部分和这篇论文的第二部分均按主题收录 22 项 AI 建议的新数学候选。每项列出数学陈述，用一句话交代证明依据，并结合已有文献说明其可能的数学价值或内在趣味。这些候选仍待同行评议。

### 2026 年 11 月 30 日 · 狄利克雷推广的目标假设与段落链接

狄利克雷推广现在明确指出，对任意整数模的特征，只需假设诱导它的本原特征满足窗口估计。公共 Mellin 计算以正权重计入这个本原特征及其共轭特征的零点，为函数方程的反射步骤提供两者的零点排除结论。窗口路线证明图也已链接到目标假设及其零点排除论证。独立 AI 审读者已核查推导及链接所指的假设。[窗口假设与权重](reading-guide.pdf#nameddest=proof.dirichlet-target-window) · [零点排除与导子变换](reading-guide.pdf#nameddest=proof.dirichlet-single-window-exclusion)

<a name="candidates-zh"></a>

## AI 建议的新数学候选

以下二十二项 AI 建议的候选按主题排列。每项指出与已有文献相比值得考察的结论、方法或现象。部分比较参考了仿射变换借助 AI 对原十九项所作的评估。新颖性和数学价值仍待同行评议。[社区贡献记录](https://github.com/adjoint-functor/theta-periods-to-rh-reader/pull/4)

“合理性依据”注明固定版 Lean 与自然语言论证各自证明的范围。读本链接直达第三部分的对应条目。

### Selmer 群与挠点特化

#### 有限 Tate 扭曲余圈的共同长度界

**数学陈述**　固定 $`t\ge1`$ 和含 $`i`$ 的 CM 域 $`E\subseteq\mathbf Q(\mu_N)`$，其中 $`E/E^+`$ 在有限位无分歧。对所有系数素数 $`\ell`$、模数深度 $`\nu`$、扭曲指标 $`0\le e\lt t`$ 和有限系数扩张 $`O/\mathbf Z_\ell`$，同一个正整数 $`X`$ 给出归一化长度上界 $`v_\ell(X)`$。系数为 $`(O/\ell^\nu O)(-e)`$ 的余圈在 $`\ell`$ 外无分歧。$`e=0`$ 时，它们在 $`\ell`$ 上方的惯性群上为零。$`e\gt0`$ 时，它们对自变量的复共轭为奇，并在 $`\ell`$ 上方的局部圆分特征标核上为零。记 $`n=[E:\mathbf Q]`$，则 $`\log X\ll n^2\log(2N)+nt^2\log(2ntN)`$。

**合理性依据**　Lean 在系数环含所需单位根时证明长度界，正文在上述数域上证明更细的估计，涵盖系数素数 $`2`$。 [读本](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.21) · [Lean](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/OddSha/OddShaBound.lean#L63-L134)

**价值／趣味**　Lim 所用的细 Selmer 群对偶与 Huber–Kings、Kolster 的临界值公式给出上同调类的界。对 $`\mathbf Z_2`$ 系数，若 $`e\gt0`$ 且模数深度为正，从余圈到可除系数上同调的映射恰有一个非零的奇余边界在核中。余圈模的长度因而比其像多一。 [对照文献](https://arxiv.org/pdf/2101.06695v2#page=8)

#### 高阶细 Selmer 群在算术窗口上的一致界

**数学陈述**　给定精度和按 2 的幂次选层的规则，固定一个本原 Dirichlet 特征标后，每对符合条件的辅助素数都有一个窗口 $`[W,W^2]`$。在窗口内每个实数 $`y`$ 所对应的 CM 域上，先对 $`1\le r\lt\lfloor y^{401}\rfloor`$ 的 Tate 扭曲 $`(-r)`$ 求细 Selmer 群的长度之和，再对任意有限组素数 $`\ell`$ 按 $`\log\ell`$ 加权求和，总和至多为 $`\exp(y^\varepsilon/2)`$。

**合理性依据**　Lean 证明完整窗口界，导子为一时正文在 $`[U,U^{3/2}]`$ 上取截断 $`\lfloor y^{400}\rfloor`$，将已证的 $`2`$-主项及奇素数分项估计与 Lean 给出的其余奇素数正号项总和的界合并。 [读本](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.01) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AutomorphicArithmetic/CharacterBoxes/MainConclusion.lean#L7-L11)

**价值／趣味**　Lim 的命题 5.1 描述固定素数和固定扭曲下野核在一个固定塔中的渐近增长。这里的窗口界同时控制变动的素数、扭曲和数域。 [对照文献](https://arxiv.org/pdf/2101.06695v2#page=20)

#### 在预定的挠点层上同时特化

**数学陈述**　固定素数 $`\ell`$、整数 $`q,m,L\ge0`$ 和 $`a\ge1`$、容差 $`\delta\gt0`$ 及有限组赋值上界 $`B_i\ge0`$。取任意充分大的 $`N`$，阈值只依赖这些参数。在 $`\overline{\mathbf Q}_\ell`$ 的赋值环上，给定至多 $`q`$ 个变量的多项式 $`F_{i,j}`$（$`1\le j\le m`$），以及总次数不超过 $`L`$ 的一组首一单变量多项式 $`D_b`$。设各个 $`F_{i,j}`$ 都有见证点 $`u_{i,j}`$，满足 $`v_\ell(F_{i,j}(u_{i,j}))\le B_i`$ 和逐坐标的 $`v_\ell(u_{i,j,v}-1)\ge1/a`$。则有一组单位根 $`\zeta`$，在每个坐标满足 $`\zeta_v^{\ell^N}=1`$ 和 $`\sum_bv_\ell(D_b(\zeta_v))\le\delta`$，并对所有 $`i,j`$ 满足 $`v_\ell(F_{i,j}(\zeta^j))\le B_i+\delta`$，包括 $`j`$ 被 $`\ell`$ 整除的情形。

**合理性依据**　对选定的层数，Lean 在充分大的系数环上证明同时特化，正文直接给出层数界。 [读本](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.20) · [Lean](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/RootsOfUnityPoints.lean#L66-L105)

**价值／趣味**　Fresnel 与 de Mathan 的特征标展开可推出存在性，Berger 给出了同层本原挠点之间的距离估计。固定辅助多项式的总次数上界及其余参数后，层数界与 $`F_{i,j}`$ 的次数无关。 [对照文献](https://www.numdam.org/article/AST_1975__24-25__139_0.pdf#page=11)

#### 温和分歧的反循环扭曲下 Selmer 群的同时控制

**数学陈述**　固定一组符合条件的带极化奇数秩格。可选取一个阶为 $`\ell`$ 的幂、在 $`\ell`$ 上方各分解群上平凡的温和分歧反循环特征标，使其每个本原幂对应的归一化 Selmer 长度超出 $`\nu_\ell`$ 的部分之和以及温和惯性代价都任意小。

**合理性依据**　Lean 证明该界，为正文的特化给出次数有界、赋值较低的行列式系数，以及素数 $`2`$ 处的对偶类及其非零配对值。 [读本](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.05) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/TwistAllPowersOfGaloisCohomologyClassField.lean#L20-L30)

**价值／趣味**　Mazur–Rubin 的命题 9.17 在循环扩张中降低阿贝尔簇的剩余相对 Selmer 群长度。这里控制的是整个离散 Selmer 群。射线关系式 $`(1+X)^{\ell^M}-1`$ 的最高次项系数为 $`1`$，次数 $`\ell^M`$ 随 $`M`$ 增长，在所有满足 $`\zeta^{\ell^M}=1`$ 的 $`X=\zeta-1`$ 处都为零。这说明低赋值系数所在项的次数为何要有统一的界。 [对照文献](https://arxiv.org/pdf/1503.04642v3#page=23)

### 晶体扩张与整提升

#### 用晶体格的挠商判定有限上同调条件

**数学陈述**　设 $`K/\mathbf Q_\ell`$ 非分歧，$`\ell\ge5`$，系数域包含 $`K(\mu_\ell)`$ 的所有嵌入像。固定一个晶体格和一组由同一晶体特征标作连续圆分扭曲所得的特征标 $`\chi_c`$，满足规定的间距与剩余类条件。对 Galois 作用平凡的有限系数模，晶体格商判据恰好刻画整有限上同调的像。判别时固定标号跳跃和剩余特征多项式。对 $`\chi_c`$ 中的格，所得子群在 $`c\ge2`$ 时为零，在 $`c=1`$ 时为非分歧子群。

**合理性依据**　Lean 和正文的 Wach 论证均对上述有限系数模给出三个等式。 [读本](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.03) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/BlochKatoTopOfLocalTateDualityEulerChar.lean#L25-L42)

**价值／趣味**　Atobe 等人的引理 7.6 在短晶体情形为剩余域上的扩张选取两端的提升。固定特征标和合格的标号型后，格的同余识别该精度下的有限上同调像。结论也适用于某些超出 Fontaine–Laffaille 范围的跳跃分布。 [对照文献](https://arxiv.org/pdf/2306.07582v4#page=25)

#### 带符号 Hodge 跳跃分隔时整有限上同调类的提升

**数学陈述**　设 $`K/\mathbf Q_\ell`$ 非分歧，$`\ell\ge11`$，系数域分裂 $`K`$，并给定晶体格的满射。带符号的大跳跃区间大小相近，其标号在 Frobenius 循环上单独或成对出现。每对标号间距至多为 $`j`$，相邻两组之间至少有 $`j`$ 个小标号，其中 $`1\le j\lt[K:\mathbf Q_\ell]`$。在规定的大小分离条件下，整 $`H_f^1`$ 映射余核的归一化长度上界中，大跳跃项正比于 $`H/(\ell-1)^{j+1}`$。

**合理性依据**　Lean 和正文的 Wach 坐标论证均给出完整的估计，适用于任意合乎条件的重数。 [读本](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.02) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/TheoremECorollaryAClosingAllData.lean#L17-L31)

**价值／趣味**　Zhu 的定理 B 在平均宽度低于阈值时分类晶体格。这里的提升界适用于某些超出该范围的情形。即使各区间的宽度及其重数不变，改变标号的循环次序仍可改变上界中与 $`H`$ 成正比的项。 [对照文献](https://arxiv.org/pdf/0807.1078v3#page=3)

#### 温和惯性型下整有限上同调类的提升

**数学陈述**　设 $`\mathbf Q_p`$ 上两个潜在晶体表示的稳定格之间有满射。两端温和惯性型的特征标同属一个含平凡特征标的 Frobenius 稳定集合，大小至多为 $`N`$。两端的滤过跳跃同属 $`[-\eta,H]`$ 中一个含零的集合，大小至多为 $`N+1`$。设 $`q`$ 为特征标之商的最大 Frobenius 周期。若 $`N\ge2`$、$`1\le\eta\lt H`$ 且 $`p\gt40(HN^2+N^3)`$，则 $`p^{7(Nq+\eta(N+q))}`$ 消去整 $`H_f^1`$ 映射的余核。

**合理性依据**　Lean 和正文的提升论证均在原系数上给出所述指数。 [读本](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.04) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/LiftSurjectionGoodCrystallineLattices.lean#L27-L43)

**价值／趣味**　Čoupek–Gazaki–Marmora 的命题 3.4 用 $`(p,u)`$ 的某次幂消去模的余核。若温和惯性型 $`\{1,\omega\}`$ 中 $`\omega`$ 的阶为 $`p-1`$，Frobenius 固定各特征标之商，故 $`q=1`$。使该惯性作用平凡的任一温和基域扩张，其分歧指数都是 $`p-1`$ 的倍数。 [对照文献](https://arxiv.org/pdf/2603.26035v3#page=24)

### Theta 提升与周期测试

#### 秩一 theta 提升中分裂素位单侧剩余类测试的 Galois 输运

**数学陈述**　设 $`\sigma`$ 固定指定的虚二次子域 $`K`$，记 $`c`$ 为复共轭。模数在每对选定的分裂素位中只取一侧，其余处取真空向量。把每个剩余类矩阵的示性函数乘以真空向量。所得测试经输运后等于自身的中心平移乘以一个真空标量。在平凡扭曲下，取由指定标准列构造的 $`U(1)\to U(n)`$ 提升 $`F_1`$，其中 $`n\ge4`$ 为偶数。源端环面的完整类和吸收中心平移，$`\sigma`$ 与 $`c\sigma c`$ 给出同一个普通提升 $`Y`$ 和同一个目标端酉特征标。混合内积中的目标端因子抵消，因此 $`|\sigma(\|F_1\|^2)|=C\|Y\|^2`$，其中 $`C\gt0`$ 可显式给出。

**合理性依据**　Lean 证明局部输运和混合内积恒等式，正文直接证明这两项并给出归一化因子。 [读本](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.22) · [Lean](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/OneLift/HeckeValues/AlgebraicPartSize.lean#L212-L277)

**价值／趣味**　Harris 的修正定理 E.2.1 同时输运有限 Schwartz 测试、分裂特征标和有限加性特征标。Bengoechea 的命题 4.1 给出标量 CM 情形的公式。单侧分裂位测试的 Fourier 系数和对偶平移按同一个置换变换。 [对照文献](https://webusers.imj-prg.fr/~michael.harris/periodrelations.pdf#page=5)

#### 分裂位上保持同余深度的互补标架转移

**数学陈述**　在指定的分裂有限位，任取同余深度为 $`e`$、支撑在整格上的容许测试函数。设行列式特征标的比 $`\nu=\alpha/\beta`$ 为分歧酉特征标，导子指数至多为 $`e`$。转移到 theta 提升网格方格的另一条路径后，所得测试函数仍支撑在整格上，保持同余深度，并满足规定的水平和特征标作用。两个互补 zeta 截面在规定的 Haar 测度下相等。

**合理性依据**　Lean 证明局部截面恒等式及水平和特征标的作用，正文给出转移的局部证明。 [读本](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.07) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/PrimitiveFrameDatumZetaIntegralEqSmaller.lean#L143)

**价值／趣味**　Kudla 与 Rallis 用矩形 zeta 积分实现给定的标准截面，测试函数支撑在本原标架上，整行变换群的体积定为一。参见公式 (5.3)（第 29 页）和引理 5.4(i)（第 35–36 页）。Eischen、Harris、Li 与 Skinner 在 §4.3.1 的公式 (55)–(58) 中以部分 Fourier 变换构造分裂位的 doubling 截面，并在引理 4.3.2 中刻画其支撑和特征标作用。这里对起始路径上的每个容许测试，都可在同一深度以指定的行列式特征标匹配互补秩的两个截面。 [对照文献](https://doi.org/10.1515/crll.1988.387.1)

#### Theta 周期与 Bessel 周期的同时比较

**数学陈述**　在指定的酉群塔中，取一个底层秩差为 $`2r_S+1`$ 的选定平移。所有提升序列共用同一个有限阿代尔中心元定位，也共用一个共轭线性的行空间等距映射。每个序列的酉列变换和非零标量对所有容许扭曲、分歧列及投影后的顶层行都适用。每个相对因子的某个正整数幂是有理数，其素数支撑限于扭曲素数。在这些测试数据上，相对因子是单位根。

**合理性依据**　Lean 证明系数域测试上的恒等式，正文利用双线性推广，并证明相对因子是单位根。 [读本](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.06) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/ThirdPlaceSeries/MiStar2AtRealisation.lean#L84)

**价值／趣味**　Beuzart-Plessis 与 Chaudouard 的定理 1.3.6.1 给出归一化的周期模平方公式，适用于具有离散 Hermitian 弱基变换的固定柔曼尖点表示中的可分解向量。所有指定扭曲的恒等式共用系数域上的同一个行对偶。每个相对因子在各有限位的赋值均为零。 [对照文献](https://arxiv.org/pdf/2302.12331#page=9)

#### 在指定主同余水平上检测周期

**数学陈述**　超过同一阈值后，任取一个容许网格。底层酉群和秩大一的酉群的主同余水平分别为 $`(g_0g_1)`$ 和 $`\mathfrak m`$，两边的水平特征标均平凡。任取指定实型的非零底层尖点重数映射，再取其光滑实张量空间中的任一非零向量。所得底层尖点形式与上层的某个尖点形式有非零双线性周期。上层形式具有指定实型，并由 $`K_\infty`$-有限向量给出。

**合理性依据**　Lean 证明指定水平上的周期检测结论，正文用 Lean 的分支估计和格估计给出 Poincaré 级数论证。 [读本](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.08) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AutomorphicArithmetic/ThetaCorrespondence/RealBands/BranchPeriod.lean#L14)

**价值／趣味**　Harris 的命题 2.6 固定较大群上的一个充分正则的尖点表示，并在较小群上求得与之有非零周期的表示。这里由网格预先确定上层水平，再选取较小群上的形式，水平深度的公式对数域、秩和权的变化一致适用。 [对照文献](https://webusers.imj-prg.fr/~michael.harris/testing.pdf#page=7)

### 相对迹与自守重数

#### 同一提升序列在完整列空间上的 Gram 偏差

**数学陈述**　超过同一阈值后，在每个选定平移处，每个提升序列的完整列空间都满足 $`\lVert L_w^*L_w-I\rVert_{\mathrm{HS}}^2/d_w\le 2e^{-kf\log k}+2C_0/\Gamma`$，其中 $`\Gamma=\exp(C_\Gamma m^5 f\log b)`$。

**合理性依据**　Lean 证明完整列空间上的 Gram 偏差界，正文由该版本中同一提升序列的轨道估计推出此界。 [读本](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.10) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Formalism/SharpRestriction/CuspSpanNormBounds/StandingHypothesesHoldFamily.lean#L144)

**价值／趣味**　Wei 的引理 2.3 逐项估计全水平、亏格二 Siegel Poincaré 级数的 Fourier 系数矩阵，矩阵大小随权增长。这里对秩、数域和水平的变化给出一致估计，控制全部奇异值的平方相对于一的均方偏差，零奇异值也计入。沿列空间的高度滤过取子空间后，能否按保留的维数归一化，得到同等精度的偏差估计？ [对照文献](https://numdam.org/item/10.5802/jtnb.1226.pdf#page=7)

#### 不同提升序列之间的 Gram 估计

**数学陈述**　超过同一阈值后，在每个选定平移处，任取不同提升序列的有序对 $`w,v`$。其归一化 Poincaré 算子在完整列空间上满足 $`\lVert L_w^*L_v\rVert_{\mathrm{HS}}^2\le(1+b^{-6})d_wd_v/D_\star`$。

**合理性依据**　Lean 证明每个有序对的界，正文说明完整列空间上的轨道估计。 [读本](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.09) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AbelianVarietyTheory/Proofs/FlagMeasures/OffK0Closed.lean#L673)

**价值／趣味**　Kowalski、Saha 与 Tsimerman 的命题 3.3 估计亏格二 Siegel Poincaré 级数的单个 Fourier 系数。这里在数域、秩及提升序列所用素数变化时，按形式度给出的尺度控制每个完整混合块。先对提升序列标号求和，能否在同一基准量 $`\sum_{w\ne v}d_wd_v/D_\star`$ 的尺度上直接估计所得的轨道总和，独立于逐对的估计？ [对照文献](https://arxiv.org/pdf/1010.3648v4#page=18)

#### 酉群有限位投影的自守重数一致估计

**数学陈述**　设 CM 扩张在所有有限位非分歧，实位的酉群均为 $`U(p,q)`$，其中 $`q^2\le r=p+q`$。给定的有限位投影和实离散系列满足规定的支撑及按签名分组的间距条件时，投影后的完整重数满足 $`|D-D_\star|\le e^{-rf\log r/16}D_\star`$。采用相容的 Haar 测度，主项为阿代尔商体积、形式度与 $`\Re e(1)`$ 的乘积。

**合理性依据**　Lean 证明双边计数，正文结合 Lean 的轨道界和尖点估计给出所选族的计数上界。 [读本](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.11) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AbelianVarietyTheory/Proofs/FlagMeasures/UnitaryAutomorphicCountingUnbundled.lean#L40)

**价值／趣味**　Shin 与 Templier 的定理 9.16 和 9.19 在固定群和基域上处理水平与权。这里给定各群上的实离散系列张量积，所得估计对秩、CM 扩张和有限位投影的同时变化一致适用，也允许符合假设的非紧商。大间距条件只施加在分属签名正组和负组的两个参数之间，同组参数仍可以接近。 [对照文献](https://link.springer.com/content/pdf/10.1007/s00222-015-0583-y.pdf#page=111)

### 整格、Frobenius 与行列式导数

#### 扰动行列式射流的短区间

**数学陈述**　设 $`v`$ 为特征零域上的实值非阿基米德赋值，$`p\ge5`$ 为素数，$`v(p)=1`$。取正奇数 $`h`$ 和矩阵阶数 $`r\ge1`$。对扰动后的 Frobenius 指数级数取普通行列式射流。扰动的每项满足指定的加权系数界，对右侧变量的次数为正。每段长为 $`\lceil64r^2(h+3+3\log_p(r+1))\rceil`$ 的连续非负整数阶中，都有一阶使射流经素数幂和 Cayley 阶乘归一化后赋值至多为零。$`r=0`$ 时各阶射流恒为一。

**合理性依据**　Lean 与正文都证明归一化后的区间上界。 [读本](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.12) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AbelianVarietyTheory/Proofs/UnramifiedDepth/SumEqOfIsHomogeneous.lean#L917-L963)

**价值／趣味**　Krattenthaler 与 Müller 的定理 2 给出步长为 $`p^\ell`$ 的一元同余关系。三个连续阶足以覆盖所有标量情形，$`p=5,h=1`$ 的例子表明此长度最优。秩二且 $`p=5`$ 时，对任意 $`N`$，可选取奇数 Frobenius 距离和跨行扰动，使第 $`1`$ 至第 $`N`$ 阶射流全为零。若总相位是若干项之和，各项所用的行变量组互不相交，还能发生哪些抵消？ [对照文献](https://arxiv.org/pdf/1412.7014v2#page=4)

#### 混合型形式群上行列式导数的整除性

**数学陈述**　设 $`p`$ 为奇素数，$`h`$ 为正偶数。在特征零代数闭域的赋值环上取交换形式群，$`v(p)=1`$。设 $`\mu_{p^h-1}`$ 以整系数自同构作用，各奇数型的切空间维数至多为 $`j`$。在一个偶数型中固定秩 $`i`$ 的饱和标架。不变导数所成行列式的 $`c`$ 次幂作用在整函数芽上，在单位元取值所得的最小赋值记为 $`\delta_c`$。对每个正整数 $`c`$，有 $`\delta_c\ge icp/(p^2-1)-jcp^3/(p^2-1)^2-i^2\log_p(c+1)`$。

**合理性依据**　Lean 给出随阶数变化的下界，正文在同一标架上证明所列下界。 [读本](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.15) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/DetDepthLowerBoundSaturatedEvenType.lean#L199-L283)

**价值／趣味**　平移和算子复合给出 $`\delta_c`$ 的超可加性，适配的对角单项式给出 $`\delta_c\le iv_p(c!)`$，故斜率 $`\lim_{c\to\infty}\delta_c/c`$ 存在且有限。取 $`h=2`$，非分歧二次扩张的 Lubin–Tate 因子与带二次正则作用的形式环面的直积，其偶型、奇型维数分别为二和一。Bannai–Kobayashi 的标量下界（命题 3.5）和 Schneider–Teitelbaum 的整特征标给出的上界（附录定理 (c)）确定了分裂模型的斜率 $`p/(p^2-1)`$。相同型维数下，非分裂形式群的斜率能否更小？ [对照文献](https://ems.press/content/serial-article-files/25890#page=31)

#### 单个素数、单个权空间上的整 Weyl 格

**数学陈述**　设 $`\lambda=(a^t,\kappa)`$ 为占优多项式权。在同一深度截断内，第 $`i`$ 层各权上的对偶 Weyl 格乘以 $`p^{e_L+v_p(D_i(a))}`$ 后落入 Weyl 格。$`e_L`$ 是 Levi 格商的消去指数，$`D_i(T)`$ 是满足 $`P_\tau(a)\ne0`$ 的允许斜形内容多项式 $`P_\tau(T)`$ 的首一最小公倍式。结论也适用于奇异特化和整除 $`i!`$ 的素数。

**合理性依据**　Lean 与正文均证明各权空间上的格包含关系。 [读本](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.14) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Formalism/PieriBlockIdeals/PieriColumnMinors/RealOfSkeleton.lean#L46-L84)

**价值／趣味**　Nakahama 的定理 1.2 给出各等型分量的有理标量。第 1 层已有权空间的两个标量赋值均为一，最大的 Smith 因子赋值为二。特化前取最小公倍式可保留两个内容因子。 [对照文献](https://arxiv.org/pdf/1506.05919#page=5)

#### 两个给定切平面上的 Frobenius 配对

**数学陈述**　取 $`p\ge5`$。在 Raynaud 坐标邻域中，非分歧 CM 作用的切空间维数交替为 $`n+j`$ 和 $`j'`$，双扩张取自主极化阿贝尔部分。在长为 $`D`$ 的周期中，取相距奇数 $`0<i<D`$ 的两个相配大维数型，各给定秩 $`n`$ 的饱和切平面。各平面包含一个饱和子平面，两者同秩 $`n_0\ge\max(0,n-(i+1)j'-j)`$。在形式群的对数坐标中，双扩张双次数为 $`(p^i,1)`$ 的分量经归一化、约化后给出完美的 Frobenius 半线性配对，规范函数的余项有加权系数界。

**合理性依据**　Lean 在同一对子平面上给出 $`n_0\ge\max(0,n-ij'-j)`$，正文把约化配对与归一化的不变导数对应起来。 [读本](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.16) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AbelianVarietyTheory/Proofs/UnramifiedDepth/RowDataMainTermNormalFormAndLevelOne.lean#L98-L204)

**价值／趣味**　Weinstein 的命题 5.3.1 在高度二 Lubin–Tate 模的普适覆盖上得到相近的首项。同一型相隔整周期再次出现时，能否在共同的子平面上控制多个 Frobenius 项？ [对照文献](https://arxiv.org/pdf/1010.4241v3#page=44)

#### 通过除法实现 Frobenius 增益

**数学陈述**　在充分大的尺度上，对所选族中每个满足条件的平移，整测试所得的周期值满足 Frobenius 赋值下界，源格因而可用带符号指数的分式理想调整。按惯性群加权的分段线性项之和减去限制后保留的增益，所得带符号亏损与格指数的加权余量各至多为 $`C_{\rm loss}|T|mb`$，其中 $`T`$ 为取样集合，$`m`$ 为阶段数，$`b=\exp(x^\varepsilon)`$。

**合理性依据**　Lean 在每个满足条件的平移所对应的局部算术数据上证明整性和两项上界，正文证明经典族的带符号亏损界和加权源格指数界。 [读本](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.13) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Formalism/LocalToGlobal/GlobalTheory/LossRequirementsOfSmallShares.lean#L86-L161)

**价值／趣味**　Bost 的命题 3.9(2)、4.5–4.6 给出局部射流界，并将映射的高度与斜率联系起来。周期格经限制后作除法，保留其无穷位度量。在各有限位，$`H_w/N_w`$ 的长度度量格指数，取整后的 Frobenius 指数决定分式理想的调整。 [对照文献](https://www.numdam.org/item/PMIHES_2001__93__161_0.pdf#page=32)

### 高度、截面格与边界系数

#### 在 CM 边界检测指定的低阶 Fourier–Jacobi 系数

**数学陈述**　在带标记的非终端主同余覆盖上固定一个尖点，在其周期格的迹对偶格中取一个全非负的频率，从最大实子域到有理数域的迹在 $`(0,c_1]`$ 内。对每个在此处 Fourier–Jacobi 系数非零的截面，在一条合适的 CM 退化弧上先取 Laurent 系数，再取切标架单项式的系数。所得泛函在该截面上非零，并在指定系数映射的整个核上消失。相对于同一条带度量的取值线，泛函在整尖点截面格上各有限位的分母和每个复嵌入处的范数都有界。取值线的归一化度有上界。给定参数上界 $`X`$，退化弧的挠元分母与切向长度放大因子的对数都不超过 $`200X^2`$。

**合理性依据**　Lean 在指定尖点和频率处证明检测结论并给出退化弧参数界，正文证明同一取值线上的估计。 [读本](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.19) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AbelianVarietyTheory/Proofs/ThetaShiftProofs/ExistsFamilyMemberFunctionalNeZero.lean#L184-L208)

**价值／趣味**　Richter 与 Westerholt-Raum 在命题 2.4 的证明中用模素数可逆的挠点取值矩阵检测标量 Jacobi 形式的消失。对于所选 CM 泛函在整截面上的一个非零代数取值，各有限位的分母界和各复嵌入处相对于截面范数的界，都在同一条带度量的取值线上衡量。 [对照文献](https://arxiv.org/pdf/1501.07733v1#page=5)

#### 伴随线丛截面格的有限次数界

**数学陈述**　在无实嵌入的系数域上取一个 $`s`$ 维旗簇分量，次数为 $`\ell\ge3s+5`$。要求格中的短向量族在系数域上张成截面空间，留数与格比较满足给定的界，且 $`(1-z)r_Z\le q_Z=\binom{\ell-1}{s}d_Z\le r_Z`$。伴随尖点截面格的归一化 Arakelov 度下界以 Chow 高度项 $`q_Z\ell h_Z`$ 为主项。

**合理性依据**　Lean 证明给定次数的 Arakelov 度下界，正文在所列秩与度量条件下改进了误差项。 [读本](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.17) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/DegBoundOfClaimNumbers.lean#L9)

**价值／趣味**　次数达到由像决定的阈值时，Chen 的定理 4.8 给出对称幂坐标商关于商度量的斜率界。伴随估计用覆盖的秩比例和格的度量条件，在指定次数控制尖点截面格。除去 Chow 因子后，剩余因子的次数至多为 $`\ell(r_Z-q_Z)`$，其余短列的开销随列数增长。与目标格比较的开销按全秩计入。 [对照文献](https://webusers.imj-prg.fr/~huayi.chen/Recherche/effunifI.pdf#page=22)

#### 有限截断下全旗簇的算术高度

**数学陈述**　在规定 CM 型的相容好水平整模型上，取满足间距条件 $`g`$ 的整权，各项可为正、零或负。截断满足 $`B+1\gt4fN^2(1+\lVert u\rVert_\infty/g)`$ 时，以分量体积加权的算术平均高度下界为 $`-C(\Lambda_B\lVert u\rVert_1+q\sum_\tau\Delta_\tau)`$。

**合理性依据**　Lean 证明所述 CM 数域及相容整模型上的高度界，正文给出经典 CM 情形的自然语言证明。 [读本](https://adjoint-functor.github.io/theta-periods-to-rh-reader/reading-guide.pdf#nameddest=inventory.18) · [Lean](https://github.com/TomasOrtega/RH/blob/a6ac91a412dcbaab31801355ec5707024a71bf65/extracted/lean/src/Development/AutomorphicSpectrum/Proofs/GeometryProofs/FullIntersectionGoodLevel.lean#L18-L45)

**价值／趣味**　若同一截断对两组权都适用，把一个嵌入处的各权同时加上同一个整数，权间距和几何次数保持不变。平均高度增加一项带符号的全行列式贡献，所以估计也计入各权的绝对值。纳入另一个好素数时，整旗随之改变。Bruinier 与 Howard 的定理 8.6.1 计算固定的带度量 Hodge 线丛的算术体积。 [对照文献](https://arxiv.org/pdf/2105.11274v3#page=117)

## 重新编译 PDF

在本目录运行 `python build.py`，即可将 `tex/article.tex` 编译为 `reading-guide.pdf`。需要 Python 3.9 或以上版本，以及配有 XeLaTeX、Libertinus、`libertinust1math` 和 PGF/TikZ 的 TeX Live。

## 许可与署名

论文和证明图的后续修订将发布在 `main` 分支。引用本阅读版首版时，请著录为 *From Theta Periods to the Riemann Hypothesis*, by the Theta Periods to RH Reading Edition contributors（2026 年 11 月 22 日）。[首版（2026 年 11 月 22 日）](https://github.com/adjoint-functor/theta-periods-to-rh-reader/tree/v2026.11.22)

本阅读版的原创论文、TeX 源文件和图表、`README.md` 与 `AGENTS.md` 的说明文字，以及 `proof-map.html` 中 `proof-data` 数据块里的数学证明图与索引内容，采用知识共享署名 4.0 国际许可协议（CC BY 4.0）。`build.py` 中的原创代码、静态入口页 `index.html` 及证明图查看器的 HTML、CSS 和 JavaScript 实现采用 MIT 许可证。[CC BY 4.0 许可原文](LICENSES/CC-BY-4.0.txt) · [MIT 许可证](LICENSES/MIT.txt)

上述许可适用于贡献者有权许可的原创材料。第三方来源、引文和字体仍适用各自的权利与许可条款。[许可范围](LICENSE)
