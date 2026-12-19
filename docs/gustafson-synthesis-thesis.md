# Computational Integrity as a Carried, Certified Invariant

> **Status:** design intuition, developed — not a shipped capability or a proven
> theorem. The interval domain that would operationalize the compile-time half is
> research-grade and unbuilt (`Numeric_Selection_Implementation.md` §3.2); the
> runtime linear-bound is Gustafson's open conjecture. Architectural register
> throughout. Higher-altitude companion to
> [`gustafson-synthesis-design.md`](gustafson-synthesis-design.md) and
> [`gustafson-synthesis-gaplist.md`](gustafson-synthesis-gaplist.md).

This is a supporting architectural thesis. ThreeBody's core purpose is the
numerical demonstration: higher effective precision, a longer useful numerical
horizon, and live reversal by recomputation without a trajectory tape. Compiler
integrity checks help substantiate that experiment; this wider analogy does not
replace its independent reference, arithmetic controls, or measured results.

## The thesis

Most computing systems optimize a single scalar — precision, throughput, or
training loss — and let every structural law of the computation degrade as an
uncounted side effect: IEEE rounding erodes a conservation quantity, the wrapping
effect inflates an enclosure, gradient accumulation leaks energy into Clifford
grades the algebra forbids. This framework treats the structural law of the
computation as a **carried, certified invariant, co-equal with the optimization
target**, from source through every lowering pass toward the heterogeneous
substrate, where it is designed to be re-checked rather than re-derived from the
final binary.

The method is Gustafson's ubox — blur a state into ULP-wide tiles and keep only
the tiles that satisfy the governing law. The mechanism is the PSG-integrity
principle — a declared invariant rides the program-structure graph as a Tier-1-to-3
fact re-checked at each MiddleEnd pass. The applications are three domains where
the law *is* the point of the computation, not a nicety. The three-body reversal
is the intended visible numerical example. Total linear momentum starts at zero,
and a momentum-preserving mathematical update makes its residual a useful
diagnostic. Preserving momentum does not ensure that a trajectory returns home.
Forward reference error, return residual, and invariant drift remain separate
measurements, each with its own numerical and implementation assumptions.

## ubox as a PSG integrity principle

An enclosure of a computation, carried alongside that computation and re-validated
at every transformation that could perturb it, is the unit of integrity in
Gustafson's ubox method and in our Program Semantic Graph alike. Three moves
recur in both:

1. **Blur** the exact object to a sound enclosing set.
2. **Constrain** that set by an invariant the object must obey, discarding the
   part of the enclosure the invariant forbids.
3. **Re-canonicalize** the survivor into the representation the next stage
   consumes, without losing soundness.

We theorize that ubox is one instance of this shape and that our
PSG-through-MiddleEnd lowering discipline is another. The two instances must be
held sharply apart by **which object is enclosed and when**:

- **The compile-time enclosure** is the static `RealInterval` coeffect the PSG
  carries per node (range selection, quire sizing, bound proofs): a decidable,
  outward-rounded superset of a node's value, deferred to target-binding and
  re-checked per pass. Its integrity question is integrity of the *lowering* —
  does the representation selected for this node still soundly cover its range
  after this pass refined the dialect?
- **The runtime ubox** is the dynamic enclosure of the actual evolving 18-D
  physical state, conservation-filtered at simulation time. Its integrity
  question is enclosure of the evolving state under declared dynamics and
  uncertainty. Conservation constrains that enclosure; satisfying momentum alone
  cannot identify or certify the trajectory.

These are the **same shape over different objects.** The PSG does not *execute*
the runtime ubox. Under this design it is intended to *emit and certify* it: prove
the conservation-projection operator dimensionally sound (Tier 1), remove one source of
rounding through adequate quire accumulation, establish the remaining enclosure
obligations independently, and carry the
invariant checks through lowering so the emitted FPGA b-posit pipeline **is
designed to** run the same conservation-respecting step the source described.

### The mapping, slot by slot

