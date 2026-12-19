# ThreeBody: Sharpened Demo Design (Gustafson synthesis)

> **Status:** design proposal. ThreeBody `src/` is empty; this supersedes the
> drift in `backgrounder.md` / `design.md` / `simulation-design.md` where they
> conflict. Grounded against John Gustafson's June 2026 correspondence, the
> framework pre-prints, and a web pass over the standing numerical-analysis
> literature (Nepomuceno on interval divergence, Hairer–Lubich backward-error
> analysis, Hayes on shadowing/softening, Gustafson's *The End of Error*).

## The numerical invitation

How much further can posit/quire arithmetic carry a chaotic simulation, and can
it recompute the way back without a stored trajectory? ThreeBody's purpose is to
demonstrate higher effective precision, a longer useful numerical horizon, and
live numerical reversal. The arithmetic and compiler checks make that experiment
credible; they support its purpose rather than replace it.

The controlled experiment uses the same fixed-step, symmetric integrator and
force-plus-integration path under different arithmetic. A matched FP64 + Kahan
control separates summation effects; an independent high-precision reference
checks forward accuracy. Return residuals and conservation diagnostics measure
complementary properties. A smaller linear-momentum residual is useful evidence
when the pairwise update preserves momentum mathematically, but it does not
establish that the trajectory is more accurate.

The headline we hope to show is bposit32 + quire staying usefully close for longer:
a more distant Lyapunov break point defined by an explicit error tolerance.
Neither a changed physical Lyapunov exponent nor unlimited predictability is
claimed. The result is the measured separation, including the ranges where it
vanishes. Quire accumulation removes one rounding source when its capacity
conditions hold; it does not repair errors already present in `qᵢ−qⱼ` or make
`1/r²` and integration updates exact.

## What conservation does here: two jobs, not a competition

Conservation laws do two distinct jobs in this demo, side by side, and they never
compete:

- **As a diagnostic** — conserved quantities measure rounding drift on an
  *unconstrained* integrator. The path is left alone, the invariant is read out,
  the measured drift is the result. (Panes 1–4.)
- **As a constraint** — Gustafson's ubox method *eliminates* candidate
  state-boxes that violate the invariants and re-projects. The path is actively
  corrected each step. (Optional pane 5.)

Both are legitimate uses of the same conserved quantities (four scalar diagnostics in the initial planar experiment; seven energy/momentum components for a 3D extension). The split of jobs **is**
the resolution; there is no conflict to resolve. One bookkeeping rule keeps it
honest:

> **Never measure drift on a path you just constrained by projection.**

Reading momentum-drift on the ubox pane would be circular — that pane forces its
own drift toward zero by construction. Its job is to show what
conservation-constrained integration *buys* (longer coherent evolution,
suppressed off-manifold spread), never to report arithmetic drift. So the two
diagnostic panes stay pristine and the ubox pane is labeled as a demonstration of
a method.

## The panes

| # | Pane | Role | What it shows |
|---|---|---|---|
| 1 | IEEE FP64 | diagnostic (foil) | baseline reversal residual, invariant drift, and error against the independent reference |
| 2 | **b-posit32 + quire** | diagnostic (headline) | intended smaller residual and longer useful horizon; measured against the controls |
| 3 | FP64 + Kahan | diagnostic (**load-bearing control**) | compensated summation control; measures how much of any gap ordinary summation explains |
| 4 | fixed-point | diagnostic (anchor) | bit-reversal control only with a bijective integer-lattice update and explicit overflow behavior |
| — | linear-momentum strip | tightest sensor (spans 1–4) | zero initially; diagnostic of arithmetic/update/evaluator error under a momentum-preserving method |
| 5 | conservation-pruned ubox | **constraint** (additive, open conjecture) | what conservation-constrained integration buys; Gustafson's proposal, explicitly *not* a drift measurement |

Two overlays:

- **Independent high-precision reference**, checked for convergence over the
  reported interval. It supplies the forward-error comparison; invariant drift
  and return residual alone cannot do so.
- **A future structural-contract badge**, only once implemented and checked for
  the displayed program. Such a contract is representation-agnostic and does not
  establish a finite-arithmetic inverse. An AD adjoint or negative channel is not
  the inverse evolution map; typing one must not be used as proof of the other.

Pane 3 is part of the required experiment. Run Kahan live and let the measured
separation set the claim's strength. Its compensation targets summation; neither
Kahan nor a quire can restore coordinate information already lost. The independent
reference and targeted force evaluations locate the remaining errors.
For a two-term force component, standard Kahan returns the ordinary rounded
sum. Use the [product-rounding control](prediction-and-reversal.md#2-measure-the-right-arithmetic)
to isolate exact accumulation when only two neighbors contribute.

## Changes against the current docs

1. **Add the linear-momentum drift pane.** `simulation-design.md` originally
   instrumented only energy and angular momentum. From rest, total linear
   momentum is zero — a useful sensor under a momentum-preserving update, and
   the current Composer guide includes it among the demo requirements.
   Gustafson reaches the same seven conserved quantities from the physics side;
   the framework reached linear-momentum-drift from the arithmetic side. They
   agree. **Cheapest high-value change.**
2. **Resolve 2D-vs-3D before the talk.** `simulation-design.md` is "2D only"
   (the initial experiment), which collapses the count to **4** (1 energy + 2 linear + 1
   scalar angular). If the talk cites Gustafson's **7**, the sim must be 3D (3
   linear + 3 angular + 1 energy). The count and the dimensionality must not
   contradict each other on a slide.
3. **State the count as "7 after fixing the barycentric frame."** The full
   classical problem has **10** algebraic integrals (Bruns 1887, Poincaré 1889:
   1 energy + 3 linear + 3 angular + 3 center-of-mass). Gustafson's 7 drops the 3
   COM integrals, correct only in the barycentric frame. A numerate audience
   member will catch an unqualified "7."
4. **Make the FP64+Kahan control load-bearing, not optional.** (See panes.)
5. **Add the ubox integrator as a clearly-labeled optional pane**, additive, never
   substituting for the honest two-pane read. Present as Gustafson's **open
   conjecture** (linear-bound growth) under Kahan's standing rebuttal (the
   wrapping effect can drive rapid enclosure growth and costly refinement). Carry the surviving **set** forward per the published method;
   flag the centroid-of-survivors step as Gustafson's informal email shorthand,
   **not** a documented ubox primitive — it contradicts the method's
   keep-the-whole-set philosophy.
