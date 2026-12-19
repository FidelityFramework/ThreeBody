# Encounter Scheduling

> **Status: orientation, not design.** This document records a speculative
> direction and the reasoning that constrains it. Its purpose is to fix a
> *bearing* for later work — what would have to be true, what would falsify it,
> and which claims survive a hostile reviewer — rather than to specify something
> to build now. Nothing here is on the critical path for the 2D demos.
>
> Several claims are recalled without being verified against sources. Those are
> marked. **The Lyapunov section (§4) exists specifically to prevent a tempting
> claim from being made in its wrong form**, and should be read before the idea is
> repeated anywhere public.

## 1. The idea

Close encounters are the expensive regime and the scarce one: they are what
list U hands to the FPGA, and the link budget bounds how many can be initiated
per timestep (see [fpga-transport.md](./fpga-transport.md)).

But encounters are not a surprise. A cluster heading for close proximity is
visible in advance. So:

> Detect upcoming close encounters ahead of time. Precompute them while the FPGA
> is otherwise idle — when no encounter is *in play* — cache the result, and at
> the moment a body needs to follow that path, read it back rather than compute
> it.

The scarce resource is then rescheduled rather than enlarged: encounter work
migrates from the moment of the encounter, when everything competes, into the
quiet intervals before it.

## 2. This is less exotic than it sounds

The scheduling half is established practice in collisional N-body work.
Aarseth's NBODY6/NBODY7 maintain neighbour lists, *predict* which pairs are
heading for close approach, and switch those pairs into regularized coordinates
**before** the encounter occurs — the same Kustaanheimo–Stiefel regularization
already cited in [no-softening-treatment.md](./no-softening-treatment.md).

Anticipating encounters and treating them by a different method is what the
rigorous tradition already does. What is being proposed here is to also move the
*work* in time, not only the *method*.

Time reversal is likewise unremarkable: Newton's equations are symmetric under
`t → −t` with `v → −v`, and symplectic integrators (leapfrog / Störmer–Verlet)
can preserve that symmetry as mathematical maps at fixed step size. Finite
arithmetic and the complete execution schedule need separate checks. The initial
demo flips momenta and reapplies the same forward map; it does not replay a tape. "Fractional" indexing into a trajectory is
**dense output** — standard integrator machinery for evaluating between steps.

## 3. The correction that decides it: cache maps, not paths

**A cached trajectory is worthless.** The system is chaotic — the positive
Lyapunov exponent is already cited in the demo docs. Precompute a path at lead
time *T* and the actual entry state at *T* is not the one assumed. The cached
path describes a system that did not happen.

What can be cached is the **map**: entry state → exit state.

This works because of a specific structural fact: **a two-body close encounter is
integrable.** Kepler is exactly solvable. The chaos lives in *when* an encounter
occurs and *with what state* — not in the encounter itself. So the object worth
precomputing is not a trajectory through the encounter but a high-order expansion
of the encounter map about a reference trajectory, valid over a bounded region of
entry states.

That has the right cost profile for idle-time work: **expensive to build, cheap to
evaluate.** At use time you evaluate a polynomial instead of integrating.

It also composes with the framework's thesis in a way a cached path never could.
The proposed map must carry a **certified enclosure** of its validity region — "this map holds for
entry states within this box, to this error bound." An entry state outside the
box is a loud condition, not a silently wrong answer.

> **Lead:** in astrodynamics this technique exists as **differential algebra** /
> Taylor-map propagation, used for uncertainty propagation and conjunction
> analysis. Names to check first: Armellin, Di Lizia; Berz for the underlying
> differential-algebra machinery (COSY INFINITY). *Recalled, not verified —
> confirm before citing.* If it holds, the technique is not novel, which is good
> news: it means the hard parts have been worked out and the contribution here is
> the certified-arithmetic substrate underneath it.

## 4. What better arithmetic does and does not buy

There is a tempting claim in the vicinity of this work: *that bounded posits and
the quire extend the Lyapunov time.* **They do not, and the claim should not be
made in that form** — it is the version a physicist will take apart first.

**λ is a property of the system.** The Lyapunov exponent describes how fast two
infinitesimally separated *true* trajectories diverge. It is set by the masses,
the configuration, the energy. No arithmetic changes it. Exact computation does
not slow chaos.

**Reduced error can buy a longer useful horizon.** An illustrative early
exponential-growth model, with an initial perturbation `Δ₀`, tolerance `ε`, and
an approximately applicable growth rate `λ`, gives:

```text
Δ(t) ≈ Δ₀ · e^(λt)        ⟹        t_useful ≈ (1/λ) · ln(ε / Δ₀)
```

This explains why reducing the error seed can delay a threshold crossing without
changing `λ`. It is not a certified expiry time: rounding and truncation continue
to enter, their amplification varies along the trajectory, and representational
machine precision is not the initial trajectory error by itself.

