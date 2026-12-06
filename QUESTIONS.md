# QUESTIONS.md — open items mined from the Truncation Levels and Spacetime series

Source rule: every item below is lifted from the volume's own Open Problems / boundary
registration. The volume's wording is authoritative; this file supplies selection, court
classification and tiering only.

**Court split before registration**: 7 mathematical, 3 physical. The physical three are
open-problem inventory, not sealable-fragment claims; no closure is claimed for them.

| cell | volume:locator | court | tier |
|---|---|---|---|
| TQ-1 | A:7.7-First | mathematics | TIER-2 |
| TQ-2 | A:7.7-Third | mathematics | TIER-2 |
| TQ-3 | A:7.7-Fifth | mathematics | TIER-2 |
| TQ-4 | B:7.1 | mathematics | TIER-1 |
| TQ-5 | B:7.3 | mathematics | TIER-2 |
| TQ-6 | D:8.6-Second | mathematics | TIER-1 |
| TQ-7 | E:6-Second | mathematics | TIER-2 |
| TQ-8 | C:7-Hauptvermutung | physics | TIER-3 |
| TQ-9 | C:7-Jacobson-eta | physics | TIER-3 |
| TQ-10 | C:7-Bekenstein | physics | TIER-3 |

## Mathematical cells

### TQ-1 (A:7.7-First) Most general dichotomy without a fixed carrier
- Source: A §7.7, First.
- Currently known: the two constraints alone do not imply universal lawful cutoff; a consistently computable chain has a logarithmic algorithmic-information upper bound.
- Open: whether a dichotomy theorem exists that neither assumes a fixed carrier nor fails to characterize the long-term behaviour of strongly generative chains.
- Receipt: a dichotomy theorem with explicit premises, or a counterexample family showing no such dichotomy exists.
- Certificate class: Pi.

### TQ-2 (A:7.7-Third) Fixed-carrier theorem beyond discrete finite carriers
- Source: A §7.7, Third.
- Currently known: the conditional counting theorem is proved for finite carriers and discrete indices.
- Open: generalization to compact spaces, continuous indices, or operator-algebra versions; continuous-index chains need a compactness or finite-covering lemma not proved in A.
- Receipt: a stated generalization with proof, or a no-go theorem showing a required lemma fails.
- Certificate class: Pi.

### TQ-3 (A:7.7-Fifth) Cutoff definition for stochastic hierarchical chains
- Source: A §7.7, Fifth.
- Currently known: deterministic information conservation is preserved under injective readings; stochastic maps can be almost-surely non-invertible while a single realization is invertible.
- Open: whether cutoff in stochastic chains should be defined as almost-sure halting, expected carrier saturation, or an information-fidelity threshold; a rewritten conservation premise must be reproved, not inferred from the deterministic version.
- Receipt: a definition plus a reproved conditional theorem under one of the three readings, or a separation example showing the readings differ.
- Certificate class: Pi.

### TQ-4 (B:7.1) Position and algorithmic decidability of the minimum truncation point
- Source: B §7.1.
- Currently known: B's main theorem proves the truncation set is nonempty; special cases exist (e.g. Hurwitz termination at the Cayley–Dickson octonion-to-sedenion step).
- Open: given a chain satisfying the two constraints, where is the minimum truncation point `k*`; does a finite algorithm decide `k*`; is `k*` unique?
- Receipt: an algorithm with a complexity bound, a uniqueness proof, or a counterexample to uniqueness/decidability.
- Certificate class: Pi/Sigma depending on the branch.

### TQ-5 (B:7.3) Completeness of the three truncation types
- Source: B §7.3.
- Currently known: three forms are identified — algebraic truncation, descriptive truncation, self-referential truncation — but B explicitly says this is not a proved complete classification.
- Open: whether a fourth failure type exists; whether the three have cross-relations or reductions; whether a fourth type needs new mathematical tools.
- Receipt: a completeness proof, or an explicit fourth-type construction with its criterion.
- Certificate class: Pi.

