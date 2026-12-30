# DKPAbsorberBarrier: Complete Resolution of Delcourt–Kelly–Postle Conjecture 11.3 in Lean 4

A standalone Lean 4.37.0 and Mathlib formalization for the paper [*The Absorber Density of Cliques*](../paper/paper.pdf) by James Kurz (`james.kurz@gmail.com`, [ORCID 0009-0005-1784-7675](https://orcid.org/0009-0005-1784-7675)).

## Verify the Lean Proof in One Command

```bash
git clone https://github.com/jameskurz-personal/clique-absorber-density.git
cd clique-absorber-density/lean
./verify_all.sh
```

| Gate | What runs | What it establishes |
| :--- | :--- | :--- |
| 1. Sources | Comment-stripped scan across all 28 library, challenge, and audit files | Lean 4.37.0 is pinned. Every file begins with `module`. Zero `sorry`, `axiom`, `admit`, or `native_decide` across all 27 built proof files. `PalomarChallenge.lean` imports only Mathlib and holds exact 24 open theorem stubs. `PalomarSolution.lean` is pure term-mode (`0 by/sorry/private/native_decide`). |
| 2. Build | `lake build --wfail` and `lake build PalomarChallenge` | All 27 proof-side modules compile cleanly from source with zero warnings and zero errors. |
| 3. Kernel replay | `lake env leanchecker -v DKPAbsorberBarrier PalomarSolution Audit` | The Lean kernel independently replays and accepts all 27 built modules from compiled `.olean` files. |
| 4. Axioms | `lake env lean Audit.lean` + `tools/AxiomSweep.lean` | All 203 named declarations in `Audit.lean` and all 4,086 project constants (38,272 reachable constants including Mathlib and core) depend strictly on `[propext, Classical.choice, Quot.sound]`. |
| 5. Statements | `tools/KernelCompare.lean comparator_dkp_absorber_barrier.json` | All 24 flagship theorem types and all 19 transparent definitions (type and value) in `PalomarSolution.lean` match `PalomarChallenge.lean` with 0 mismatches. |

The package contains 27 built `module`-headed proof-side files (`41,796` lines: 24 core modules totaling `40,991` lines, `DKPAbsorberBarrier.lean` at `38` lines, `PalomarSolution.lean` at `295` lines, and `Audit.lean` at `472` lines) plus the separately compiled 297-line Mathlib-only `PalomarChallenge.lean` statement stub (`42,093` lines across 28 files), alongside the two standalone verification runners in `tools/`. Logs are written to `.lake/verify/`. From the repository root, `./verify_all.sh` runs both the Python suites and this 5-gate Lean audit.

**Requirements:** [elan](https://github.com/leanprover/elan), `git`, and Python 3. Prebuilt Mathlib `.olean` files are fetched via `lake exe cache get`. On a 6-core machine with cached Mathlib, all 5 gates complete in roughly 2 minutes.

| Option | Use |
| :--- | :--- |
| `--skip-build` | Repeat Gates 1 and 3–5 on an existing build after Lake confirms the build matches the sources |
| `--keep-build` | Build incrementally instead of clearing `.lake/build` first |
| `--build-only` | Stop after Gate 2 (used by CI to split build and audit jobs) |
| `--jobs N` | Limit build and kernel-replay threads |

## Five-Minute Statement Check

The kernel guarantees that every proof is valid. To verify that the formal statements match Delcourt–Kelly–Postle Conjecture 11.3, inspect [`PalomarChallenge.lean`](PalomarChallenge.lean), which imports only Mathlib and carries intentional `sorry` proofs so nothing in it depends on this library.

1. **Simple graphs, $K_q$-decompositions, and absorbers.** See [`cliqueEdges`](PalomarChallenge.lean#L39), [`IsKqDecomp`](PalomarChallenge.lean#L51), [`IsKqDivisible`](PalomarChallenge.lean#L59), and [`IsKqAbsorber`](PalomarChallenge.lean#L65). A finite simple graph is represented by its edge set `E : Finset (Finset V)` with every edge of cardinality 2, and a $K_q$-absorber for $(E_L, V_L)$ has independent root set $V_L$, edge set $E_A$ disjoint from $E_L$, and $K_q$-decompositions of both $E_A$ and $E_A \cup E_L$.
2. **Rooted $2$-density and $d_{\mathrm{abs}}(K_q)$.** See [`DensLe`](PalomarChallenge.lean#L104), [`Admissible`](PalomarChallenge.lean#L108), and [`dAbs`](PalomarChallenge.lean#L116):

```lean
noncomputable def dAbs (q : ℕ) : ℝ := sInf {r | Admissible q r}

theorem dAbs_eq_all_q (q : ℕ) (hq : 3 ≤ q) : dAbs q = (q : ℝ)
theorem admissible_gt_all_q {q : ℕ} {r : ℝ} (hq : 3 ≤ q) (h : Admissible q r) : (q : ℝ) < r
theorem admissible_q_add_eps {q : ℕ} (hq : 3 ≤ q) {ε : ℝ} (hε : 0 < ε) :
    Admissible q ((q : ℝ) + ε)
```

Together these state that for every integer $q \ge 3$, $d_{\mathrm{abs}}(K_q) = q$, every admissible density satisfies $r > q$ strictly (non-attainment), and every $r = q + \varepsilon$ ($\varepsilon > 0$) is admissible.

## From Theorem to Declaration

All 24 flagship statements live in namespace `PalomarDKPAbsorberBarrier` inside [`PalomarChallenge.lean`](PalomarChallenge.lean) and are discharged by pure term-mode forwarding in [`PalomarSolution.lean`](PalomarSolution.lean).

| Paper Result | Core Module(s) | Declarations (`PalomarDKPAbsorberBarrier.*`) |
| :--- | :--- | :--- |
| Theorem 1 ($\forall q \ge 3,\ d_{\mathrm{abs}}(K_q) = q$, strict non-attainment) | `DAbsAllQ`, `UpperBoundAllQ`, `DAbsEndToEnd` | `dAbs_eq_all_q`, `admissible_gt_all_q`, `dAbs_ge_all_q`, `dAbs_le_all_q`, `admissible_q_add_eps` |
| Theorem 4 (Initial and arbitrarily tight $K_q$-absorbers) | `IntegralDecomp`, `InitialAbsorber`, `UpperBase`, `CylinderQ3`, `StarTransformer`, `AntiCliqueGe4`, `UpperBoundAllQ` | `exists_initial_kq_absorber`, `exists_dense_kq_absorber` |
| Theorems 2–3 (Sharp all-$q$ closed-trade bounds $e \ge q(v - 2)$) | `DAbsAllQ`, `TriangleBarrier`, `MultisetTradeBase`, `MultisetTradeQ4`, `MultisetTradeQ5`, `MultisetTradeQ5Close`, `BlockCutsQ6`, `ResidualDischargingQGe7` | `closed_kq_trade_sharp_bound_all_q`, `closed_k3_trade_euler_bound`, `closed_k4_trade_sharp_bound`, `closed_k5_trade_sharp_bound`, `closed_kq_trade_sharp_bound_six`, `closed_kq_trade_sharp_bound_ge_seven` |
| Theorem 3(1) (Mixed-trade stability gap, strict $q \ge 8$ gap, purity, parametric witnesses) | `TradeTrailsAndRank`, `ResidualQ6`, `BlockCutsQ6`, `ResidualDischargingQGe7`, `MixedTradeWitnesses`, `DAbsAllQ` | `closed_kq_trade_mixed_six`, `closed_kq_trade_mixed_ge_seven`, `closed_kq_trade_mixed_strict_ge_eight`, `closed_kq_trade_mixed_odd_ge_nine`, `closed_kq_trade_pure_of_lt_six`, `closed_kq_trade_pure_of_lt_ge_seven`, `closed_kq_trade_pure_of_lt_ge_eight`, `mixed_trade_witness_family`, `mixed_trade_witness_six`, `mixed_trade_witness_seven` |
| Theorem 2.3 (Doubling Reduction) | `Basic` | `doubling_reduction` |

Additional companion structural theorems in the 24 core modules (and audited in `Audit.lean`, 179 core declarations total) include `closedTrade_universal_density_bound`, `gridTrade_tightness`, `closedTrade_four_connected`, `splitGrid2_properties`, `four_separator_nontrivial_infinitesimal_flex`, `rigidity_patching_deficit_ge_six`, `exists_unrooted_counterexample_c6`, `master_v3_identity`, and `closedTrade_strict_gt_qv_of_no_v2_1`.

## Module Architecture

| Part | Modules in `DKPAbsorberBarrier/` | Content |
| :--- | :--- | :--- |
| Foundations & Doubling | `Basic`, `DAbsEndToEnd` | Exact DKP Definitions 1.7–1.10, active trade extraction, minimality iff edge-connectedness, bipartite circulant leaves $L(q, m)$, Doubling Reduction |
| Self-Contained Upper Bound ($d_{\mathrm{abs}}(K_q) \le q$) | `IntegralDecomp`, `InitialAbsorber`, `UpperBase`, `CylinderQ3`, `StarTransformer`, `AntiCliqueGe4`, `RankAndUpperBound`, `UpperBoundAllQ` | Wilson / Graver–Jurkat integral $K_q$-decomposition theorem, internal existence of initial $K_q$-absorbers with independent roots, triangular-cylinder absorbers ($q = 3$), bipartite-line-graph star transformers and merged $4$-degenerate layers ($q \ge 4$), concatenation, uniform order bound $C_2$ |
| Lower Bound: $q = 3, 4, 5$ | `TriangleBarrier`, `MultisetTradeBase`, `MultisetTradeQ4`, `MultisetTradeQ5`, `MultisetTradeQ5Close` | Combinatorial $2$-manifold Euler and girth barriers at $q = 3$; simultaneous multiset closed/open trade induction, twin-apex merges, and $q = 5$ pair-graph replacements |
| Lower Bound: $q \ge 6$, Mixed Gap & Assembly | `TradeTrailsAndRank`, `ResidualDischargingQGe7`, `ResidualQ6`, `BlockCutsQ6`, `MixedTradeWitnesses`, `DAbsAllQ` | $\mathbb{F}_p$-incidence-matrix rank bound, trail decompositions, residual-clique discharging ($q \ge 7$), block-graph cut demands ($q = 6$), strict $q \ge 8$ mixed gap, purity corollaries, parametric two-star-array witnesses, final assembly of `dAbs_eq_all_q` |
| Companion Structural Theorems | `UniversalBarrier`, `ConnectivityAndSplitGrid`, `MasterReduction` | Universal density barrier, edge-connected Grid Trade counts, $4$-vertex-connectivity, $2$-node Split-Grid trade with induced-$C_4$ separator, infinitesimal flexes and patching deficit, Master $V_{\ge 3}$ Identity |

## Scope

The Lean 4.37.0 package proves Delcourt–Kelly–Postle Conjecture 11.3 unconditionally for every integer $q \ge 3$ with zero external axioms or literature hypotheses, together with Grid Trade edge-connectedness (`gridTrade_tightness`), the exact induced-$C_4$ separator of the two-node Split-Grid (`splitGrid2_properties`), and full absorber connectivity of the $C_6 + 2 \mathrm{Oct}$ counterexample (`exists_unrooted_counterexample_c6`). Four companion remarks from the paper remain outside Lean:

- Corollary 5 (plugging `dAbs_le_all_q` into Theorems 1.11–1.12 of Delcourt–Kelly–Postle `arXiv:2402.17857`).
- Arbitrary Split-Grid networks $\mathrm{SG}_q(T)$ beyond the $2$-node case (`splitGrid2_properties`).
- Continuous rotation-flex families in $\mathbb{R}^q$.
- The $q \ge 7$ $6$-connected flexible trade extension.

Python checks selected finite examples in `../verify/`; Corollary 5 and continuous motions are proved on paper.

See [`formalization.yaml`](formalization.yaml) for machine-readable alignment metadata.
