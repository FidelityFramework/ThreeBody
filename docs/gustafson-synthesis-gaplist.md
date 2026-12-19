# ThreeBody: Clef + Composer Feature Gap-List

> What must be expressed in the Clef language, the Composer compiler, and the
> runtime/platform to fully realize the visual demonstration. Status flags:
> **built** · **partial** (scaffolding or twin exists) · **designed** (specified,
> not coded) · **unspecified** (design call still open). Companion to
> [`gustafson-synthesis-design.md`](gustafson-synthesis-design.md).

## Critical path

The core deliverable is the numerical experiment: demonstrate higher effective
precision and a longer useful forward/reversal horizon by live recomputation,
without a trajectory tape. `src/` is still empty. The integrator, independent
reference, arithmetic controls, adequacy evidence, and measured residual curves
are the critical path. Compiler and boundary demonstrations substantiate that
result; they are not a replacement for it.

Current numeric selection uses declared platform/boundary representations, not
the source-level representation seal proposed in older versions of these notes.
A bposit32 declaration cannot bypass a missing separation bound, insufficient
range coverage, or missing product/partial-sum evidence. See
[Clef §6.2.16](https://clef-lang.com/spec/draft/06-types/#6216-exact-accumulator) and [§6.2.20](https://clef-lang.com/spec/draft/06-types/#6220-rules).

## Build order

1. **The controlled ThreeBody integrator and independent reference.** Fixed-step
   symmetric leapfrog/Verlet, stated initial/domain conditions and natural units,
   reproducible pair/reduction order, and a reference checked for convergence.
   Keep arithmetic-only and heterogeneous-placement comparisons separate.
2. **Conservation and residual measurements.** Forward error against the reference,
   position/momentum return residual after live reversal, and independently
   evaluated energy, linear momentum, and angular momentum. The planar experiment
   has four scalar diagnostics. Specify tolerances before selecting a display run.
3. **Arithmetic controls.** IEEE FP64, FP64 + Kahan, bposit32 + quire, and optionally
   a separately labeled bijective fixed-point method control. Let the measurements
   establish where the posit advantage holds.
4. **Boundary selection and quire lowering.** Resolve the representation and
   target capability, prove range/transfer coverage and quire adequacy, and preserve
   them through lowering. Intended bounded configuration: eS=5/rS=6, 800-bit quire
   for `n > 12`; finite width does not imply unbounded sums. Establish a working
   software/FPGA arithmetic path before claiming its numerical result.
5. **The hardware comparison.** Build and measure the Layer 2 request/result path,
   including data-contract fidelity and symmetric execution scheduling. Report
   transport and placement effects separately from arithmetic effects.
6. **Supporting structural contracts.** Demonstrate any proposed typechecked
   reversal/boundary badge only after its obligations are implemented. An AD
   adjoint or negative channel does not by itself prove inverse execution.
7. **Then, optional research extensions.** Runtime ubox enclosures and conservation
   pruning, the real interval abstract interpreter, and the large-N FMM mapping.
   These must not displace the initial numerical/reversal experiment. Any coverage
   or enclosure analysis actually required by a selected implementation remains
   an obligation; no boundary declaration bypasses it.

## Clef language features

| Status | Feature | Why | Gustafson |
|---|---|---|---|
| designed | `[<Invariant>]` conserved-quantity declaration on sim state | Names a `State -> float<dim>` as conserved so Composer can verify it computes without phantom Clifford grades (Tier 1/2) and instrument it at runtime for the drift readout. Serves both the diagnostic and the constraint job. | #2: 18-D state, 7 conserved quantities |
| designed | Linear-momentum drift sensor, expressible + instrumented | Zero initially; useful arithmetic sensor under a mathematically momentum-preserving update, with evaluator and implementation error accounted for. Included in the current Composer guide’s demo requirements. | #2 (convergent with the corpus's arithmetic-side sensor) |
| designed | Proposed representation-agnostic reverse-composition contract | A proposed supporting interface, not a proof that an AD adjoint is the inverse step. Numerical reversal is the measured fixed-step recomputation protocol; representation-agnostic typing alone cannot establish its residual. **Hard constraint:** do not type the velocity flip as `Neg<Velocity>` (category error). | Refines #6's latent "reversibility ⇒ conservation" |
| designed | Declared representation at the FPGA boundary | Current spec §5 replaces the former source-seal proposal. The declaration selects from a singleton only after coverage and transfer requirements are established; it cannot bypass missing range evidence. | Enables #3 (no softening): keeps true `GMm/(r₁−r₂)²` without the compiler pretending it is bounded |
| designed | Minimum-approach / non-zero-lower-bound annotation on `r` | The honest substitute for softening's `+h`: bound the *domain* of validity, do not deform the force law. Must follow from valid premises or an explicit checked domain guard; a chosen constant alone is not evidence that all states satisfy it. | #3/#4: bound the domain instead of softening the singularity |
| partial | Conservation predicates in a supported per-obligation verification encoding | Planned checks for stated predicates under the declared arithmetic semantics. Use QF_LIA or QF_BV only where a sound encoding of the particular obligation is established; general nonlinear conservation laws do not automatically fit those fragments. Dimensional/grade soundness does not establish numerical conservation; finite-arithmetic preservation needs its own proof. Distinct from runtime ubox filtering. | #5: the 7 laws as filter constraints, at compile time |
| designed | Quire / exact-accumulation as a selectable mode with **exactness** semantics | Removes intermediate accumulation rounding under product/partial-sum adequacy, without repairing earlier operand or force-evaluation errors. No "tapered precision near zero / golden zone" framing anywhere. Intended config: bposit32, eS=5/rS=6, 800-bit quire (fixed for bounded widths `n > 12`); delete "39% faster decode" (cite Jonnalagadda et al.'s measured decoder wins, arXiv:2603.01615). | #6: posit advantage by experiment; the quire is the specific mechanism |

## Composer compiler features

| Status | Feature | Why | Gustafson |
|---|---|---|---|
| designed | Representation-selection facts, explicit pending state, resolver and capability predicates (M0 + M1 core) | The Composer guide is an implementation design, not a completion ledger. Earlier sentinel/resolver names are historical navigation aids. Kind and dimension define numeric identity; range and representation travel beside it and must settle at the specified commitment boundary. Revalidate current implementation paths rather than treating `FloatWidth 0` or a backend hook as the design authority. | Lets the four panes be four target-bindings of one source |
| designed | Real interval domain: outward-rounded FP arithmetic, sign-crossing `recip: RealInterval -> RealInterval list` (0–2 unbounded pieces), transcendentals, terminating widening (M2) | The dominant unbuilt cost and biggest research risk — a **new** abstract interpreter, not a port of `IntervalAnalysis.fs`. For un-softened `1/r²` the sound behavior is to return unbounded pieces and retain an unresolved range obligation until commitment. Optional research should not block the numerical experiment, but required coverage evidence cannot be skipped. | #5 (ubox enclosure) and #4 (trajectory-over-step) both need interval arithmetic; this is the compile-time enclosure, distinct from the runtime ubox |
| partial | FPGA0001-analogue unobservable-range diagnostic firing on the un-softened force | When the required dimensioned range remains unresolved at commitment, Composer must emit a located diagnostic and never silently soften (no implicit `+h`). The loud-failure contract is what makes no-softening defensible. | #3: refusing `+h` means the compiler must say "range unobservable" rather than fabricate a floor |
| designed | Quire nanopass: recognition pattern, fixed 800-bit sizing (precision-independent, a vector of 25 32-bit integers), exact-product and every-partial-sum coverage obligations, per-target capability lowering, `quire-capability-failure` (M3) | The capability the demo most load-bears on. Compare adequate exact accumulation with the matched Kahan control; a positive whole-simulation result remains empirical. Gate Native on FPGA/Xposit, fail loudly on a target lacking it (e.g. Loihi 2). Allocation width does not depend on term count; accumulated magnitude still must be bounded. | #6: the quire is the accumulation mechanism behind the posit edge |
| partial | Codata-carriage of representation choice through MiddleEnd lowering, re-checked per pass | Representation choice is codata on the PSG, navigated not recomputed; certified passes preserve by construction, uncertified passes require an applicable per-edge re-check, using a sound encoding for the obligation. The conservation invariant **would travel** as a Tier-≤3 fact through Composer's MiddleEnd in MLIR's SMT dialect as the computation lowers, re-checked per pass — so the FPGA pipeline **is designed to** run the same conservation-respecting step the source described. Bounds the **lowering** integrity, distinct from any claim about temporal error growth. | Correction 2: same *shape* as the ubox; Composer is designed to emit and certify the runtime ubox, not execute it |
| designed | Decidability gate on symbolic interval evaluation (total, terminating sub-language; terminating widening) | Symbolic interval evaluation restricted to a total, terminating sub-language. The terminating-widening operator is the well-founded measure bounding the **analysis** — categorically distinct from any claim about temporal error growth of the dynamics. | #1: the rank-function/terminating-widening connection is analysis-side; must **not** be conflated with the dynamics-side linear-bound claim |
| designed | `Fidelity.Physics` checked range-law quotation and bound evaluation (M4) | Current numeric selection §4 settles the quotation-based design: carry dimensional parameters, premises, and justification provenance with the law. Admission/registration APIs and bound-method details remain to specify; the library remains unbuilt. A justified minimum-separation law may supply a covering range after its premises are checked. | #3/#4: the principled alternative to softening |

## Runtime / platform features

| Status | Feature | Why |
|---|---|---|
| designed | Symplectic time-reversible integrator (leapfrog/Verlet) + independent high-precision reference | The demo's instrument is a reversal-residual-vs-N curve; the reference keeps secular method-drift from masquerading as arithmetic signal. Normalize `G = 1`. `src/` is empty — must be built. |
| designed | Four-pane (then five-pane) residual harness | IEEE FP64, b-posit32+quire, a bijective fixed-point method control, FP64+Kahan, plus an optional ubox pane. The Kahan control is load-bearing. Bookkeeping rule: do not measure drift on a path you constrained by projection. |
| designed | Runtime 18-D ULP-box enclosure + conservation filter + re-projection (the ubox method) | Gustafson's proposal as a runtime mechanism inside whatever representation Composer selected. A numerical-method choice in the running program, **not** a Composer pass. The published method carries the surviving **set** forward; the centroid collapse is informal email shorthand and must be flagged as a heuristic. |
| designed | Dimensionally-sound conservation-manifold projection operator | The re-projection the ubox applies. The PSG **is designed to** emit and certify it (prove it dimensionally sound at Tier 1/2, lower the invariant checks faithfully) — it does not execute it. The runtime deliverable whose lowering-integrity the compile-time enclosure guarantees. |
| partial | Per-target quire/posit capability: Native on FPGA/Xposit, loud failure elsewhere | `PlatformContext.RuntimeModel` carries b-posit HW / Xposit / quire support; a target lacking the quire triggers a capability-coeffect failure, never a lossy fallback. The close-encounter regime is where emulated-vs-native actually shows. |

## What already exists to lean on

- The **integer-selection study** supplies a structural starting point for real
  selection. Names such as `IntervalAnalysis.fs`, `IntWidth 0`, `narrowType`, and
  `FPGA0001` are historical source-navigation aids, not a current completion
  ledger or permission to retain backend selection. Revalidate the paths and
  phase ownership against the current spec before reusing traversal or diagnostic
  infrastructure.
- The **PSG codata-carriage discipline**: representation choice rides as codata
  beside dimension/grade/escape-class, transported by the fixed-point combinator,
  navigated not recomputed, certified passes preserving by construction,
  uncertified passes requiring a sound per-obligation re-check.
- The **three-readings-of-one-traversal** frame: width inference (spatial),
  depth/budget inference (temporal), numeric selection (the third reading).
- **Fixed-point** is already a selectable representation. Bit-exact reversal
  still requires a bijective update with explicit overflow behavior; it does not
  come from the representation alone.
- The **four-tier verification model** and the demonstrated-vs-architectural /
  loud-failure governing principles the no-softening honesty story rests on.
- `Numeric_Selection_Implementation.md` §13 already mandates the demo's correct
  shape (`G=1`, swap-only-the-number-type, symplectic + reference, the
  linear-momentum sensor, the Kahan control, bounded 800-bit/eS=5/rS=6 with adequacy checks, reversibility as
  horizon extension). The shape is written down; the code is not.

## Research-grade risks (do not block the demo on these)

- **The real interval domain (M2)** — a new abstract interpreter, the single
  biggest research risk. The initial experiment should not depend on optional enclosure research;
  whichever analysis supplies its actual coverage evidence still must be sound.
- **A universal linear-growth trajectory enclosure is not established (#1)** —
  chaotic sensitivity and wrapping can produce rapid enclosure growth.
  Conservation pruning may improve an enclosure, but does not imply a universal
  linear trajectory bound. Its usefulness here is an **open conjecture**. Kahan is the standing counter-voice. If mentioned, present as open
  conjecture; measure invariant drift and establish any trajectory enclosure independently.
- **A guaranteed linear-growth bound that travels through compilation is not
  buildable on current infrastructure** — would require the unbuilt interval
  domain plus a formalization surviving the decidability gate. The
  terminating-widening rank function bounds the *analysis*, not the dynamics.
- **The runtime ubox method and its projection operator are entirely unbuilt and
  corpus-absent** (Gustafson's external proposal). The centroid step is informal
  shorthand, not a documented primitive.
- **`Fidelity.Physics` range-law support (M4) remains library-unbuilt.** The typed quotation
  design is settled; admission/registration APIs and bound-evaluation details
  remain to specify and implement.
- **Conserved-quantity count honesty** — full problem has 10 algebraic integrals;
  "7" is correct only in the barycentric frame; the current 2D sim collapses it to
  4. Decide 2D-with-4 or 3D-with-7 before the talk.
- **Posit-over-IEEE advantage is experiment-dependent and unproven** (Gustafson's
  own #6); the Kahan control is required to distinguish accumulation effects. Present as a
  measured result, never a foregone conclusion.
