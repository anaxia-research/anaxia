<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/assets/anaxia-hero.png">
  <img src="docs/assets/anaxia-hero.gif" alt="anaxia. Mathematical research with exact certificates." width="100%">
</picture>

<p align="center">
  <b>English</b> · <a href="docs/i18n/README.hi.md">हिन्दी</a> · <a href="docs/i18n/README.bn.md">বাংলা</a> · <a href="docs/i18n/README.es.md">Español</a> · <a href="docs/i18n/README.fr.md">Français</a> · <a href="docs/i18n/README.zh-CN.md">简体中文</a>
</p>

# anaxia

anaxia is the research engine of the [eBLLM](https://github.com/anaxia-research/eBLLM) project, built and maintained by **Deep Bhattacharjee**. It keeps every construction as a route with its input, its output and the obligations it must discharge, and checks finite statements in exact rational arithmetic. Its three main programmes are the **Yang–Mills mass gap**, the **Hodge conjecture** and the **Riemann hypothesis**.

[Main programmes](#main-programmes) · [Bhattacharjee constructions](#bhattacharjee-constructions) · [New mathematics and the conjectures it serves](#new-mathematics-and-the-conjectures-it-serves) · [Get started](#get-started) · [Research radar](#research-radar) · [eBLLM](https://github.com/anaxia-research/eBLLM)

[![Workspace checks](https://github.com/anaxia-research/anaxia/actions/workflows/checks.yml/badge.svg)](https://github.com/anaxia-research/anaxia/actions/workflows/checks.yml) [![Research radar](https://github.com/anaxia-research/anaxia/actions/workflows/research-radar.yml/badge.svg)](https://github.com/anaxia-research/anaxia/actions/workflows/research-radar.yml)

## Main programmes

| Programme | Paper | Formal checks | What the paper proves | What is still open |
| --- | --- | --- | --- | --- |
| Yang–Mills existence and mass gap | [Proof of the Yang–Mills Gap from a Finite-Volume Bound](https://doi.org/10.20944/preprints202611.1282.v3) (Preprints 202611.1282) | [4y-m](https://github.com/anaxia-research/4y-m) | A mass gap for four-dimensional SU(2) Yang–Mills theory in every Wightman continuum limit along the asymptotic-freedom tuning, from one pressure bound on one box of fixed physical size; the bound itself on the strong-coupling side and on part of the first strip | The bound on the rest of the first strip, 1/3 < β ≤ 0.600203, which is reduced to the linked polymers with two meeting points |
| Hodge conjecture | [Hodge Conjecture for Abelian Varieties and Algebraic Weil Classes](https://doi.org/10.20944/preprints202602.0462.v8) (Preprints 202602.0462) | [fermat-hodge-](https://github.com/anaxia-research/fermat-hodge-) | Hodge classes on powers of K3 surfaces and abelian varieties reduced to two statements (F2) and (F3′); the Bhattacharjee mirror criterion: a mirror stamp at one CM point gives every Weil class on abelian sixfolds of Weil type | The construction of a mirror stamp, and (F3′) |
| Riemann hypothesis | [Proof of the Riemann, Generalized Riemann and Extended Riemann Hypotheses over ℚ<sup>cm</sup>](https://doi.org/10.20944/preprints202606.1350.v7) (Preprints 202606.1350) | [liouville-energy-rh](https://github.com/anaxia-research/liouville-energy-rh) | RH and GRH for Dirichlet L-functions through the window theorem of L. Alpöge's announced Lean 4 formalisation, written out in full; the extended Riemann hypothesis for abelian fields and for Hecke and Artin L-functions of totally real and CM fields | The extended Riemann hypothesis for every number field |

Each paper states which of its steps are theorems and which are hypotheses. The Lean repositories check the arithmetic and the finite combinatorics of the papers, report their axioms, and name each theorem in the tables below.

## Bhattacharjee constructions

Every row below is a construction of Deep Bhattacharjee used in one of the papers. "Origin" says whether the idea is his own or whose idea he started from. "Lean" gives the theorem names, or says that the construction is new mathematics that is proved in the paper and not formalised.

### Yang–Mills mass gap · [paper](https://doi.org/10.20944/preprints202611.1282.v3) · [Lean](https://github.com/anaxia-research/4y-m)

| Author | Construction | How it is built | Origin | Lean | Aimed at |
| --- | --- | --- | --- | --- | --- |
| Deep Bhattacharjee | Bhattacharjee's quasi-heat flow (Appendix P) | Follows the spin coefficients of the Wilson weight as the coupling moves, by a diffusion on the spins with a wall below spin 0; a heat flow in form and its reverse in effect, carrying the smooth weights of strong coupling to the rough weights of weak coupling | His own; the form is that of the heat flow on SU(2) | `YangMills.QuasiHeatFlow.quasi_heat_flow`, `YangMills.QuasiHeatFlow.clebsch_gordan_wall`, `YangMills.QuasiHeatFlow.leak_sum`, `YangMills.QuasiHeatFlow.heat_damps`; the smearing kernel and the transfer functor: New mathematics, not formalised in Lean; proved in the paper | Weak coupling, where the gap is still open |
| Deep Bhattacharjee | Quasi-Lee–Yang zeros | The vortex fugacity, the nodes and antinodes of the Lee–Yang circle, a knotted vortex tube bounding a solid trefoil, and the conditions Z\* and +Z\* that turn the one-cube datum into zero-free regions of the complex coupling | After the Lee–Yang circle theorem | `YangMills.QuasiLeeYang.stack_on_line`, `YangMills.QuasiLeeYang.vieta_norm` | Zero-free regions, the one-cube datum |
| Deep Bhattacharjee | Bhattacharjee's surgery | A closed polymer is read as a surface; where it touches itself along a link it is cut, and the seam factor 2<sup>m</sup>/(m+1)! of the Haar measure pays for the cut | His own invention | `YangMills.Surgery.c_submul`, `YangMills.Surgery.seam_prod`; the pairing bound and the lift to one more dimension: New mathematics, not formalised in Lean; proved in the paper | The first strip, reduced to the polymers the surgery does not separate |
| Deep Bhattacharjee | Bhattacharjee's gluing of pieces | A self-touching surface is read through the region it bounds, split into small pieces and glued back with a weight at each cut that depends only on its size | His own refinement of the surgery | `YangMills.Gluing.seam_count`, `YangMills.Gluing.link_count` | Fat and thin self-touching surfaces |
| Deep Bhattacharjee | Stars and dense sites | The 24 plaquettes at a site, their partitions into triangles of signed unit vectors, and the minimal dense supports | His own | `YangMills.DenseSites.triangle_partitions`, `YangMills.DenseSites.partial_star_min` | The second rung |
| Deep Bhattacharjee | Seam paying, three sheets, corner graphs, cut and tree of pieces | An exploration in which each new seam pays for itself; the corner graphs at a site where seams meet; the cut at the seams away from a meeting point, with the pieces hung on a tree | His own | `YangMills.SeamPay.phi_le_one`, `YangMills.ThreeSheets.sixcycle_total`, `YangMills.MeetingPoint.seam_component`, `YangMills.AllMeet.four_over_eta`, `YangMills.MeetingNodes.nodes_iso` | Polymers with one meeting point |
| Deep Bhattacharjee | Bhattacharjee's junction split | Two loops crossing at two junctions part into two closed curves at most half a loop apart; blocks with a meeting point become hubs of the tree of pieces | His own | `YangMills.JunctionSplit.split_conds`, `YangMills.JunctionSplit.split_hub_mono` | Polymers whose blocks hold one meeting site |
| Deep Bhattacharjee | Residual route and the reverse force | A longer base box pays for the polymers that wrap around it; one step of the orbit is split into a doubling and a passage through the couplings | His own | `YangMills.LongBaseBox.wrap_long`, `YangMills.StepEnergy.width_bound` | The orbit bound at the end of the first strip |
| Deep Bhattacharjee | Surface patches and continuation by cubes | Character formula for an orientable patch with boundary loops; cube moves multiply the weight by a fixed factor | His own | `YangMills.CubeContinuations.family1` | Near-dense supports |
| Deep Bhattacharjee | Two static sources and the flux sheet | The flux between two Polyakov loops written as a background chain plus a closed ripple, compensated against a centre vortex | His own | `YangMills.TwoSources.compensation_final` | Confinement of static sources |
| Deep Bhattacharjee | Bhattacharjee's level matching (Appendix R) | A matching of the levels of a cube with those of its blocked image, with remainder ε, gives Tr A<sup>2m</sup> ≤ e<sup>ε</sup> Tr B<sup>m</sup> | His own | `YangMills.ClosureConjecture.matched_trace` | The refinement bound (R) |
| Deep Bhattacharjee | Bhattacharjee's mirror inequality | Reflection positivity through a plane between two halves of a torus compares boxes of different lengths at one coupling | After Osterwalder–Seiler reflection positivity | `YangMills.Mirror.mirror_sq` | Comparison of box lengths |
| Deep Bhattacharjee | Bhattacharjee's torch | The incompatible polymers of a closed polymer bounded by a partition function instead of an exponential | After the Fernández–Procacci criterion | `YangMills.FenceFlow.fp_target`; its application to the first step: New mathematics, not formalised in Lean; proved in the paper | The far second meeting point |
| Deep Bhattacharjee | Bhattacharjee's perforated grid | The hyperplanes between two meeting points are a grid and the support passes through its holes along cycles | His own | `YangMills.FenceFlow.section_weights`; the sections lemma: New mathematics, not formalised in Lean; proved in the paper | The far second meeting point |
| Deep Bhattacharjee | Bhattacharjee's fence flow | The fence between the exactly weighed part and the rest is pushed outward while that shortens it, and stops at a neck | After Perelman's curve shortening and his cutting of the Ricci flow at necks | `YangMills.FenceFlow.fence_submodular`, `YangMills.FenceFlow.exists_block` | The far second meeting point |
| Deep Bhattacharjee | Bhattacharjee's neck surgery | The support is cut at a thin neck and each side is capped by one plaquette, leaving two supports with one meeting point each | After Perelman's Ricci flow with surgery | `YangMills.NeckSurgery.size_bound`, `YangMills.NeckSurgery.one_point_parts` | The far second meeting point |
| Deep Bhattacharjee | Bhattacharjee's slide | At a free slab between the meeting points the plaquettes crossing it are removed and the right part is shifted back | His own | `YangMills.Slide.slide_saves`; closedness of the slid support: New mathematics, not formalised in Lean; proved in the paper | The far second meeting point |
| Deep Bhattacharjee | Bhattacharjee's forced size | Two seams meeting at two sites force a support of at least max(26, 4r) plaquettes | His own | New mathematics, not formalised in Lean; proved in the paper, with an integer programme in the supplementary files | The far second meeting point |
| Deep Bhattacharjee | Bhattacharjee's discovering exploration | Each candidate weighs 1/B instead of 1/5 below the end of the strip, and a declared meeting point is paid by a hub factor | His own | New mathematics, not formalised in Lean; proved in the paper, computed with the scripts in the supplementary files | The far second meeting point |

### Hodge conjecture · [paper](https://doi.org/10.20944/preprints202602.0462.v8) · [Lean](https://github.com/anaxia-research/fermat-hodge-)

| Author | Construction | How it is built | Origin | Lean | Aimed at |
| --- | --- | --- | --- | --- | --- |
| Deep Bhattacharjee | Bhattacharjee bundles and the Bhattacharjee route | Koszul cubes of the 32 signed threefolds Z<sub>ζ</sub> in E<sub>0</sub><sup>6</sup>, stacked in towers; a perfect complex whose Chern character carries the Weil class and whose obstructions vanish deforms over the whole Weil family | Builds on Markman's secant sheaves and on the semiregularity map of Bloch and of Buchweitz–Flenner; the bundle at E<sub>0</sub><sup>6</sup> and the route are his | `Bhattacharjee.w6_from_bb`, `Bhattacharjee.not_w6_from_proved`, `Bhattacharjee.r_target_sixfold` | (F2): Weil classes on abelian sixfolds |
| Deep Bhattacharjee | Orbit transport | An exact equivalence of derived categories carries a complex with the right Ext² count to another abelian variety with the same property, so the deformation argument moves along the whole orbit | His own; uses Mukai's Fourier transform and Orlov's equivalences | `Orbit.orbit_from_bb`, `Orbit.rank_count` | (F2) |
| Deep Bhattacharjee | Pontryagin towers | Towers of Pontryagin products 𝒪<sub>Z</sub> ⋆ L<sup>t</sup> of the signed threefolds with powers of the polarisation, whose Chern character is 32t<sup>6</sup>(α + ᾱ) | His own; uses the Pontryagin product on abelian varieties and Mukai's Fourier transform | `Towers.rr_line_tower`, `Towers.rr_tower_tower`, `Towers.page_values` | (F2) |
| Deep Bhattacharjee | Survival inequality and the two theta edges | For any convolution of the 260 pieces with Ext² of the right size, χ(E,E) = 41048 and the low Ext groups twisted by Pic<sup>0</sup> must satisfy one linear inequality | His own | `Survival.survival_bound`, `Survival.two_theta` | (F2) |
| Deep Bhattacharjee | Support bound | The groups of degree two of a convolution bounded from below by where they sit, since the differential joins two blocks only along paths of the gluing graph | His own | `Support.support_bound`, `Support.row_three` | (F2) |
| Deep Bhattacharjee | Bhattacharjee mirror stamps and the mirror criterion | A complex fixed by the inversion ι up to its mirror, whose obstructions lie in the part that ι reverses; such a stamp at one CM point gives every Weil class on the family | His own, from his symmetry matrix M<sup>a,b,…,n</sup> and its mirror M<sup>n,…,b,a</sup> | `Mirror.w6_from_mirror_stamp`, `Mirror.w6_from_symmetric_bundle`, `Mirror.no_w6_without_stamp` | (F2) and the Hodge conjecture for abelian varieties; the stamp itself is not yet constructed |
| Deep Bhattacharjee | Symmetric deformation lemma | An ι-invariant Kuranishi construction whose obstruction map is equivariant | His own; uses the deformation theory of Buchweitz–Flenner and Pridham | New mathematics, not formalised in Lean; proved in the paper | (F2) |
| Deep Bhattacharjee | The mirror matrix | M(t) = P(t)⊗P(t)⊗P(t), the circulant matrix of Ext Poincaré polynomials of the 32 signed threefolds, with its spectrum | His own | `Mirror.eigenvalues`, `Mirror.closed_trace`, `Mirror.dims_signed`, `Mirror.row_sums` | (F2) |
| Deep Bhattacharjee | Fixed-point formula for the mirror Euler characteristic | χ<sub>ι</sub> counted over the 4096 points of 2-torsion, with each threefold paired to its partner of opposite sign | His own; after the Lefschetz fixed-point formula | `Mirror.chi_iota_260`, `Mirror.partner_reverses_sign`, `Mirror.sign_free_on_two_torsion` | (F2) |
| Deep Bhattacharjee | Mirror survival inequality and the demands on a stamp | χ + χ<sub>ι</sub> ≤ 4 dim Hom<sub>+</sub> + 228, and the five orbits a stamp must meet | His own | `Mirror.mirror_survival`, `Mirror.demands`, `Mirror.five_orbits` | (F2) |
| Deep Bhattacharjee | Units on the Weil plane | Over ℚ(i) only ±1 can be imposed on the Weil plane; i reverses it, the Eisenstein units fix it | His own | `Mirror.i_reverses_weil`, `Mirror.eisenstein_units_fix_weil` | (F2) |
| Deep Bhattacharjee | One threefold and its image under the units | A Plücker-coordinate argument: no complex built from Z, [i]Z and line bundles has polarised shape | His own | `Cancellation.iorbit_signs`, `Cancellation.pluecker_terms` | (F2): a stamp needs two unit orbits of threefolds |
| Deep Bhattacharjee | Order of the cancellation | In the Künneth model of the three surfaces, block degrees and an excess count along closed paths show that the mixed obstructions of a threefold piece are cancelled only by products of order at least six through at least four line bundles | His own; uses homotopy transfer of A∞-structures | `Cancellation.no_short_line_path`, `Cancellation.six_four`; the block-degree lemma: New mathematics, not formalised in Lean; proved in the paper | (F2): says what the stamp must compute next |
| Deep Bhattacharjee | Mirror matrix in every dimension; Eisenstein mirror matrix | Closed forms for the Ext groups of the signed n-folds on E₀^{2n}, and the circulant over ℚ(√−3) | His own | `Cancellation.alln_table`, `Cancellation.alln_chi`, `Cancellation.eisenstein_chi` | (F2) in dimension 2n |
| Deep Bhattacharjee | The first-order obstruction as a product | On an abelian variety the obstruction of a complex along a deformation is the product of a central twist class and a translation class; a stamp satisfies nine quadratic relations; twists act trivially between pieces of different levels | His own | `Product.factor_matches_kappa`, `Product.mixed_nonzero`, `Product.level_rule` | (F2): reduces the stamp's cancellation to products of theta functions with their derivatives |
| Deep Bhattacharjee | Staircases | The line bundles of a stamp contain disjoint staircases L^{l_1}[s], L^{l_2}[s+1], … with increasing exponents and Σ(r−2) ≥ 2; in the open arrangements of eight this fixes the paths on which the products must be computed | His own | `Staircase.all31_pass`, `Staircase.a8_stairs`, `Staircase.segment_count` | (F2): locates the remaining computation |
| Deep Bhattacharjee | Consequences of each half | What AB, (CM), (F3′) and both imply: the conjecture for Hilbert schemes and generalised Kummer varieties of abelian surfaces, Tate and standard conjectures for abelian varieties over finite fields, absolute Hodge classes, standard conjectures in characteristic zero | Uses theorems of Milne, Deligne, André, Voisin | `Consequences.from_ab`, `Consequences.from_f3p`, `Consequences.from_both` | Implications, conditional on the named hypothesis |
| Deep Bhattacharjee | The Bhattacharjee ladder | The evaluation map from ∧*(H¹(O) ⊕ H⁰(T)) into the self-extensions of a complex is a ring map; its ranks bound every Extᵏ, giving (1, 12, 57, 112, 57, 12, 1) at E₀⁶; a simple stamp has χ ≤ −20, never −20 from threefolds and rank-zero line bundles; two target Chern characters, χ = −130 and −114 | His own | `Ladder.simple_bound`, `Ladder.never_twelve`, `Ladder.chi_values` | Necessary conditions on a stamp; the gluing that would build one is open |
| Deep Bhattacharjee | One twist is not enough | With all threefolds at one twist, at most nine line bundles and line-bundle shifts in five consecutive values, every threefold needs a staircase of five line bundles and all threefolds sit at one shift; the signed threefolds sit at two, so both targets above are excluded | His own | `OneTwist.passage`, `OneTwist.stairs_five`, `OneTwist.threefolds` | A stamp needs threefolds at several twists, more spread shifts, or ten line bundles |
| Deep Bhattacharjee | Two twists | 216 splits of the signed threefolds between two twists keep the polarised shape; with them the χ = −114 target passes the excess count through 768 falling paths | His own | `TwoTwist.T0_split`, `TwoTwist.falling_degrees` | The order-six products on the falling paths are open |
| Deep Bhattacharjee | The reciprocal mirror and the lamp | Serre duality is the reciprocal t ↦ 1/t of the mirror matrix; (F3′) for powers of K3 surfaces of Picard number 16 follows from one lamp stamp, a complex at one point of S × A with dim Ext² equal to the target rank (46 on S × B) | His own, with Varesco's theorem | `Reciprocal.palindromic`, `Reciprocal.double_transposition` | (F3′) at Picard number 16; the lamp stamp for Witt index one is open |
| Deep Bhattacharjee | The surface layer and the shape of the assembly | On E₀ × E₀ every line bundle is two oscillators or one oscillator and a flat direction, and the curves Γ(ζ) enter through Koszul cones; on each of the 768 falling paths a mixed component of the order-six operation is a sum of 42 · 12 = 504 products of three surface values, 2,322,432 terms in all, none excluded by the block-degree lemma; the values are not computed | His own | `Reciprocal.surface_counts`, `Reciprocal.assembly_counts` | the values of the 2,322,432 terms and the lamp stamp are open |
| Deep Bhattacharjee | One term on each falling path | With retractions chosen theta-stable and μ₄³-equivariant, the holomorphic representatives multiply as sections do and the homotopy kills them; with the lowest degrees of the Hom complexes and the vanishing Ext groups this leaves exactly one of the 504 tree terms in every mixed component on every falling path, the comb from the non-holomorphic step: 2,322,432 terms become 4,608; the symmetry gives selection rules but excludes no path | His own | `OneTerm.trees_count`, `OneTerm.single`, `OneTerm.characters` | the values of the 4,608 terms and the lamp stamp are open |
| Deep Bhattacharjee | The first surface factor | On a surface where the two threefold pieces share their curve, the factor with one homotopy is computed on the fourfold cover E₀ × E₀ → B, where L and O(Γ) become product bundles; it is not zero, with ranks 2, 12 and 15 on the entry, exit and fall classes (numerical, checked against the full retraction) | His own | `SurfaceFactor.cover_dims`, `SurfaceFactor.deck_constants` | the factors on surfaces where the curves differ by ±i, the factors with two homotopies, and the lamp stamp are open |
| Deep Bhattacharjee | Where the cancellation must happen | The closed paths of excess zero for the two-twist target have lengths 6, 7, 8 and 12; with a free choice of the projection at the root, every term on the paths of lengths 6 and 7 vanishes, so a gluing meeting the criterion must cancel the mixed obstructions through the paths of lengths 8 and 12 | His own | `ShortPaths.path_degrees`, `ShortPaths.root_split` | the paths of lengths 8 and 12 are not analysed; the target is neither excluded nor confirmed |
| Deep Bhattacharjee | What survives on the longer paths | Every rule available leaves at most 9 terms per mixed component on the paths of length 8 and at most 1297 on those of length 12, and no choice at the root removes them; so the two-twist target is neither excluded nor confirmed, and these are the terms a stamp must use | His own | `RootCorners.corner_table` | the surviving terms are not evaluated |
| Deep Bhattacharjee | A common real structure | σ(z, w) = (w̄, z̄) makes L and all four curves Γ(±1), Γ(±i) real at once, so one classical theta gauge on a fourfold cover handles every surface of the stamp, including those where the curves differ by ±i; the rotated-frame Landau model is built and tested | His own | `RealStructure.forms`, `RealStructure.sigma_preserves` | the surviving terms are not yet evaluated |
| Deep Bhattacharjee | The global matrix of the target | The mirror matrix extended to all forty pieces of the χ = −114 target, 32 twisted threefolds and 8 line bundles; its reciprocal t ↦ 1/t is itself, by Serre duality, and at t = −1 its entries add up to χ = −114 (blocks 2048, 0, −2162). Every gluing has the same χ, since gluing cancels Ext classes in pairs of adjacent degrees, so the gluing is decided by the surviving terms on the long paths and not by the matrix | His own | `GlobalMatrix.serre_surface`, `GlobalMatrix.blocks`, `GlobalMatrix.unglued_dims` | the surviving terms are not evaluated |
| Deep Bhattacharjee | Pairs of curves and the Koszul complexes between two curves | A symmetry fixing L permutes the four curves, so a pair is equal, opposite or in ratio ±i; on a fourfold cover with theta functions of characteristic (½,½) for Γ(±i) and descent by the deck group, the complex between two curves gives exactly the Ext groups the intersection numbers require (2|n| twice, 4, 2), also at n = −19, the falls of the target | His own | `PairsCurves.euler_terms`, `PairsCurves.sizes_stamp`, `PairsCurves.characteristic` | the perturbation corrections and the products of the surviving terms are not yet computed |
| Deep Bhattacharjee | The innermost edge on surfaces with curves in ratio ±i | The falls corrected by the perturbation lemma along the two-curve complex; m₂(fall, exit) is evaluation of the exit at the two intersection points of the curves, never zero and of rank exactly two; the innermost homotopy h′(fall · exit), computed at the twists of the target on both ±i surfaces, with D h′x = x − i′p′x to 2·10⁻¹⁶ | His own | `Innermost.degrees`, `Innermost.stamp_sizes` | the further edges of the comb and the root are not yet computed |
| Deep Bhattacharjee | The frequency test | His interference picture made precise: the μ₄ characters of the inputs (exits (2,1,2,1) on every surface; entries, falls and powers of ϑ, with the Koszul complexes linearised equivariantly) decide which terms can reach a component, as waves of different frequencies cannot cancel; every surviving term contains an exit and the exits carry every character, so no term is excluded and the cancellation splits into 4³ sectors | His own | `Frequencies.dimensions`, `Frequencies.exits_complete` | the amplitudes in each sector decide |
| Deep Bhattacharjee | The magic mirror matrix | His chessboard picture made precise: the mirror matrix over the group ring of (Z/4)³, every Ext class labelled by its frequency; it returns the mirror matrix at ξ = 1 and its mirror traces at ξ = −1, splits Ext² of the 32 signed threefolds into 64 sectors (even ones carry the 2784 symmetric classes), and defines the cancellation matrix whose image decides the target | His own | `Magic.specialisations`, `Magic.at_i`, `Magic.sector_sums` | bookkeeping: the entries of the cancellation matrix are not yet computed |
| Deep Bhattacharjee | The equivariant ladder | The Bhattacharjee ladder sector by sector under μ₄³: a G-equivariant simple stamp meeting the criterion has χ_ξ ≤ U_ξ in each of the 64 sectors (U_ξ zero on every sector with a coordinate 1, total −20). The χ = −114 target fails it with the Koszul structures (32 sectors over) and with twists constant on each family of eight threefolds (every twist of the line bundles fails on G[2]); otherwise χ_ι = 322 is forced and one family must break the cancellation at the points of order two | His own | `EqLadder.ladder_by_sector`, `EqLadder.natural_fails`, `EqLadder.iota_forced` | twists varying inside a family are not decided; non-equivariant stamps are not touched |
| Deep Bhattacharjee | The ladder and its bumps | His road-and-ladder picture made precise: the rungs are the 64 character blocks of the cancellation matrix; the 9 directions of the Weil family sit 2 + 2 + 2 on the rungs permuting (0,3,3) and 1 + 1 + 1 on those permuting (0,0,2), the last three flat for the principal polarisation, so six bumps on three rungs; row reduction of those blocks decides each bump. On the order-two subgroup an exact search in Walsh coordinates finds twists, varying inside every family, that pass all eight bounds | His own | `EqTwist.witness_meets_bounds`, `EqTwist.obstruction_sectors` | the full group of 64 bounds is undecided; the entries of the three blocks are not computed |
| Deep Bhattacharjee | The decisive terms on one path | On a path of length eight through four line bundles, exactly 2, 3, 3 decorated trees reach the three decisive blocks of the cancellation matrix, each a product of three surface factors; the second homotopy edge on the surface where the curves differ by i is computed | His own | `Decisive.decisive_degrees` | the entry step needs a model with flat directions; the numbers of the block are not yet computed |
| Deep Bhattacharjee | The third surface factor of one decisive term | Tracking Koszul corners and form degrees removes the block (3,3,0) from every path based at P; a model with flat directions makes each edge complex on a diagonal surface a tensor product of one-dimensional ones; the surface-3 factor of one surviving term of the block (3,0,3) is computed end to end and vanishes for staircases of powers of the theta function, by the reflection in the curve of the base piece | His own | `B3Factor.b3_degree`, `B3Factor.reflection_split` | the factors on the other two surfaces and the other trees of the block; no entry of the cancellation matrix is complete |
| Deep Bhattacharjee | The block (3,0,3) on the paths of length eight | The factors on the other two surfaces and all 384 trees of the block: a parity rule at the points of order two kills 288 trees for every staircase and all 384 for staircases of powers of the theta function, so these paths contribute nothing to the block there | His own | `Block303.census`, `Block303.parity_rule` | 96 trees with odd staircase components; the paths of length twelve |
| Deep Bhattacharjee | Heisenberg staircases and the first nonzero terms | Translating the theta-function staircase by points of higher order in the Heisenberg group turns on 16 of the 384 trees of the block (3,0,3); the other 368 vanish for every staircase. The block, zero at the theta-power staircase, has rank 2 on the exceptional divisor of the blow-up of the space of staircases along its zero locus | His own | `Heisenberg.survivors`, `Heisenberg.leading_order` | whether the bumps lie in the image after the character projection; equivariance of the staircase |
| Deep Bhattacharjee | The Bhattacharjee reshuffle and the Bhattacharjee bump-nullification test | Exchanging the second and third surfaces carries the sector (3,0,3) to (3,3,0) and preserves the Weil form when h₂ = h₃, h₅ = h₆ (so for h = 1 and the non-split h = (3,1,1,1,1,1)); with p′ at the root the two blocks have the same 384 configurations, so only (3,0,3) is evaluated and the bump system splits into even and odd halves. The test is necessary for a stamp; the rank of the gluing against the mirror count decides all orders through the mirror criterion. Not yet run | His own | `Reshuffle.preserves_iff`, `Reshuffle.sectors`, `Reshuffle.mult_trace` | (F2) |
| Deep Bhattacharjee | The Bhattacharjee residue covering and the large-polarisation limit | Two routes from finitely many forms θ_h to all of them: the argument principle for det M when the entries are analytic in a continuous parameter, and stamps for λθ_h (the same family) whose entries concentrate on the shortest lattice terms as λ → ∞. Neither carried out | His own | — | (F2) |
| Deep Bhattacharjee | What a lamp stamp must contain | On S × C × C^∨ every line bundle is an exterior product, and every complex of exterior products has no Chern character component in T(S) ⊗ H*(C × C^∨), where the Kuga–Satake class has one: the lamp stamp for (F3′) needs pieces that mix the K3 surface with C × C^∨, such as images of mixed line-bundle complexes on E₀² × C₀ × C₀^∨ through a correspondence | His own | `LampMust.lamp_counts` | the Ext groups of the candidates, and the lamp stamp, are open |

### Riemann hypothesis over number fields · [paper](https://doi.org/10.20944/preprints202606.1350.v7) · [Lean](https://github.com/anaxia-research/liouville-energy-rh)

| Author | Construction | How it is built | Origin | Lean | Aimed at |
| --- | --- | --- | --- | --- | --- |
| Deep Bhattacharjee | Energy of ideals | The energy method carried from ℚ to a number field: the energy of the ideals is equivalent to the position of the zeros of ζ<sub>K</sub> | Extends the energy method of L. Alpöge's proof from ℚ to number fields | New mathematics, not formalised in Lean; proved in the paper | The extended Riemann hypothesis |
| Deep Bhattacharjee | Windowed energy principle for Hecke families | A family energy bounded on windows at arbitrarily large heights makes every member zero-free to the right of the line | His own form of the window theorem for families | `ReadableRH.windowed_energy_principle` | The extended Riemann hypothesis |
| Deep Bhattacharjee | Visible and invisible parts of ζ<sub>K</sub> | ζ<sub>K</sub> split into the part the Dirichlet characters see and the part they cannot | His own | New mathematics, not formalised in Lean; proved in the paper | The extended Riemann hypothesis for non-abelian fields |
| Deep Bhattacharjee | Central complex conjugation criterion | The theorem of Axiom Math for Dedekind zeta functions extended to every Hecke and Artin L-function of a totally real or CM field, by a criterion of central complex conjugation and Brauer induction | Extends the theorem of Axiom Math; uses Brauer's induction theorem | `ReadableRH.TotallyRealCM.matrix_two_eq_pm_one`, `ReadableRH.TotallyRealCM.central_of_faithful`, `ReadableRH.TotallyRealCM.closure_eq_top_of_characters` | ERH over totally real and CM fields |
| Deep Bhattacharjee | Reach of the input | Exactly which Artin L-functions the input reaches, through Brauer induction relative to an abelian normal subgroup | His own | `ReadableRH.TwoGroupsAndReach.apply_eq_neg_one_iff_injective` | The boundary of the method |
| Deep Bhattacharjee | Ring class characters of real quadratic fields | The extended Riemann hypothesis for these characters and for generalized dihedral fields with real quadratic subfield, with consequences for indefinite binary quadratic forms | His own | New mathematics, not formalised in Lean; proved in the paper | ERH beyond ℚ<sup>cm</sup> |

anaxia itself grew out of constructions in his earlier papers on equivariant classes for hyperbolic groups, on non-commutativity in hypercomplex structures, and on Calabi–Yau saturation.

## New mathematics and the conjectures it serves

Some constructions rest on theories that the formal libraries do not yet contain: derived categories and Kuranishi spaces, Haar measures on lattice gauge fields at the level used here, and the analytic theory of Hecke L-functions over general number fields. For those the Lean repositories check every finite and arithmetic consequence, and the structural argument is proved in the paper.

| New mathematics | Conjecture it serves | Idea taken from | Status |
| --- | --- | --- | --- |
| Symmetric deformation lemma; mirror stamps | Hodge conjecture for abelian varieties, through (F2) | His own, with the deformation theory of Buchweitz–Flenner and Pridham | The criterion is proved; a stamp is not yet constructed |
| Smearing kernel and transfer functor of the quasi-heat flow | Yang–Mills mass gap at weak coupling | His own | Proved; does not yet close the gap |
| Pairing bound and the lift of a polymer to one more dimension (surgery) | Yang–Mills mass gap on the first strip | His own | Proved; leaves the linked polymers |
| Fence flow and neck surgery on plaquette surfaces | Yang–Mills mass gap on the first strip | Perelman's curve shortening and Ricci flow with surgery | Proved; the far second meeting point is still open |
| Forced size, perforated grid, slide, discovering exploration | Yang–Mills mass gap on the first strip | His own | Proved as stated; each stops at a named point |
| Energy of ideals; visible and invisible parts of ζ<sub>K</sub> | Extended Riemann hypothesis | Extends L. Alpöge's energy method | Proved over ℚ<sup>cm</sup>; open for every number field |
| ERH for ring class characters of real quadratic fields | Extended Riemann hypothesis beyond ℚ<sup>cm</sup> | His own | Proved in the paper |

## Get started

With Python 3.10 or later, reproduce the proof that $x^4-2x^3+2x^2-2x+1\geq 0$ for every real $x$. The solver checks signs with exact Sturm root counts and saves a report for independent verification. [Saved quartic result](data/experiments/univariate-sturm.json)

```sh
git clone https://github.com/anaxia-research/anaxia.git
cd anaxia
python anaxia.py solve examples/univariate-sturm.json --output proof.json
python anaxia.py verify proof.json
```

| Method | What the verifier establishes | Example |
| --- | --- | --- |
| Rational sum of squares | An exact identity proves nonnegativity over the reals. | [Quadratic](data/experiments/quadratic-sos.json) · [Quartic](data/experiments/quartic-sos.json) |
| Sturm root counting | An exact decision for supported single-variable polynomial inequalities over the reals. | [Quartic proof](data/experiments/univariate-sturm.json) |
| Modular obstruction | Exhausting residue classes can rule out every integer solution. | [Diophantine input](examples/modular-obstruction.json) |
| Exhaustive search | Exact witnesses refute the submitted claim, or exhaustive checks certify the specified finite domain. | [Bounded result](data/experiments/bounded-polynomial.json) · [Counterexample](data/experiments/false-polynomial.json) |

<details>
<summary>Run the other checks</summary>

```sh
python anaxia.py experiment --tasks config/research-tasks.json --output data/experiments
python anaxia.py challenge run --profile quick --output data/challenges
python anaxia.py diophantine examples/modular-obstruction.json --output modular-proof.json
python anaxia.py diophantine modular-proof.json --verify
```

The saved results and the task format are documented in the [experiment digest](data/experiments/README.md) and the [architecture guide](docs/ANAXIA.md).

</details>

## ann research workbench

Run a local research mission, follow its graph as work completes, and export a paper draft with its evidence and an Obsidian vault. Built-in missions cover Yang–Mills, Hodge, the Riemann hypothesis and four-dimensional sphere packing.

```sh
python anaxia.py ann run --target polynomial-demo --export data/local/ann-exports
python anaxia.py ann serve
```

Open [the local workbench](http://127.0.0.1:8765/) after starting the server. [Mission setup, imported repositories and evidence rules](docs/ANN.md)

## Further targets

| Target | Recorded evidence |
| --- | --- |
| Riemann hypothesis, reciprocal approximation | A reciprocal approximation of error $\varepsilon$ requires coefficient mass and support size of order at least $\varepsilon^{-2}$. [Coefficient bound](docs/RH-RECIPROCAL-COEFFICIENTS.md) |
| Yang–Mills, one-scale criterion | A conditional criterion with a smaller torus window and a larger allowed pressure; gapped and gapless spectra with identical finite correlator samples. [One-scale criterion](docs/YANG-MILLS-ONE-SCALE.md) · [Correlation samples](docs/YANG-MILLS-THERMAL-GAP.md) |
| Hodge conjecture, isogeny orbits | A dense elliptic isogeny orbit has unbounded graph degrees. [Degree obstruction](docs/HODGE-DEGREE-OBSTRUCTION.md) |
| Four-dimensional sphere packing | A sharp density bound covers the intermediate $D_4$ grid spacings, and the local arguments classify which sets of 21 exact contacts force the 24-cell. [Grid bounds](docs/D4-GRID-PACKINGS.md) · [Contact classification](docs/D4-PARTIAL-CONTACTS.md) · [Radial shell](docs/D4-RADIAL-SHELL.md) |
| Local changes to the $D_4$ packing | Every off-grid insertion conflicts with at least six lattice centres. [Vacancy proof](docs/D4-VACANCY.md) |
| $D_4$ kissing configuration | Exact checks of the 24 roots and all 276 pair distances. [Certificate](data/challenges/d4-kissing.json) |
| Reflexive-polytope descent in dimension four | Counts the cases where the pair-bound method needs stronger certificates. [Coverage report](data/d4-coverage.json) |
| Collatz, Goldbach, Legendre, Erdős–Straus | Finite checks in their tested ranges. [Challenge results](data/challenges/README.md) |

See the [continuing campaign](docs/CAMPAIGNS.md) for how new attempts use earlier notes and sources.

## Model-assisted research

Connect a local model through Ollama or llama.cpp, or use your own credentials for a hosted model. Proposal and critique rounds can suggest identities and counterexamples, and the exact verifier checks supported evidence against the original formal statement. [Model setup and request limits](docs/MODELS.md)

```sh
python anaxia.py reason examples/quadratic-sos.json --provider ollama --model YOUR_MODEL_ID --rounds 2 --output reasoning-report.json
```

## Research radar

A scheduled workflow reads public repositories, arXiv, MathOverflow, Mathematics Stack Exchange and selected blogs every hour, refreshes the snapshot below and reruns the registered experiments. Keywords listed under `exclude_keywords` in the [watch configuration](config/research-watch.json) are left out of every capture. [Source selection and coverage limits](docs/SOURCES.md)

<!-- ANAXIA:RADAR:START -->

**Public metadata capture · 2026\-12\-21T19:22:34\+00:00**

| Repositories | Papers | Community questions | Blog posts | Review candidates | Sources refreshed |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 543 | 111 | 80 | 16 | 11 | 10 |

Configured, bounded sources; candidate language and community answer flags do not establish that a conjecture is open or solved.

Coverage: 0 source(s) stale/unavailable; 9 source(s) reached a limit or reported incomplete results.

**Latest review candidates**

- [State\-Dependent Inverse Problems in PDE\-Constrained Optimization: A Survey of Computational Methods and Applications](https://arxiv.org/abs/2601.10920v2) — reported open candidate; review required.
- [New integer sequence OEIS A392714 counts Wronskians, II. Computing within the permutation group algebra](https://arxiv.org/abs/2611.39941v2) — reported open candidate; review required.
- [Copositive Matrices with Ordered Off\-Diagonal Entries](https://arxiv.org/abs/2605.15970v2) — reported open candidate; review required.

[Full research radar](docs/RESEARCH-RADAR.md) · [Machine-readable snapshot](data/research-radar.json)

<!-- ANAXIA:RADAR:END -->

<details>
<summary>Refresh sources or build a local arXiv index</summary>

```sh
python anaxia.py radar show
python anaxia.py radar refresh --output data/research-radar.json --digest docs/RESEARCH-RADAR.md --readme README.md
python anaxia.py archive harvest --max-pages 1 --set math
python anaxia.py archive status
python anaxia.py archive search "sum of squares" --limit 20
```

The index stores metadata and resumes from its last page. Omit `--set math` to include all subject areas. [Archive storage](docs/SOURCES.md)

</details>

## Workspace

The Python lab lives in [`anaxia/`](anaxia/). The [eBLLM](https://github.com/anaxia-research/eBLLM) engine, the mathematics libraries and the quantum toolkits are pinned as submodules. [Integrations](docs/INTEGRATIONS.md) · [Quantum toolkit](docs/QUANTUMLIB.md) · [Pinned revisions](toolkit-lock.json)

<details>
<summary>Initialize the toolkits</summary>

```sh
git submodule update --init --recursive
python anaxia.py doctor
python anaxia.py portfolio seed
python anaxia.py routes Yang-Mills
python anaxia.py certify examples/rational-psd.json
```

`doctor` checks that the submodules are present at their recorded revisions.

</details>

## Develop and contribute

```sh
python -m unittest discover -s tests -v
```

Read the [architecture](docs/ANAXIA.md) and the [verification notes](docs/VERIFICATION.md) before extending a checker.

Maintained by **Deep Bhattacharjee**, Electro-Gravitational Space Propulsion Laboratory, under the [MIT licence](LICENSE). [Contributors](CONTRIBUTORS.md) · [Third-party notices](THIRD_PARTY.md) · [Citation](CITATION.cff)

## Contact

[egspl@proton.me](mailto:egspl@proton.me)