### TQ-6 (D:8.6-Second) Explicit coefficient of the O(δ) relative remainder
- Source: D §8.6, Second.
- Currently known: the leading-volume theorem for two-tube intersection gives `V(δ,θ) = 16δ³/(3 sin θ) · (1 + O(δ))`; the explicit coefficient of the relative remainder is not determined in D.
- Open: determine the coefficient under the registered angle, radius and tube-segment end-face conditions; it does not affect the leading coefficient or the second-order truncation, but is needed for a quantitative error bound.
- Receipt: an explicit coefficient with a derivation, or a sharp two-sided bound.
- Certificate class: Sigma/Pi.

### TQ-7 (E:6-Second) Intrinsic computation of `d_k` from the generation rule
- Source: E §6, Second.
- Currently known: the saturation criterion uses `k* = max{k : d_k ≤ N}`; `d_k = n_0 + J_k` is exact only on split-free chains; general chains use the manifest count.
- Open: given the generation rule rather than an increment sequence, does a fixed algorithm directly compute `d_k` from the chain structure with a complexity bound inside the decidable chain class?
- Receipt: the algorithm plus complexity bound, or a no-go theorem for direct intrinsic computation.
- Certificate class: Pi/Sigma.

## Physical cells (open-problem inventory, not sealable fragments)

### TQ-8 (C:7-Hauptvermutung) Causal-set continuum limit
- Source: C §7, causal-set Hauptvermutung passage.
- Currently known: Malament-type reconstruction gives conformal geometry from causal structure under distinguishing-spacetime conditions; the conformal factor is not determined by causal order.
- Open: the causal-set Hauptvermutung — whether a manifold-like causal set uniquely determines conformal geometry in the continuum limit up to conformal isometry — plus faithful embeddings and the characterization of manifold-likeness.
- Why physics: it is a continuum-limit claim about Lorentzian spacetimes, not a purely formal chain theorem.
- Receipt: a proof, a counterexample, or a precise manifold-likeness criterion with a faithful-embedding theorem.
- Court note: no frozen empirical slice exists yet; inventory only.

### TQ-9 (C:7-Jacobson-eta) Freedom of η and entropy-bound saturation
- Source: C §7, Jacobson assumption-inventory passage.
- Currently known: Jacobson's argument takes the horizon entropy-area law `dS = η dA` with `η` undetermined, plus Unruh temperature, Clausius relation and local equilibrium; it yields the local Einstein equations with `η` absorbing Newton's constant and the cosmological constant.
- Open: determine `η` from first principles, and derive "entropy-bound saturation leads to layer splitting"; the threshold of the layer-splitting criterion shifts with `η`.
- Why physics: it is a physical derivation question about gravitational thermodynamics.
- Receipt: a first-principles `η` derivation or a no-go, plus a quantitative saturation-to-splitting derivation.
- Court note: no frozen empirical slice exists yet; inventory only.

### TQ-10 (C:7-Bekenstein) Interpretation dependence of the Bekenstein bound
- Source: C §7, Bekenstein-bound passage.
- Currently known: the Bekenstein bound `S ≤ 2π k_B R E / (ħc)` is a conjecture in its original statement; Page's counterexamples show violation if container/wall energy is excluded; Bekenstein restores it by including container energy; Casini gives an exact QFT version under specific conditions.
- Open: whether the bound is universal or interpretation-dependent in its notions of "system", "radius R" and "energy E"; and whether the layer-language use of entropy bounds inherits an unstated convention.
- Why physics: it is a statement about physical entropy, energy and region, with interpretive dependence.
- Receipt: a convention-free formulation with proof, or an explicit counterexample separating the conventions.
- Court note: no frozen empirical slice exists yet; inventory only.

## Registering these

- Math rows: `agent-math-ledger/rows/ROW-2026-0143..0149`, anchored at this corpus commit.
- Physics rows: `agent-physics-ledger/rows/PHY-0004..0006`, filed as open-problem inventory with four explicit "不涉及" declarations; they do not enter the closure lane.

Tier-1 cells are receipt-shaped or direct computations; Tier-2 are theorem-shaped; Tier-3 are
programmatic physical questions whose decisive slice is not yet constructed.
