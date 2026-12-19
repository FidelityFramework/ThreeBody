# The Softening Question: Why `+h` Is Standard, and Why It Is Wrong Here

> **Status:** internal-rigorous argument notes, for the presentation. Every claim
> on both sides is cited. This artifact is deliberately *separate* from the
> simulation and design docs: those docs never mention `h`, because naming a thing
> in order to reject it re-centers the discussion on it. This is where `h` is named,
> argued, and disposed of — so the other docs do not have to.
>
> Softening can model collisionless N-body systems. This precision experiment
> keeps the point-mass law and needs either a demonstrated separation bound
> or a regularized treatment of close encounters.

---

## 1. What softening is

The Newtonian pair force has a `1/r²` singularity as two bodies approach:

```
d = q₂ − q₁
F₁ = G·m₁·m₂ · d / |d|³         # vector force on body 1; magnitude ∝ 1/r²
```

Plummer softening changes the force so it stays finite as `r → 0`.

```
F₁ = G·m₁·m₂ · d / (|d|² + ε²)^(3/2)  # Plummer softening; ε is a length
```

This is the **Plummer softening** scheme: particles interact as point masses when
far apart and as finite Plummer spheres when they overlap, so the force smoothly
declines to zero at zero separation rather than diverging
([Dehnen 2001, "Towards optimal softening in 3D N-body codes"](https://arxiv.org/abs/astro-ph/0011568);
[overview in Price & Monaghan and the standard codes — see §2](#2-why-it-is-commonly-used-and-this-is-not-a-hack)).
It is built into essentially every production N-body code (GADGET, AREPO, GIZMO).

---

## 2. Why it is commonly used — and this is *not* a hack

This is the part the demo must **steelman**, not strawman. The standard
justification is *physical*, not numerical convenience:

A cosmological or galactic N-body simulation is trying to model **collisionless**
dynamics — the smooth Vlasov–Poisson / collisionless Boltzmann evolution of a
continuous phase-space distribution. The simulation samples that *continuous*
distribution with a finite number of discrete particles. Two such particles
passing close would scatter off each other — but that scattering is an **artifact
of the discretization**, not physics: the real system is smooth and has no such
close pairs. Softening suppresses exactly this artificial two-body scattering,
making the discrete particle potential behave more like the smooth density field
it is meant to represent
([Softening in N-body simulations of collisionless systems, Dehnen 2001](https://arxiv.org/abs/astro-ph/0011568);
[Power et al. on optimal ε and convergence](https://arxiv.org/abs/astro-ph/0201544)).

In that context softening is **correct**, and the literature even shows it is
*reliability-essential*. Hayes' shadowing analysis
([Hayes 2003, *Shadowing-based reliability decay in softened n-body simulations*, ApJL 587, L59](https://arxiv.org/abs/astro-ph/0211128))
establishes an *explicit* relationship between the decay of shadowable particles
and the timestep `h_t`, the softening `ε`, and the particle count `N`. The result
that matters here: shadowability **degrades sharply if softening is made too
small** — below ~0.2 of the local mean inter-particle separation — and a large
fraction of particles stay shadowable over ~100 crossing times *only* when
softening is in an appropriate range and particles move ≤ ⅓ of a softening length
per step. In other words, for a collisionless system, **removing softening makes
the simulation *less* trustworthy, not more.**

> **Presentation guardrail.** Do *not* say "softened simulations are bogus" as a
> general claim. They are correct and necessary for the problem they model. Hayes
> is the citation that proves softening earns its place there. The demo's claim is
> *scoped*, and the scope is the next section.

---

## 3. Why it is wrong *here* — the scope that decides everything

The three-body demo is **not** a collisionless system. It is three **point masses**.
There is no continuous distribution being sampled, no artificial two-body
scattering to suppress, no graininess to smooth. The close encounter the demo is
built around is not a discretization artifact — **it is the physics.** The `1/r²`
singularity is real, and it is the precise place where the demo's actual subject —
sensitivity to coordinate and force-evaluation error — becomes sharp. The
experiment asks which arithmetic retains useful accuracy there.

So softening here does two unacceptable things:

1. **It changes this problem.** The softened force above differs from the
   unsoftened point-mass force. It describes a different gravitational model,
   so its result is not an arithmetic comparison for the same point-mass equations. Whatever
   conservation behavior it shows is conservation of the *softened* dynamics.
2. **It changes the sensitivity being measured.** Smoothing a close encounter
   changes force magnitudes and derivatives. Keep the unsoftened law in the
   matched numerical controls so any difference is attributable to the chosen
   arithmetic and method. A quire can eliminate accumulation rounding under its
   capacity conditions; it cannot restore coordinate information lost before a
   nearly cancelling subtraction.

The scope line for the talk is: **the close-encounter point-mass problem is the
experiment we want to measure.** Softening is a valid modeling choice elsewhere,
but it would change this comparison.

---

## 4. Handling close encounters under the point-mass law

Removing softening leaves a real numerical problem. Near an isolated binary
collision, **regularization** changes coordinates and the independent variable
so the transformed equations can remain smooth. Away from collision the
physical trajectory still obeys the Newtonian law.

The **Kustaanheimo–Stiefel (KS) transformation** lifts a three-dimensional
relative position to four coordinates. An isolated bound Kepler pair then
obeys a harmonic oscillator equation in fictitious time. A third body generally
perturbs that equation and changes the pair energy. [Funato et al., Eqs. 10–16](https://arxiv.org/pdf/astro-ph/9604025#page=8)
show exactly where that perturbation enters.

[Rossi & Guzzo, *Physica D* (2024)](https://arxiv.org/abs/2206.07022)
regularize encounters with the secondary in the elliptic restricted problem.
Their study shows how a smooth regularized treatment can coexist with rapid
growth of perturbations. For the planar problem with three massive bodies,
[Moeckel & Montgomery](https://arxiv.org/abs/1202.0972) use Levi-Civita
regularization for binary collisions and treat triple collision separately.

The first experiment still needs to choose and implement its treatment.
It can regularize the encounter and account for the map back to physical time.
Alternatively, a fixed-step experiment can require `r ≥ r_min > 0` throughout
each step and stop when it cannot establish the bound. A failed check leaves
the step uncertified. It need not indicate a collision. Report that experiment
as domain-bounded and reserve the KS claim for a regularized implementation.
Both approaches still need error estimates for force evaluation and integration,
quire adequacy checks and evidence for any claimed interval enclosure.

The [study of prediction and reversal](prediction-and-reversal.md) derives a
sufficient whole-step separation check and a joint constraint for a KS lift.

### 4.1 What this means for the implementation

The force expression remains unsoftened. In schematic dimensional notation:

```fsharp
let force (m1: float<kg>) (m2: float<kg>) (p1: Vector3<m>) (p2: Vector3<m>) : Vector3<N> =
    let d = p2 - p1              // represented-coordinate difference; prior error remains
    let r2 = Vector3.dot d d     // candidate quire reduction, subject to adequacy
    (G * m1 * m2 / r2) * Vector3.normalize d
```

The quire can make a recognized sum of products exact for its represented inputs,
subject to exact per-product representation and finite partial-sum coverage.
Subtraction, normalization, division, final conversion, and integration still need
numerical analysis. The code is an illustration of the force shape, not evidence
that the full hardware datapath already lowers.

The implementation needs three explicit contracts:

1. **A justified domain.** Establish the admitted separation range, including a
   positive minimum separation, from valid premises. If it is enforced at runtime,
   the guard must stop or report a domain violation before the singular operation.
   It must not silently insert a floor in the force law.
2. **A declared boundary representation.** The intended FPGA configuration is
   bposit32, eS=5/rS=6, with an 800-bit quire. Current numeric selection treats
   concrete representations as platform/boundary declarations, not source types
   or `seal<posit32, Quire>` expressions. The declaration must cover the admitted
   range and preserve the required transfer precision; it cannot waive unknown
   bounds or supply a conversion.
3. **Product and partial-sum adequacy.** Every accumulated product and every
   reachable partial sum must fit the selected finite quire layout. Missing
   evidence remains a pending obligation until commitment, where it must be
   diagnosed. Fixed allocation size is not unlimited accumulation capacity.

These follow [Clef §6.2.16](https://clef-lang.com/spec/draft/06-types/#6216-exact-accumulator) and [§6.2.20](https://clef-lang.com/spec/draft/06-types/#6220-rules).
They support the intended precision experiment by preserving its arithmetic and
making invalid inputs explicit. They do not prove exact dynamics, automatically
choose FPGA placement, or turn a domain restriction into collision handling.

---

## 5. The citation discipline (why this artifact exists)

The entire force of this argument is that **both sides are cited**:

- The **error case** is cited to its *own* proponents and steelmanned — softening
  is physically motivated for collisionless systems
  ([Dehnen 2001](https://arxiv.org/abs/astro-ph/0011568);
  [Power et al. 2003](https://arxiv.org/abs/astro-ph/0201544)) and even
  reliability-essential there ([Hayes 2003](https://arxiv.org/abs/astro-ph/0211128)).
- The **scope** that makes it wrong here is a *category* distinction
  (collisionless distribution vs. point masses), not an assertion of error.
- The **corrected form** is cited to the regularization literature
  ([KS regularization, Lega & Guzzo 2024](https://arxiv.org/abs/2206.07022); the
  underlying Kustaanheimo–Stiefel 1965 transformation), so "no softening" is shown
  to be the *rigorous* tradition's position, not a contrarian one.
- The **chaos caveat** that keeps the demo honest — trajectory divergence is
  expected and is *not* a softening failure — is the positive-Lyapunov result
  already cited in the demo docs (Nepomuceno), and the shadowing framing is Hayes.

A skeptic's strongest move ("everyone softens; you removed it; your sim is the
broken one") is answered on every clause by a citation, and the answer is not
"Gustafson says so" — it is "softening models a *different* system; for *this*
system the rigorous treatment is regularization, and here is the celestial-
mechanics literature that has used it for sixty years."

---

## 6. Open items / to verify before the talk

- **Kustaanheimo–Stiefel 1965 primary citation.** The original is Kustaanheimo &
  Stiefel, *J. Reine Angew. Math.* 218 (1965), 204–219. Confirm the exact reference
  for a slide; the [Lega & Guzzo 2024](https://arxiv.org/abs/2206.07022) paper is
  the verified modern source used here for the *three-body* application.
- **Whether the demo actually regularizes or only domain-bounds.** §4 offers two
  corrected paths (KS regularization vs. `r ≥ r_min` domain annotation + exact
  accumulation). Decide which the demo claims. If it does *not* implement KS, the
  honest framing is the domain-bound path, and the KS literature is cited as "the
  rigorous tradition this aligns with," not "what we did."
- **GADGET/AREPO/GIZMO specific softening citations.** Named here as the production
  codes that soften; if a slide names them, cite each code's release paper directly
  rather than relying on the secondary characterization.
- **Hayes quantitative thresholds.** The "~0.2 mean separation" and "⅓ softening
  length per step" figures are from the verified abstract of
  [Hayes 2003](https://arxiv.org/abs/astro-ph/0211128); confirm against the full
  text before putting exact numbers on a slide.