**The quire removes one error mechanism.** Exact accumulation of represented
products requires each product and every partial sum to fit the finite quire.
Within those conditions, no rounding is injected by the intermediate sums. This
can reduce the numerical error that dynamics subsequently amplify. It does not
recover coordinate information lost before `qᵢ−qⱼ`, make force evaluation or
integration exact, or eliminate all numerical divergence “above λ.” There is no
universal “λ floor” for an observed error curve with continuously injected error.

**The useful claim is empirical.** Compare forward-reference error and reversal
residual for matched arithmetic controls near close encounters. The aim is a
longer useful numerical/reversal horizon, or a more distant useful Lyapunov break
point at a declared tolerance. Whether b-posit + quire achieves it, and how much,
are results the core three-body demonstration is intended to establish.

**Scheduling requires a separate validity argument.** A validated enclosure can
certify a cached map over a specified input domain and error tolerance, provided
its construction includes all model, truncation, and arithmetic errors. Check the
actual entry state against that domain and reject reuse when the contract fails.
A wide enclosure means the certificate is no longer useful; it does not identify
an exact physical expiry time. Outward rounding and validated propagation are
still unbuilt here, as discussed in
[the runtime-interval note](interval-as-runtime-representation.md).

### The claim to test

Better arithmetic may let a map or a direct simulation remain useful longer;
validated enclosures may make reuse conditions checkable. Neither follows from
quire width alone. This is a future scheduling extension, distinct from the core
live reversal, which recomputes without reading cached trajectories.

## 5. Architectural consequence: cache on the FPGA

If the cache lives in FPGA block RAM rather than host-side, the wire carries an
**entry state** and a **result** — never the precomputed intermediate work.

That inverts the constraint in [fpga-transport.md](./fpga-transport.md): the
100BASE-T budget stops gating how many encounters can be *handled* per timestep
and gates only how many can be *initiated*. Whether that is a real win depends
entirely on how compact a Taylor map is relative to the state it replaces —
which is the first thing to measure if this is ever pursued.

## 6. What would have to be true

Falsifiable conditions, in rough order of how likely each is to kill the idea:

1. **Lead time must exceed encounter-detection time.** If encounters are only
   visible a step or two ahead, there is no idle interval to exploit and the
   scheme is pointless. **Measure the distribution of detection lead times before
   anything else.**
2. **Lead time must fall inside the useful prediction horizon.** Entry-state
   prediction must remain within the map's certified input domain over that
   interval. The estimate in §4 is motivation, not a validated bound.
3. **The map must be more compact than the work it replaces.** A Taylor map that
   is larger than the trajectory it encodes buys nothing, and on-chip storage is
   scarce.
4. **Encounters must actually cluster in time.** The scheme is workload smoothing;
   it assumes idle intervals exist. If encounters are uniformly distributed there
   is nothing to smooth.
5. **Map construction must be cheaper than direct integration by enough to pay
   for the machinery.** Otherwise compute the encounter when it happens.

Any one of 1, 2 or 4 failing ends it. They are all cheap to measure on the 2D
demo, and **none require the scheme to be built first.**

## 7. Why record a speculation at all

This document is orientation for the second and third horizons rather than a plan
for the first.

- **Horizon 1** — the 2D demos: conservation (float vs b-posit/quire) and the FMM
  field simulation. Encounter scheduling is *not* part of this and should not
  delay it.
- **Horizon 2** — if FMM's list U becomes the throughput bottleneck, scheduling is
  the direction to look, and §3's map-not-path correction is the form to start
  from rather than rediscovering it.
- **Horizon 3** — the general technique: **certified precomputation.** Build an
  expensive object once, carry a rigorous validity bound with it, and evaluate it
  cheaply until the bound expires. Encounter maps are one instance; conjunction
  analysis and constraint exploration in astrodynamics are structurally the same
  shape — precompute-with-certificate in place of exhaustive exploration.

The value of writing it down now is directional. It says which way to look when
the bottleneck arrives, and it fixes the *form* of the claim before the tempting
wrong version — §4's Lyapunov claim — gets said out loud somewhere it cannot be
retracted.

## 8. Open items

- Measure the encounter-detection lead-time distribution in the 2D demo. This is
  condition 1 and it is cheap.
- Estimate growth rates for representative configurations and measure error
  against the independent reference; λ⁻¹ alone does not set bankable lead time.
- Verify the differential-algebra / Taylor-map literature (§3) before citing it.
- Compare observed divergence rate under float64 versus b-posit/quire near
  encounters. Report whether the error-tolerance crossing is delayed under the same
  dynamics. This is one of the core numerical demo's intended measurements.

## References

- [The Softening Question](./no-softening-treatment.md) — why list U keeps the
  true `1/r²` law; KS regularization.
- [FMM and the Regime Mapping](./fmm-regime-mapping.md) — where list U comes from.
- [FPGA Transport](./fpga-transport.md) — the budget this scheme reschedules.
