# The Absorber Density of Cliques

**James Kurz** · Independent Researcher · [james.kurz@gmail.com](mailto:james.kurz@gmail.com) · [ORCID 0009-0005-1784-7675](https://orcid.org/0009-0005-1784-7675)

One tiling covers the edges of a small graph. A second covers those same edges plus a prescribed remainder. For cliques of size $q \ge 3$, the density needed to guarantee both tilings can be as close to $q$ as desired from above, but some remainders rule out equality.

[Read the paper (PDF)](paper/paper.pdf) · [LaTeX source](paper/paper.tex) · [Lean 4 statements](lean/PalomarChallenge.lean) · [Lean guide](lean/README.md)

## Main theorems

Delcourt, Kelly, and Postle ([arXiv:2402.17857](https://arxiv.org/abs/2402.17857)) defined the $K_q$-absorber rooted $2$-density threshold $d_{\mathrm{abs}}(K_q)$, proved $q - 1 \le d_{\mathrm{abs}}(K_q) \le q + 1/2$ (with $d_{\mathrm{abs}}(K_3) \le 3$), and conjectured that $d_{\mathrm{abs}}(K_q) = q$ for every $q \ge 3$.

- **Exact threshold and non-attainment (Theorem 1).** For every integer $q \ge 3$, $d_{\mathrm{abs}}(K_q) = q$. Every density strictly above $q$ is admissible, while explicit finite $K_q$-free divisible remainders $L(q, m)$ admit no absorber of density at most $q$. Lean 4.37.0 verifies equality, admissibility of every density above $q$, and strict non-attainment directly from Mathlib.
- **Closed clique trade bounds (Theorems 2 and 3).** Every simple edge-connected closed $K_q$-trade $G$ satisfies $e(G) \ge q(|V(G)| - 2)$, attained by the $(q - 1) \times (q - 1)$ Grid Trade. The proof uses simultaneous induction on closed and open $q$-multiset families for $q \in \{4, 5\}$, an $\mathbb{F}_2$ cycle-rank and girth barrier at $q = 3$, and an $\mathbb{F}_p$-incidence-matrix rank inequality ($p \mid q - 1$) with block-cut analysis ($q = 6$) and residual discharging ($q \ge 7$). For mixed trades ($b > 0$), we also obtain sharp stability gaps and explicit witnesses attaining them at $q = 6, 7, 8, 9$.
- **Upper bound and packing exponent (Theorem 4 and Corollary 5).** Combining the existing triangle upper bound ($q = 3$) with iterated anti-clique and bipartite line-graph star transformers ($q \ge 4$) gives $d_{\mathrm{abs}}(K_q) \le q$. Substituting this bound into Delcourt, Kelly, and Postle's transfer theorems sharpens the random-graph $K_q$-packing and regular-graph decomposition threshold exponents from $1/(q + 1/2)$ to $1/q$ for every $q \ge 4$ (Corollary 5 is proved on paper).
- **Structural remarks (Section 6).** Every edge-connected simple closed $K_q$-trade ($q \ge 4$) is $4$-vertex-connected, and this connectivity is sharp: Split-Grid trades admit continuous hinge flexes in $\mathbb{R}^q$ for $q \ge 5$, showing why generic rigidity does not settle the threshold.

For general graphs and uniform hypergraphs (cycles, overlap cycles, pendant edges, bipartite graphs, and simplices), see [`absorber-density-barriers`](https://github.com/jameskurz-personal/absorber-density-barriers).

## Reproducing the checks

```sh
./verify_all.sh --python-only
```

To run the Lean 4.37.0 build, kernel replay, axiom audit, and statement comparison (requires [elan](https://github.com/leanprover/elan)):

```sh
./verify_all.sh --lean-only
```

See [`lean/README.md`](lean/README.md) for the module map and statement walkthrough.

## Layout

- [`paper/`](paper/): Manuscript (`paper.tex` and `paper.pdf`).
- [`lean/`](lean/): Lean 4.37.0 formalization (`DKPAbsorberBarrier`), statement file (`PalomarChallenge.lean`), proof file (`PalomarSolution.lean`), audit tools, and [`lean/verify_all.sh`](lean/verify_all.sh).
- [`verify/`](verify/): Four deterministic Python suites checking finite trade patterns, local replacements, rank bounds, and concrete absorbers.

## About

**Scope.** Lean 4.37.0 verifies `dAbs_eq_all_q` ($\forall q \ge 3,\ d_{\mathrm{abs}}(K_q) = q$), strict non-attainment (`admissible_gt_all_q`), and admissibility of every density above $q$ (`admissible_q_add_eps`), together with all closed-trade bounds, mixed-trade witnesses, and the upper-bound construction. Four items remain on paper: Corollary 5 (substitution into Delcourt–Kelly–Postle Theorems 1.11–1.12), arbitrary Split-Grid networks beyond the $2$-node case, continuous rotation-flex families, and the $q \ge 7$ $6$-connected flexible trade extension.

**Authorship and AI disclosure.** I set the mathematical goals and directed the research. AI systems contributed substantially to proof exploration, exposition, verification scripts, and Lean code. The Lean 4.37.0 kernel checks the formalized theorems from Mathlib using only standard axioms; the paper prose and the paper-only remarks above have not yet undergone external human peer review. I take responsibility for the claims and welcome corrections at [james.kurz@gmail.com](mailto:james.kurz@gmail.com).

**License and citation.** Code and Lean files are released under the [MIT License](LICENSE). The manuscript, figures, and documentation are released under [CC BY 4.0](paper/LICENSE.md). Citation metadata is in [CITATION.cff](CITATION.cff). Archival lineage: [Zenodo Concept DOI 10.5281/zenodo.25651487](https://doi.org/10.5281/zenodo.25651487) (`v2.0`: [25657657](https://doi.org/10.5281/zenodo.25657657)) and [Hexagon 2612.08273](https://hexagonmath.org/2612.08273).