6. **Remove softening entirely; scope the no-soften choice to this point-mass
   demo.** The unsoftened `1/r²` near-singularity is the regime whose sensitivity we
   want to measure. Softening changes that point-mass experiment; it does not
   provide a fair arithmetic control for the same equations. Do **not** repeat Gustafson's
   "softened sims are totally bogus" as a general claim — Hayes's shadowing work
   shows softening is what makes large collisionless N-body sims reliable. Scope
   it: *“softening changes the close-encounter sensitivity we are measuring.”*
7. **Scrub the arithmetic drift.** **bposit32, eS=5/rS=6, with an 800-bit quire** (25 × 32-bit words, fixed for
   bounded widths `n > 12`). Standard Posit 2022 uses `16n` quire bits instead.
   Require exact products and coverage of every partial sum, per
   [Clef §6.2.16](https://clef-lang.com/spec/draft/06-types/#6216-exact-accumulator). Every accumulator is finite. **Delete** the uncited "39%
   faster decode" claim; **remove** all "tapered precision near zero / golden
   zone" framing (posits taper toward 1.0 and *lose* precision near 0 — the
   quire's exactness applies to adequate accumulation, not to prior input error).
8. **Normalize to natural units `G = 1`** and state the resulting ranges.
   Choose length, mass, and time scales explicitly; `G = 1` alone does not
   prove that separations or forces lie near unity. Check resulting ranges,
   coverage, and transfer precision for each declared format.
9. **Add an independent high-precision reference trajectory.** Energy is measured
   against a reference evaluation of `E₀`, with evaluator uncertainty recorded;
   absolute trajectory divergence needs a reference so the symplectic method's own secular phase drift cannot
   masquerade as arithmetic signal. Use the same independent evaluator for both panes when
   reading invariants, and record its remaining error.
10. **Reversal is live recomputation with a measured horizon.** For the selected
    mathematical reversible step, `S Φ_h S = Φ_h⁻¹`, with `S(q,p)=(q,−p)`.
    Run `N` fixed steps, flip momenta, run the same forward map for `N` steps,
    and flip again before full-state comparison. Read no trajectory tape; display
    trails are output only. Floating or posit execution need not realize the
    mathematical identity exactly. State-dependent routing, reduction order,
    asynchronous updates, and adaptive steps must preserve the complete schedule's
    symmetry or be evaluated in a separate placement experiment. Neither a `Neg`
    type nor an AD adjoint establishes inverse execution. See the detailed
    [reversal protocol](simulation-design.md#time-reversal-live-recalculation).

## Presentation arc (keynote)

Open with the numerical invitation: take three bodies on a longer outward journey
and ask whether better arithmetic can recompute their way home. Set out the fixed
initial conditions, timestep, tolerance, and controls before showing the result.
The ambition is higher useful precision and a later numerical break point under
the same dynamics.

Reveal the diagnostic panes as arithmetic bindings of one controlled computation.
Show the independent reference error, conservation drift, and return residual as
separate measurements. Run Kahan live. If b-posit + quire retains useful accuracy
longer, let the curves show how much; report ties and adverse cases too. A
bijective fixed-point control can illustrate bit-reversal of a discrete method,
without turning that into a claim of exact continuous dynamics.

Perform the reversal by momentum flip and live fixed-step recomputation, with no
trajectory tape. The display makes the result accessible; the numerical controls
make it assessable. The compiler's representation, capacity, and boundary checks
then show how the intended arithmetic can be preserved through lowering. They are
supporting evidence, with implemented checks distinguished from proposed ones.

Only then introduce the optional ubox pane: conservation as a constraint on an
enclosure, distinct from conservation as a diagnostic. Carry the whole surviving
set and make the enclosure assumptions explicit. Slower useful enclosure growth
is a research question, not a result implied by a flat conserved quantity.

The wider [synthesis](gustafson-synthesis-thesis.md) relates that work to carried
compiler invariants. It is a direction for extending the numerical demonstration,
not a substitute for showing the measured posit/quire advantage.

## Open questions to settle before the talk

- **2D-with-4 or 3D-with-7?** The sensor panel, the Gustafson "7" citation, and
  the renderer (currently 2D affine) must all agree.
- **Can the ubox pane ship as a runtime numerical method** (buildable inside the
  simulated program) while the *certification* story stays architectural, without
  tripping no-verification-facade? Yes, if the pane is labeled a runtime method
  and the PSG-certification claim uses architectural verbs throughout.
- **Boundary and adequacy evidence.** The current spec uses declared platform
  representations, not a source-level seal. Establish a valid separation domain,
  range coverage, exact products, and bounded partial sums before committing the
  FPGA accumulation. A declaration does not bypass any of those obligations.
- **Does conservation pruning actually suppress the wrapping-effect blow-up
  enough to recover linear growth on this system?** The apex empirical question
  the ubox pane poses. Genuinely open. Run it offline before the talk so the pane
  shows a *measured* curve, not an asserted one.
- **Numerical and execution choices.** Set the reference method/precision,
  tolerances, minimum separation handling, symmetric schedule, and whether the
  initial experiment is arithmetic-only or a separately labeled placement run.
  The large-N FMM note also needs its logarithmic 2D model reconciled with the
  planar inverse-square experiment before sharing a force kernel.
- **FPGA lowering is WIP.** The certification claim depends on lowering that is
  not finished. Frame as architectural design intent until demonstrated.
