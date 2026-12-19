# FMM and the Regime Mapping

> **Status:** design note, build-oriented. Argues that the Fast Multipole Method
> is the algorithm that makes ThreeBody's two demos *one* implementation, and that
> its regime decomposition already matches the heterogeneous target mapping rather
> than having to be forced onto it.
>
> Companion to [The Softening Question](./no-softening-treatment.md): that document
> argues what **not** to do at the singularity. This one argues for the algorithm
> that puts the singularity in its own box, so the treatment has somewhere to live.

The core ThreeBody demonstration is the controlled posit/quire precision and
live-reversal experiment. FMM is a proposed large-N extension. There is a material
model choice still to resolve: the initial experiment constrains 3D Newtonian
inverse-square gravity to a plane, while §4 below discusses a genuinely 2D
logarithmic potential. Those are different laws. Shared orchestration is plausible;
“same force kernel” requires choosing a matching expansion and error contract.

## 1. Why FMM and not Barnes-Hut

Barnes-Hut is the algorithm everyone reaches for, and for this project it is
disqualified by a single property: **its error is difficult to bound.**

That is not a performance objection. It is the same objection the softening
document makes about `+h²`. A simulation whose approximation error cannot be
bounded can be *shown*, but it cannot be *claimed*. ThreeBody aims to measure a numerical advantage, so far-field approximation
error must be accounted for if that claim is extended to a larger simulation.
Exact accumulation in a near-field kernel does not establish whole-simulation
accuracy.

FMM (Greengard & Rokhlin, 1987) is O(N) with a **derivable error bound**, and the
bound has the right shape:

```text
error  ~  ( r / |z| ) ^ (p+1)          r = cluster radius
                                       |z| = distance to evaluation point
                                       p = truncation order
```

Exponential in the truncation order `p`, and decaying with separation. That gives
a knob (`p`) with a *proof* attached rather than a heuristic (`θ`) with a
reputation attached.

> **The framing that matters for this project:** a bounded approximation is a
> **certificate**. It is the same currency as the interval enclosures and the
> checked range laws and boundary constraints used in representation selection — an argument the
> compiler and the reviewer can both check. Barnes-Hut's `θ` is a knob you tune
> until it looks right. Those are different kinds of claim.

## 2. The regime decomposition *is* the target mapping

The project already assigns physics regimes to processors. FMM produces the same
partition from the algorithm's own structure, which means the mapping stops being
an assertion and becomes a consequence.

| FMM structure | what it computes | target | why |
| --- | --- | --- | --- |
| **List U** — adjacent boxes and self | direct pairwise, no approximation | **FPGA** — b-posit + quire | the only regime FMM refuses to approximate; where cancellation is sharp |
| **List V** — well-separated at same level | M2L flip, bounded error | **GPU** — wide SIMT over many boxes | uniform, parallel, error-bounded |
| **Lists W / X** — size-mismatched neighbours | expansion evaluated per-particle | **GPU / NPU** | irregular; the adaptive cases |
| **Upward / downward passes** | M2M, L2L tree traversal | **CPU** | sequential, pointer-chasing, low arithmetic intensity |
| **List Y** | nothing — already handled higher | — | |

**The critical property: list U is exactly where softening is normally applied.**
Plummer softening exists to tame the `1/r²` singularity between close pairs, and
close pairs are precisely what lands in list U. FMM isolates that regime
*structurally*, as the one place it declines to expand — and hands back a small,
bounded set of pairs.

That gives a principled scope for a declared arithmetic boundary:

```text
list U → unsoftened force → checked bposit32/quire boundary → FPGA
```

This is an architectural path, not source-level `seal` syntax. The current
numeric-selection spec requires boundary coverage plus exact product and
partial-sum adequacy before committing quire lowering. List U identifies pairs;
it does not itself prove a minimum separation, bounded force magnitude, or quire
capacity. Direct pairwise evaluation still has arithmetic error outside the
adequate accumulation.

## 3. One implementation, two demos

This is the intended payoff if the force-model choice is reconciled. The
controlled N=3 arithmetic experiment can establish the numerical result first;
FMM need not delay that demonstration.

- **The conservation demo** (three point masses, float vs b-posit/quire) is the
  **N=3 limit of the field demo**: the tree is degenerate, every pair is in list
  U, and no expansion is ever formed. This can share the direct kernel if the field demo uses the same force law.
- **The visual demo** (hundreds of thousands of particles) is the same code with a
  populated tree, where lists V/W/X carry the far field.

The desired design makes the N=3 result the field simulation with approximation
disabled. That shared-kernel claim remains conditional on the model choice above;
compiler checks and a shared data contract do not equate different force laws.

## 4. Starting in 2D is the right call, and not only for scope

2D is not merely the cheaper option. It is qualitatively simpler mathematics,
for a genuinely 2D Laplace kernel, whose potential is a **complex logarithm** and that collapses several
awkward steps at once:

- The potential is `log|z − zᵢ|`, the real part of the complex `log(z − zᵢ)`.
  Distance computations become complex arithmetic.