| ubox move | PSG analogue | Why the analogy is tight — or loose |
|---|---|---|
| **ULP-box** — blur each rounded state value to `[x−ULP, x+ULP]`, tessellate the next-step region into 1-ULP tiles (a runtime method) | **`RealInterval` coeffect** — an outward-rounded `{Lo; Hi; Dim}` superset of a PSG node's value, a sibling of width inference, carried as a coeffect deferred to target-binding. Outward rounding is the soundness discipline, exactly as the ULP pad is | **Not the same box.** `RealInterval` encloses the *set of possible values a node could take across inputs*, statically, to pick a representation; the ULP-box encloses *one concrete evolving state* at sim time. Integrity of lowering vs integrity of trajectory. The corpus domain *soundly refuses* the un-softened `1/r²` (sign-crossing reciprocal returns unbounded pieces) — the right compile-time answer, and precisely the regime the runtime ubox conservation-filters instead. Cleanest evidence the two boxes are different objects |
| **Conservation-filter** — eliminate every tile that violates the conserved quantities; the surviving set is the part consistent with the invariant | **A typed invariant re-checked per pass** — a developer-declared `[<Invariant>]` on `State -> float<dim>` becomes a Tier-≤3 fact traveling through the MiddleEnd in MLIR's SMT dialect, re-discharged at each lowering edge by the consequence rule | The runtime filter prunes *physical states* during execution. The compile-time re-check prunes *compiler passes* that would silently drop the carried invariant. Both are "discard what violates the invariant," over different domains, at different times |
| **Centroid-reprojection** — take the centroid of survivors as the next start. **Caveat:** this is Gustafson's informal email shorthand, *not* a documented ubox primitive; his published method keeps and propagates the whole surviving *c-solution* set and refuses to collapse it | **Proof-preserving re-canonicalization** — cut-elimination / normalization re-expressing the carried bundle in the next dialect's canonical form without losing what it carries | **Loosest of the three.** Runtime reprojection picks one representative seed (lossy by construction — which is why Gustafson's own method resists it); compile-time re-canonicalization is by-construction *lossless* for certified passes. Present the slot-correspondence, not an equation |

### How it instantiates the existing discipline

This is a direct instance of *proofs carry through the MiddleEnd, not re-derived
from the final binary.* The conservation invariant is a Tier-≤3 decidable fact:

- **Tier 1** discharges the free part — that the projection operator and the
  momentum/energy functionals are dimensionally and grade sound (zero proof code,
  parametric theorem-for-free), which also guarantees no phantom Clifford grades
  enter the conserved-quantity computation.
- **Tier 2** — a bound on the invariant's admissible range is an obligation to encode and discharge within the applicable verification
  fragment; QF_LIA/QF_BV solver cost depends on the actual query, surfaced as
  `[<Requires>]`/`[<Ensures>]`, never inline `forall`/theorem.
- **Tier 3** covers any probabilistic/termination flavor of an acceptance or
  widening step. No relational pRHL/Rocq (Tier 4) is required.

The fact does **not** re-derive from the final hardware-specific binary or
netlist. It travels through the MiddleEnd in MLIR's SMT dialect, computed at
design time as a weakest precondition (reportable in the language server as the
engineer types) and re-checked at each lowering edge — the re-check catches a
pass that silently dropped an annotation. Representation choice
(b-posit32+quire vs IEEE vs fixed-point vs FP64+Kahan) is codata on the PSG deferred
to target-binding, so the four demo panes are four bindings of one source with the
contract type-checking identically in every case.

The decidability gate applies in full: symbolic interval evaluation is restricted
to a total, terminating sub-language, and the widening operator must terminate.
That terminating-widening operator is the well-founded measure guaranteeing the
interval fixpoint converges; it bounds the **analysis** and is categorically
distinct from any claim about temporal error growth of the simulated dynamics.

## Three costumes, one mechanism

| Domain | Invariant | The same mechanism | Status |
|---|---|---|---|
| **HPC / three-body** (watchable instance) | A Noether conservation law: total linear momentum exactly zero from rest, plus angular momentum and energy (7 after fixing the barycentric frame; 10 classical integrals before) | ubox in its native habitat: blur to `[x−ULP, x+ULP]`, prune tiles violating the conserved quantities, confine the survivors to the codimension-k invariant manifold. The PSG carries the invariant as a declared `[<Invariant>]` drift sensor. Pruning to the manifold is the *proposed* mechanism for suppressing the off-manifold wrapping-effect blow-up — whether it yields linear growth is Gustafson's open conjecture, Kahan the standing counter-voice | partial |
| **Quantum circuit expression** (readiness story) | Unitarity / norm preservation: the state stays on the Hilbert unit sphere, every gate unitary. The computation is integrity-defined — a result that left the unit sphere is meaningless, exactly as a trajectory that lost momentum is wrong | The same ubox-on-a-manifold pattern with the conservation manifold replaced by the Hilbert-sphere constraint: the carried invariant `R·conj(R) = 1` (the rotor unit-norm constraint already discharged in the ADM paper as a DTS dimensional invariant) generalized to gate unitarity. Representation remains codata deferred to target-binding, so the contract is designed to type-check identically whether lowered to a classical simulator or a quantum substrate | architectural |
| **AI / ADM** (co-equal-with-gradient inversion) | Structural integrity co-equal with the gradient: grade preservation (a declared grade-k weight stays pure grade-k for all steps), rotor unitarity (so equivariance is structural, not statistical), Clifford structural zeros staying zero through training | The analogy is limited: a quire preserves a represented product sum, including a zero sum, when every product and partial sum fit. It does not perform conservation pruning or prove that rounded operands retain the symbolic identities throughout training. PHG grade inference is the PSG carrying the invariant — forward-mode dual-number training keeps the grade-k tangent grade-k *by type*; any grade-j contribution is a design-time type error. This is the Grade Invariance proposition and its Sparsity Stability corollary in the ADM paper | partial |

The quantum costume is **architectural throughout** — the corpus is
unitarity-silent; it is *is-designed-for*, built on the demonstrated rotor
unit-norm machinery in the ADM paper, not realized as a quantum lowering target.
The ADM grade-invariance and sparsity-stability results are stated as a **proved
proposition and corollary** in the paper (proof sketch present), so the
design-level guarantee is demonstrated *on paper*; the shipping training stack
that realizes it end-to-end, and the 85–95% sparsity figure (cited from Flash
Clifford, not measured under this substrate), are architectural.

## Why the three-body reversal is the visible example

Anyone can watch three bodies travel outward, reverse their momenta, and
recompute a return. The numerical ambition is a longer useful journey with a
smaller return residual, without reading a stored trajectory. The independent
high-precision reference and matched arithmetic controls let that visual result
support an accuracy claim rather than merely display a difference.

The initial fixed-step experiment measures position and momentum residuals after
a second momentum flip, alongside forward-reference error and invariant drift.
A conserved quantity can remain small while the trajectory is inaccurate. A
reversible mathematical map can lose information in finite arithmetic. An AD
adjoint or negative channel supplies neither a numerical inverse nor a trajectory
accuracy guarantee. These distinctions are part of the instrument's design.

The desired longer useful numerical horizon does not alter the physical Lyapunov
exponent. Runtime validated enclosures are a further research direction, with
sound propagation and useful width to establish separately. A proof that lowering
preserves a declared arithmetic property is evidence about the implementation,
not a bound on temporal error growth.

The quantum-readiness analogy remains architectural: both applications motivate
carrying an appropriate invariant toward the substrate. Their state spaces,
semantics, and numerical obligations differ; success in the three-body experiment
would not by itself demonstrate a quantum target.

## The differentiation claim

> We have found no representative implementation, in the standing literature we
> have reviewed, of **integrity-as-carried-certified-invariant**: a structural law
> of the computation — a conservation law, a unitarity constraint, a grade-purity
> invariant — declared at source and propagated through every lowering pass as a
> re-checked decidable fact toward heterogeneous targets, co-equal with the
> optimization objective rather than degrading silently as a side effect of
> optimizing a single scalar.
>
> Adjacent work covers parts of this, and is the result of deliberate scoping, not
> oversight: validated-numerics integrators (Lohner/QR, Taylor models, CAPD,
> VNODE) give guaranteed enclosures within a single numerical method;
> structure-preserving symplectic integrators bound a conserved quantity over long
> times; geometric-algebra ML libraries hardcode initialized sparsity; quantum
> toolchains check unitarity at the circuit level. None we have reviewed carries a
> developer-declared invariant as a first-class object across a general compiler's
> middle-end toward heterogeneous targets, which is the specific claim here.

## Guardrails (so this stays honest)

- **No shipping-present-tense.** The `RealInterval` domain that would
  operationalize the compile-time half is research-grade and unbuilt; Composer
  cannot do ubox today. Architectural verbs for the compile-time half; the runtime
  half is Gustafson's open conjecture.
- **Do not collapse the two boxes.** The whole thesis fails if a reader believes
  the compile-time `RealInterval` encloses the runtime trajectory linearly. Measure
  invariant drift and establish any trajectory enclosure independently.
- **Not a resolution of a tension.** Conservation as diagnostic and conservation
  as constraint are two jobs side by side; this material is a clearly-labeled
  *third* demonstration that adds, never replaces the honest two-pane drift read.
  One rule: do not measure drift on a path you constrained by projection.
- **Attribute the centroid step** as Gustafson's informal shorthand, contradicting
  his own keep-the-whole-set philosophy.
- **State the count honestly:** 10 classical integrals, 7 only after fixing the
  barycentric frame.
- **Keep the reversibility distinctions intact** and do not let this principle
  borrow strength from a reversibility-implies-conservation slippage.
- **No "tapered precision near zero" anywhere.** The quire's value is exactness of
  adequate accumulation. Intended bposit32 configuration eS=5/rS=6, with an 800-bit quire
  fixed for bounded widths `n > 12`. Exact products and every partial sum must
  fit; final conversion and other arithmetic retain their own errors.

## The smallest test of the principle

A single conserved quantity surviving **one** lowering edge with a real per-pass
Z3 re-check. Choose a bounded represented sum-of-products instance whose conservation
predicate is valid under the selected arithmetic, then express it through the
proposed invariant interface. A minimal leapfrog momentum functional in natural
units (`G = 1`) is a candidate only after its update and evaluator semantics
establish the predicate; dimensional correctness alone does not do so. Confirm
Tier 1 discharges the
dimensional/grade soundness of the momentum functional for free. Then lower the
PSG across exactly one MiddleEnd dialect-refinement edge that touches the
accumulation, emit the invariant-preservation obligation into the SMT dialect using an established
QF_BV/QF_LIA encoding for this bounded instance, and require the solver to return UNSAT on the negation at that
edge. The principle holds at its smallest if each binding
discharges the corresponding obligation under its declared numeric semantics —
the conservation fact carried through the lowering rather than re-derived from the
target.

Two explicit non-goals keep the test honest: it does **not** build the
`RealInterval` abstract interpreter (research-grade, out of scope), and it makes
**no** claim about linear-vs-exponential growth of the simulated trajectory (that
is the open runtime conjecture, a different layer). If implemented and passed,
the test would validate
compile-time integrity-of-lowering for one invariant across one edge and one
CPU→FPGA target swap. Nothing more.