- **Force comes from the derivative for free.** By Cauchy–Riemann, the complex
  derivative `Φ'(z)` gives the force as a complex number by negating the real
  component — no separate gradient, no finite differencing, no accuracy loss in
  recovering the force from the potential.
- Both expansions become plain power series in `z`, and the operators (§5) are
  polynomial manipulation.

In 3D none of that survives. The expansions become **spherical harmonics**,
translation operators grow substantially more intricate, and the elegant
complex-derivative route to force is gone. Kernel-independent variants exist and
are also more work.

> **Decision recorded:** the project targets **2D** for both the conservation
> demo and the visual field demo. 3D with a moving camera is a distinct piece of
> work and is out of scope here.

## 5. The operators to build, in order

FMM is five operators plus direct evaluation. Each is small; the algorithm is
their composition. Build and test them in this order — each is independently
checkable against direct summation, which is the whole testing strategy.

| # | operator | does | test against |
| --- | --- | --- | --- |
| 1 | **direct** | pairwise force in list U | analytic two-body |
| 2 | **P2M** | particles → multipole expansion at leaf | direct, outside the cluster radius |
| 3 | **M2M** | shift child multipoles to parent centre | P2M computed directly at the parent |
| 4 | **M2L** | *flip* a multipole into a local expansion | direct summation from the source box |
| 5 | **L2L** | shift a parent local down to children | L2L result vs. re-derived local |
| 6 | **L2P** | evaluate local expansion at particles | direct |

Two properties worth knowing before writing them, because they determine how much
error bookkeeping is needed:

- **M2M and L2L introduce no additional error.** Truncated at `p` terms, the
  shifted expansion is exact to the same `p` terms. They can be applied at any
  depth without degradation.
- **M2L does.** Knowing the first `p` multipole coefficients is *not* sufficient
  to obtain the first `p` coefficients of the flipped local expansion, so the flip
  incurs its own error term. It is still exponentially decreasing with separation,
  but it is the operator whose error must be tracked.

A further subtlety worth recording, because it is easy to get wrong and produces
a slow, correct-looking simulation: **expansions are centred on the box centre,
not the cluster's centre of mass.** Centre-of-mass centring seems natural and
inflates the radius of convergence badly whenever a lone particle sits opposite a
dense corner. Box centring keeps the convergence radius tied to the box size,
which is the quantity the separation criterion is expressed in.

## 6. Uniform first, adaptive second

The uniform-grid FMM assumes roughly even particle distribution and is
substantially simpler. Gravitational fields **clump**, so the uniform version will
not hold up on the real distribution — but it is the right first target, because
it exercises all six operators with none of the size-mismatch bookkeeping.

Adaptive FMM (Carrier, Greengard & Rokhlin, 1988) adds lists W and X purely to
handle boxes of mismatched size:

- **W**: a source box much smaller than the target — cannot form a useful local
  expansion, so evaluate its multipole per target particle.
- **X**: the dual — a source box much larger than the target — so build the
  target's local expansion from the source's individual particles.

Both lists are bounded in size independently of N, which is what preserves O(N)
under clustering.

## 7. Why the bound is load-bearing beyond this demo

A bounded approximation is not only an integrity argument. It is what licenses
*not doing work*.

The general principle the demos exhibit: **when a region's contribution can be
rigorously bounded, the work in that region can be discarded rather than
performed.** FMM discards pairwise interactions across the far field because the
expansion error is provably small. Interval enclosures elsewhere in the framework
discard candidate regions because the enclosure proves them dominated. Both are
the same move — rigor purchasing the right to skip computation — and it is a
sharper claim than "we go faster."

This is why the error bound, not the O(N), is the property to lead with. Speed
from an unbounded approximation is a trade. Speed from a bounded one is a
consequence.

## 8. Open items

- **Truncation order `p`.** The bound gives error as a function of `p` and
  separation; pick `p` from a target accuracy rather than by eye, and record the
  derivation. `p = 10` was visually indistinguishable in the reference material,
  which is a starting point, not a justification.
- **Where the separation criterion is enforced.** Barnes-Hut's `θ` becomes FMM's
  list construction. The criterion should be a stated invariant, not a constant
  buried in tree code.
- **Interaction with the timestep and the `r ≥ r_min` domain bound.** The
  softening document's domain invariant lives in list U. Confirm the interaction:
  a close encounter that drives `r` below `r_min` should fire the loud diagnostic
  regardless of which FMM list the pair landed in.
- **Per-timestep payload across the FPGA link.** List U's size determines how much
  close-encounter state crosses to the sidecar each step. See
  [fpga-transport.md](./fpga-transport.md) — this is the number that decides
  whether 100BASE-T bandwidth binds.

## References

- Greengard, L. & Rokhlin, V. (1987). *A fast algorithm for particle simulations.*
  The original FMM paper.
- Carrier, J., Greengard, L. & Rokhlin, V. (1988). *A fast adaptive multipole
  algorithm for particle simulations.* The adaptive extension; lists W and X.
- [The Softening Question](./no-softening-treatment.md) — why list U keeps the
  true `1/r²` law.
- [FPGA Transport](./fpga-transport.md) — the link that carries list U's work.
