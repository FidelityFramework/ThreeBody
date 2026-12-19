# Reversing a three-body computation

**Where negative types, fractional types and the Program Hypergraph can help**

ThreeBody research note · 19 December 2026

The best case for the Program Hypergraph is inside the regularization itself. **A Kustaanheimo–Stiefel (KS) lift has a genuine joint constraint.** An eight-case calculation below shows how every pair of values can look admissible while the assembled state has the wrong physical momentum.

Negative types can direct a return through an admitted computation. Fractional types can require a particular workspace value back before its pairing is discharged. Neither operation chooses a missing KS representative or supplies a numerical error bound. The research opportunity is to keep the physical equations, the chosen representation and the recovery contract connected all the way to the arithmetic.

Two tests in this note illustrate the distinction. Dropping the joint relation admits four spurious states. In a separate three-body calculation, all 21 runs recover the exact starting integers and six give the wrong answer to a forward distance question.

| Question | What the source supports | What the types could do |
| --- | --- | --- |
| Can we predict one distance efficiently for every allowed input? | [Doron-Arad & Mossel, Theorem 1](https://arxiv.org/pdf/2612.22767v1#page=4) give a PSPACE-hard family. | Regenerate the encounter schedule and check local inverses. The work to evaluate the sequence remains. |
| Can we recover an encounter from a captured binary? | [Hutchison, Paper VI, three-body section](https://github.com/lukehutch/gr-qc/blob/18acaccbf4967376cb0cff48cd6caa9a60da83c4/06_octonionic_reality/octonionic_reality_full.tex#L1670-L1719) distinguishes full dynamics from a reduced observation. | Specify which state is retained and reject an inverse that needs discarded information. |
| Can we decide a long-term property from ever finer measurements? | [Parker, Theorems I and III, §6](https://philsci-archive.pitt.edu/13175/1/parker2003.pdf) finds an obstruction for particular sets of invariant tori. | Scope a decision to the observation, time and uncertainty actually covered. |
| Can we undo a computed step and release its workspace? | [Haynes, §§2–7](https://arxiv.org/pdf/2606.04352v3) gives separate laws for direction, matching and bounded recovery. | Make those three obligations independently testable. |

## The quaternion constraint in regularization

### What regularization changes

For the unsoftened point-mass model, write $d=q_j-q_i$ and $r=\|d\|$. The acceleration contribution is $Gm_jd/r^3$. Replacing the denominator by $(r^2+\epsilon^2)^{3/2}$ changes the acceleration at every finite $r>0$. For a comparison of arithmetic under the same Newtonian equations, keep the original model.

[Mattia Rossi and Massimiliano Guzzo, *Physica D* 463, 134173 (2024)](https://doi.org/10.1016/j.physd.2024.134173), treat a massless particle near the secondary in the **elliptic restricted** problem. See [§§2.2–2.4, Theorem 1 and §4.1](https://arxiv.org/pdf/2206.07022v2#page=11). The regularized Hamiltonian is smooth at the selected binary collision. Their independent variable comes from the primaries' true anomaly, with its own reconstruction rule. They also study exponential growth of variations during fast encounters. Smooth equations can still be sensitive.

The oscillator claim needs an energy and coupling qualification. In the inertial binary convention of [Funato, Hut, McMillan & Makino, Eqs. 10–16](https://arxiv.org/pdf/astro-ph/9604025#page=8), write $u$ for the four KS coordinates, $\tau$ for fictitious time, $h$ for specific orbital energy, and $P$ for perturbing acceleration. Then

$$
\frac{dt}{d\tau}=r=\|u\|^2,\qquad
u''=\tfrac12 h u+\tfrac12 r L(u)^{\mathsf{T}}P,\qquad
h'=2u'\cdot L(u)^{\mathsf{T}}P.
$$

For an isolated pair, $P=0$. Constant negative $h$ gives a harmonic oscillator, zero gives linear motion in $\tau$, and positive $h$ gives a hyperbolic equation. A third gravitating body generally produces a differential acceleration $P$ and exchanges energy with the pair. Even an exact Kepler substep leaves the perturbation, timing and composition errors to be handled.

**Suggested wording for the paper**

> We retain the Newtonian point-mass law. Near an isolated binary collision, a change of coordinates and independent variable can make the binary equations regular while recovering the Newtonian motion away from collision. For an isolated bound Kepler pair the KS equations reduce to a harmonic oscillator in fictitious time. With a third body present, the perturbation still has to be integrated. A fixed-step experiment can instead declare a positive minimum separation and stop when it cannot establish that condition. Such a run supports conclusions only on its admitted interval.

For a planar implementation with three massive bodies, [Moeckel & Montgomery, *Symmetric Regularization, Reduction and Blow-Up of the Planar Three-Body Problem*](https://arxiv.org/abs/1202.0972) is a closer reference for the model. Levi-Civita uses complex squaring locally, so $z$ and $-z$ represent the same separation vector. The authors handle the three possible binary collisions and treat triple collision separately. A regularized continuation at a binary collision needs an explicit interpretation. The original Cartesian force remains undefined there.

### One physical state, a circle of representatives

Use the quaternion convention of [Breiter & Langner, §§3.1–3.2, Eqs. 31–53](https://link.springer.com/article/10.1007/s10569-017-9754-z), with their length scale set to one in nondimensional coordinates. Choose the defining unit imaginary quaternion $\mathbf i$. Write $x,p$ for the physical relative position and canonical momentum, both pure imaginary, and $u,U$ for the lifted coordinate and canonical momentum. The bar denotes quaternion conjugation.

$$
x=u\mathbf i\bar u,\qquad r=\|x\|=\|u\|^2,\qquad
\operatorname{Re}(U\mathbf i\bar u)=0,\qquad
2r p=U\mathbf i\bar u\quad (r>0).
$$

The scalar condition makes the projected momentum a three-vector. When $u$ and $p$ are fixed, $U=-2pu\mathbf i$. When only $x$ and $p$ are fixed, there is an entire circle of choices. For $g=\cos\theta+\mathbf i\sin\theta$, replacing $(u,U)$ by $(ug,Ug)$ leaves both projections unchanged because $g\mathbf i\bar g=\mathbf i$. A physical state has six degrees of freedom here, from eight lifted components subject to one constraint and one redundant angle.

This freedom is called a gauge. Matching the same physical orbit can permit a different gauge. Restoring the same raw workspace can require the original one. Projecting away the gauge discards a representation choice. Projecting away a third body discards physical data. The two operations deserve different contracts.

There is a constructive way to select a lift. For $x_i=x\cdot\mathbf i$ and $r+x_i>0$, choose

$$
u_0(x)=\frac{r-x\mathbf i}{\sqrt{2(r+x_i)}},\qquad U_0=-2p u_0\mathbf i .
$$

This is [Breiter & Langner's Eq. 42](https://link.springer.com/article/10.1007/s10569-017-9754-z) in the convention above. On the excluded ray $x=-r\mathbf i$, $r>0$, one choice is $u_0=\sqrt r\,\mathbf j$. For example, if $x=\mathbf i$ and $p=-\mathbf k$, the formula chooses $(1,2\mathbf j)$. Projecting the chosen lift returns the input. Lifting the projection of an arbitrary representative can change it. A continuous path needs a policy for chart transitions, and finite arithmetic needs particular care near the excluded ray.

### A test that defeats every pairwise projection

Take $u=a$, $U=2b\mathbf j$, $p=c\mathbf k$, with $a,b,c\in\{-1,1\}$. All choices have $x=\mathbf i$, $r=1$, the same momentum magnitudes and zero scalar residual. Since $\mathbf j\mathbf i=-\mathbf k$, the remaining equation is exactly

$$
c=-ab.
$$

| Sign of $u$ | Sign of $U$ along $\mathbf j$ | Required sign of $p$ along $\mathbf k$ |
| --- | --- | --- |
| + | + | − |
| + | − | + |
| − | + | + |
| − | − | − |

The triple $(+,+,+)$ is impossible. Its first two entries occur in row 1, its first and third in row 2, and its second and third in row 3. Every pair has a valid completion, yet the three completions disagree. Enumerating the eight candidates with quaternion multiplication gives precisely these four rows. Joining the three binary projections over the original variables accepts all eight.

This is a concrete application of [Haynes, *The Program Hypergraph* v6, Definition 2.1 and §§2.3–2.5](https://arxiv.org/pdf/2603.17627v6#page=3). Preserve one relation with ordered participants for $U,\mathbf i,\bar u,r$ and the projected $p$. Swapping the first two quaternion factors silently reverses the required sign in this example. An auxiliary node carrying the whole relation works too, as [*The Compilation Sheaf*, “Joint Constraints and Incidence Structure”](https://clef-lang.com/docs/design/categorical-foundations/the-compilation-sheaf/) explains. The information loss happens when only the separate binary projections survive.

The sign example is a small parity relation. Its relevance is the need to preserve shared choices. It makes no universality or complexity claim.

### What the graph would have to resolve

| Relation | Evidence needed at the same use |
| --- | --- |
| Lift and projection | Pair identity, frame, units, defining axis, ordered product, shared $u,U$, projected $x,p$ and the scalar constraint. Preserve the other body's state and the pair center of mass for full recovery. |
| Time and dynamics | Physical time at entry, fictitious step schedule, the integrated time change, perturbation from the third body and the requested physical endpoint. Check the applicable energy surface and chart conditions. |
| Recovery | The return target, gauge choice or reconstruction rule, workspace pairing instance, and representation-specific arithmetic evidence. A timestep choice or chart switch must be reproducible or retained. |
| Observation | Separation domain, projection and time errors, and the error margin needed for the particular decision. A failure to validate an enclosure is a reason to withhold the decision. |

Fixed fictitious steps generally land at different physical times. Comparing two solvers after equal step counts can then compare different events. An endpoint time uncertainty $\eta$ contributes at most $V_{\rm rel}\eta$ to distance error when $V_{\rm rel}$ bounds relative speed over the uncertainty interval. Near $r=0$, the inverse time change becomes ill-conditioned. The formula for $p$ above must never be evaluated by division at $r=0$.

A joint relation can have zero, one or many admissible assignments. A constraint solver may reject an inconsistent one or leave an underdetermined choice pending. To recover the original lift, supply extra information or a proved deterministic reconstruction rule on the chosen chart. Picking an arbitrary valid lift solves a different problem.

### A concrete PHG resolution test

Use the four valid sign rows as a tiny exact relation. A resolution request that knows $a=+1$ and $c=+1$ must infer $b=-1$. With just $c=+1$ it should retain the two choices with $a=-b$. With all three signs positive it must report inconsistency. The sign restriction is a test fixture for this relation, not a discretization of the full gauge circle.

These are proposed checks for the three repositories. The links establish design context and identify the related PHG changes. They make no claim that these checks exist today.

| Repository | What to check with the same eight inputs |
| --- | --- |
| [Clef](https://forge.spkez.dev/FidelityFramework/clef/pulls/229) | At [Baker settlement](https://forge.spkez.dev/FidelityFramework/clef/wiki/fidelity-Baker_Saturation_Architecture), constrain the three roles together. Change one known sign and check that the previously inferred sign is reconsidered. |
| [Fidelity.PSG](https://forge.spkez.dev/FidelityFramework/Fidelity.PSG/pulls/44) | Preserve the relation, port order, occurrence identities and premises in the graph contract. On a round trip, compare all eight outcomes. Deliberately replacing the relation with its three binary projections must make the test fail. |
| [Composer](https://forge.spkez.dev/FidelityFramework/Composer/pulls/218) | At the [realization boundary](https://forge.spkez.dev/FidelityFramework/Composer/wiki/Negative_Fractional_Types_Architecture), check that the executed quaternion product has the same order. Swap the factors to test the check. A physically equivalent sign flip of both lifted values must still fail a raw pairing indexed by the original tuple. |

## Where negative and fractional types enter

The [current Clef draft, §9.13](https://clef-lang.com/spec/draft/09-representation/#913-negative-and-fractional-types), specifies optional nominal linear types. The [design essay](https://clef-lang.com/docs/design/types/negative-fractional-types/) uses provisional names and describes a proposal. This note uses the draft's names and the operational distinctions in [*Negative and Fractional Types in the Fidelity Framework* v3, §§2–4](https://arxiv.org/pdf/2606.04352v3#page=3). These are design requirements. No assumption about compiler support is needed.

* **Direction.** `Neg<'A>` gives a directed consumer. A return path still needs a law for the actual operation and representation. In particular, `CLEF7019` requires an explicit witness for `Neg.adjoint` over lossy floating-point or posit rounding. Reversing a physical velocity, a derivative adjoint and a program inverse are distinct operations.
* **Matching.** `Frac<'A>` ties a value to a single-use pairing. In the KS example, $(1,2\mathbf j)$ and $(-1,-2\mathbf j)$ project to precisely the same $(x,p)$. A pairing indexed by the first raw tuple under component equality cannot be discharged with the second. A resource deliberately indexed by physical data would have a different equality contract. A numerical tolerance cannot silently substitute for equality.
* **Lifetime.** The draft rejects dropping or duplicating a linear value and escaping with an unresolved one at a prohibited boundary (`CLEF7016–7017`). A refuted match fails statically, a proved one can disappear, and an undecided one keeps a runtime comparison (`CLEF7018`). The preprint's terminal mismatch and a host's recoverable error must be distinguished. Storage release still needs its lifetime and alias conditions.

A simple use is a temporary integer register for a kick. Begin at zero with its matching resource, compute the increment from the unchanged position, add it to velocity, and uncompute the register from the same position before drifting. Discharge it at zero. For example, XOR the deterministic increment into the register twice, once on either side of the velocity update. Each inner calculation needs its own workspace discipline. The cost of recalculation counts. This specialization of [§3.1 and Proposition 4](https://arxiv.org/pdf/2606.04352v3#page=5) works even when the increment function itself rounds. The outer integer translation is reversible because the control survives.

An ordinary rounded state update behaves differently. In binary64 with round-to-nearest, ties-to-even, adding 1 sends both $2^{53}-1$ and $2^{53}$ to $2^{53}$. No consumer of that result alone can choose the right predecessor. More generally, if $m$ admitted predecessors have the same result, a fixed-size exact recovery record needs at least $\lceil\log_2 m\rceil$ distinguishing bits in that case, absent other context or replay. A fractional resource expresses the obligation. It does not manufacture those bits.

## A counterexample with an exact reference

Here is a small control constructed for this study. It has three positive masses, rational initial data, and no collisions. Its symmetry gives an analytic answer, so a more precise integrator need not serve as the judge.

In dimensionless units take $G=1$, masses $(1,1,3/4)$, positions $(-1,0),(1,0),(0,0)$ and velocities $(0,-1),(0,1),(0,0)$. Body 3 stays at the origin. At either outer body the two inward accelerations initially have magnitudes $3/4$ and $1/4$. More generally, symmetry gives body 2 at $q$ the acceleration $-q/\|q\|^3$. Hence

$$
q_2(t)=(\cos t,\sin t),\qquad q_1(t)=-q_2(t),\qquad d_{12}(t)=2.
$$

Ask whether $d_{12}(1)<17/8$. The answer is **yes**. The cutoff is our test choice.

Now take one kick–drift–kick step of length 1. The first half-kick changes body 2's velocity to $(-1/2,1)$. Its drift puts it at $(1/2,1)$. The last kick leaves that position unchanged. The computed separation is $\sqrt{5}>17/8$, giving **no**. The wrong answer already follows in exact arithmetic.

For a reversible finite calculation, store position and velocity as integers in units of $1/s$. Round each **increment** to the nearest grid point, with ties away from zero, and add it exactly. A kick leaves its input position available and a drift leaves its input velocity available. Each increment can be recomputed and subtracted. With velocity flip $S$, odd drift and the symmetric step $F_h$, the integer map satisfies $S F_h S=F_h^{-1}$ wherever defined. All three grids below represent the first half-kick and drift exactly.

### What actually happened

I tested $N=1,2,4,8,16,32,64$ equal steps each way with $h=1/N$ and $s=16,256,2^{20}$. All 21 calculations returned the initial integer state exactly. Six gave the wrong strict-distance decision, including one equality at the cutoff. This deliberately chosen grid supplies counterexamples. The fraction 6/21 has no statistical interpretation for other orbits.

| $s$ | $N$ | Final distance | Position error per outer body | Below 2.125? | Returned exactly? |
| ---: | ---: | ---: | ---: | --- | --- |
| 1,048,576 | 1 | 2.236068 | 0.163572 | No | Yes |
| 1,048,576 | 8 | 2.003589 | 0.002258 | Yes | Yes |
| 1,048,576 | 64 | 2.000054 | 0.000033 | Yes | Yes |
| 16 | 8 | 2.125000 | 0.104143 | No, equal | Yes |
| 16 | 64 | 2.000000 | 0.958851 | Yes | Yes |

The last row is the converse trap. Each increment rounds to zero, so the bodies stand still. The scalar answer is perfect while both outer bodies miss a full radian of rotation. This is a symmetric control, outside the intended chaotic benchmark.

**Reproduction.** Open `docs/three-body-return.html` in a browser for the interactive calculation. For integer position $X=(x,y)$ and velocity $V$ of body 2, apply the following three assignments. Round componentwise with the tie rule above.

$$
V\gets V-\operatorname{round}\left(\frac{s^3 X}{2N(x^2+y^2)^{3/2}}\right),\qquad
X\gets X+\operatorname{round}(V/N),\qquad
V\gets V-\operatorname{round}\left(\frac{s^3 X}{2N(x^2+y^2)^{3/2}}\right).
$$

Start with $X=(s,0)$ and $V=(0,s)$. After $N$ steps the decision is $256(x^2+y^2)<289s^2$. Flip velocity, repeat $N$ steps from the endpoint, then flip again. The companion calculation uses arbitrary-size integers and squared comparisons against half-integers for rounding. Only the display and trigonometric error diagnostic use floating point. The reverse step never reads the plotted trail.

A separate direct sum of all three bodies' pair forces agreed with the displayed distances, errors to six decimals and decisions at all 21 settings. Injecting one grid unit of velocity error at reversal broke the equality check. This tests the arithmetic example. It supplies no results for Clef compilation, hardware, b-posit performance or the hard instances.

## How the gravitational calculation works

Write $L$ for the bit length of the input, including rational masses, planar positions, velocities and observation time. The promised solution avoids collisions over the interval. For $d=d_{12}(t_*)$, the output may be any rational $y$ with

$$
d/\rho\le y\le \rho d,\qquad \rho=2^{L^{1/5}}.
$$

Even this **multiplicative** latitude leaves a PSPACE-hard problem. The exponent $1/5$ is explicit in the [proof on p. 12](https://arxiv.org/pdf/2612.22767v1#page=12). The factor is stretched exponential in $L$. A polynomial-time algorithm on all promised inputs would imply P = PSPACE. The theorem supplies strong conditional evidence against such an algorithm. It establishes neither a strict separation of these classes nor PSPACE membership for the full prediction problem.

### From a formula to an orbit

A quantified Boolean formula combines choices with “there exists” and “for all.” The construction gives two light bodies different orbital periods around a heavy one. A few alignments produce consequential deflections. The order of these encounters, the changes between them and approximate cancellation of earlier effects implement the nested choices. A final encounter magnifies the distinction into a distance comparison. The first reduction uses threshold 1. The rescaled version uses its supplied threshold.

The supplied [Figure 3](https://arxiv.org/pdf/2612.22767v1#page=6) is a good small exercise. Solving $(3k+1)^2+210\ell=11869$ for integer pairs with $\ell\ge0$ and sorting by $\ell$ gives

$$
(-36,2),\ (34,6),\ (-16,46),\ (12,50),\ (-8,54).
$$

The signs alternate. They select which of two gap coordinates changes. The five points illustrate the schedule. They do not specify a complete orbital input.

Two qualifications matter for the social-media claims.

* [Corollary F.3](https://arxiv.org/pdf/2612.22767v1#page=140) fixes time at $10^9$ Julian years and keeps pair separations below 1 AU and speeds below 0.67 km/s. The mass ratio grows at least as $2^{|\Phi|}$ in formula length. A bound on maximum size leaves room for tiny encounter scales. No uniform lower bound on clearance follows from collision avoidance.
* [Corollary F.5](https://arxiv.org/pdf/2612.22767v1#page=144) assumes BPP differs from PSPACE. There exists an efficient sampler for which every randomized polynomial-time predictor succeeds with probability below 2/3 at infinitely many sampler sizes. A survey of astronomical triples or the particular triangle in ThreeBody would have a different distribution.

The authors report Lean verification of the main result. This study reads the preprint and does not independently check its formalization.

### What the three-wire analogy captures

Rosenbauer's observation has a precise counterpart in classical reversible Boolean logic. On two bits there are $4!=24$ permutations. There are also $4\cdot3\cdot2=24$ invertible affine maps over the two-element field, counting the translation and the two independent matrix columns. Thus every reversible two-bit gate is affine. Compositions on larger registers stay affine. A three-bit Toffoli gate $(x,y,z)\mapsto(x,y,z\oplus xy)$ introduces a nonlinear term while retaining its controls. [Aaronson, Grier & Schaeffer](https://arxiv.org/abs/1504.05155) give the broader classification.

Gravity still uses pairwise forces. The paper exploits the ordered interaction of orbital timing and two continuously varying gaps. No identification of one body with one Boolean wire is required. A reduction for a finite prediction problem also leaves open any claim about a single system simulating unbounded Turing-machine execution.

**Why irreversibility cannot explain the complexity by itself.** On the inputs produced by the reduction let $b(I)$ be the hard distance-comparison bit, with the threshold included in $I$. The operation $(I,c)\mapsto(I,c\oplus b(I))$ is its own inverse. Evaluating it at $c=0$ still solves the hard problem. In contrast, dropping the last bit of a string is many-to-one and easy. This argument separates two properties of a computation without assuming any physical theory of erasure.

### An opportunity inside the reduction

There are two different senses in which a calculation can run backwards in this proof.

1. [Lemma 1.2](https://arxiv.org/pdf/2612.22767v1#page=11) provides polynomial-time access to the $i$th grid pair from the **formula-side grid input**. Keeping that descriptor and a counter permits descending through the planned schedule without storing every encounter. It does not reconstruct the descriptor from an arbitrary Newtonian initial state, or give the perturbed state at index $i$.
2. [Appendix A, Eq. 16 and Lemma A.1](https://arxiv.org/pdf/2612.22767v1#page=16) interleave translations with two ideal transformations. In order of application these include $B(a,b)=(a,b+1/a)$ and $A(a,b)=(a-1/b,b)$. On the appropriate images, subtract $1/a$ or add $1/b$ respectively. The control coordinate survives. Undo the translations too, in reverse order. The physical deflections approximate these maps. First-order cancellation in the logic construction does not by itself certify the machine inverse.

There is a more interesting target than storing fewer steps. **Can the graph retain a useful bound for a whole group of encounters?** For two inputs whose relevant denominators have magnitude at least $d>0$,

$$
|1/a-1/\tilde a|\le |a-\tilde a|/d^2.
$$

This gives each ideal shear or inverse a max-norm Lipschitz bound $1+d^{-2}$. At the paper's local guard $d=1/4$, multiplying the individual bounds allows a factor 17 per shear. This can be very pessimistic.

For one of the paper's two-block symbols, the derivative at the common fixed point $(-1,1)$ in its specified basis is $M=\left(\begin{smallmatrix}1&1/6\\0&1\end{smallmatrix}\right)$. Repeating that symbol $k$ times gives $M^k=\left(\begin{smallmatrix}1&k/6\\0&1\end{smallmatrix}\right)$. The inverse replaces $k$ by $-k$. Even multiplying the *symbol* norms gives $(7/6)^k$ where the exact derivative norm is $1+k/6$. At $k=60$ these are about 10,400 and 11 in the same basis.

That calculation concerns a derivative at a point. For a finite neighborhood, try to certify the composite Jacobian, nonlinear remainder, basis conversion, denominator margins and local arithmetic defects together. Compare the resulting bound with propagation one operation at a time at the same cost in working precision. A tighter bound could justify longer reconstruction segments. Arbitrary mixed symbol sequences, exponentially many visits, and the passage to the physical flow remain separate problems.

## Where information disappears in Hutchison's argument

The [19 December revision of *Octonionic Reality*](https://github.com/lukehutch/gr-qc/blob/18acaccbf4967376cb0cff48cd6caa9a60da83c4/06_octonionic_reality/octonionic_reality_full.tex#L1670-L1719) explicitly cites the complexity result. Read the manuscript more narrowly than the post.

* **Full state.** Fix the masses, epoch and a collision-free interval. Uniqueness in both time directions makes the flow one-to-one on its domain, with inverse given by negative time on its image. Distinct complete initial states cannot merge into one complete final state. Sensitivity can make inversion numerically unreliable.
* **Binary observation.** An isolated pair cannot change the sign of its orbital energy. A third body can carry energy away. Observing only the surviving pair omits a physical degree of freedom that can distinguish histories. Hutchison's explicit insertion construction uses controlled impulses. The continuous family for long-range scattering assumes a smooth asymptotic data map, a reachable regular value and the stated dimension and rank conditions. The reduced binary need not even evolve autonomously while the third body still exerts a tide.
* **Physical limits.** His [hypercomputation argument](https://github.com/lukehutch/gr-qc/blob/18acaccbf4967376cb0cff48cd6caa9a60da83c4/06_octonionic_reality/octonionic_reality_full.tex#L1124-L1172) assumes his axioms, spacetime conditions and physical resource model. A ceiling on distinguishable physical transitions in given energy and time is a different quantity from the algorithmic work sufficient to solve an input of $L$ bits. The manuscript does not supply a matching complexity upper bound. Its horizon estimate assumes finite-time stretching bounds.
* **Heat and collapse.** The [thermodynamic account](https://github.com/lukehutch/gr-qc/blob/18acaccbf4967376cb0cff48cd6caa9a60da83c4/06_octonionic_reality/octonionic_reality_full.tex#L665-L696) needs an initial state and bath model. The familiar $k_B T\ln 2$ figure concerns mean heat for ideal reset of an unbiased bit under specified conditions ([Bérut et al.](https://arxiv.org/abs/1503.06537)). Neither a projection in our equations nor a successful `Frac.discharge` measures heat. The [proposed three-observable qutrit test](https://github.com/lukehutch/gr-qc/blob/18acaccbf4967376cb0cff48cd6caa9a60da83c4/06_octonionic_reality/octonionic_reality_full.tex#L1663-L1666) targets exceptional Jordan algebra. The paper leaves the physical coupling open. Associative quaternion multiplication already suffices for KS. Successful regularization would give no evidence for octonionic collapse or a cosmological arrow of time.

For a direct experimental distinction, use two full states with identical pair positions and velocities and different third-body positions. Their pair observations agree now. Their next relative accelerations generally differ. Retain the third body when checking the full inverse. Ask for a set of compatible histories if only the pair is supplied.

## Parker's decision problem and a positive finite-time result

[Parker (2003), Definition 4, Theorems I–IV and §6](https://philsci-archive.pitt.edu/13175/1/parker2003.pdf#page=20) permits an algorithm to ask for progressively finer approximations to real input coordinates. Decidability in a measure requires correct termination for every valid description of the input outside a set of measure zero. For Lebesgue measure, a positive-measure set whose complement occupies positive measure in every open neighborhood defeats this guarantee. A finite accepting transcript remains possible at neighboring points, including a positive measure of wrong ones.

The [application on pp. 374–376](https://philsci-archive.pitt.edu/13175/1/parker2003.pdf#page=16) concerns the union of the invariant tori selected by the KAM construction under its hypotheses. Other stable orbits may exist. Parker explicitly leaves the extension to the entire stable set unresolved. His measure criterion, approximation with arbitrarily small error measure, and Doron-Arad and Mossel's distribution on finite strings have different quantifiers.

**A useful consequence for ThreeBody, derived here.** Fix positive rational masses, a rational $T>0$ and a rational threshold $R>0$. Allow all real planar positions and velocities in the open domain $D_T$ of trajectories surviving collision-free through $T$. Use Lebesgue measure restricted to that domain. The predicate $d_{12}(T)>R$ is decidable almost everywhere in Parker's sense on this domain.

1. The Newtonian vector field is computable and smooth away from collisions. The [computable solution operator of Collins & Graça, Theorem 12](https://sqigmath.tecnico.ulisboa.pt/pub/GracaDS/08-CG-TMA.pdf#page=7), lets us refine the endpoint distance from the supplied input oracle. Stop as soon as an interval lies strictly on one side. This terminates for every valid oracle off equality.
2. At the endpoint, $\|q_1-q_2\|^2-R^2$ has nonzero gradient on its zero set because $R>0$. Its zero set is a smooth hypersurface. The [smooth flow](https://math.berkeley.edu/~ltomczak/notes/Mich2022/DG_Notes.pdf#page=29) has a smooth local inverse there by backward evolution. Its preimage in $D_T$ is therefore also a hypersurface and has Lebesgue measure zero.

This result gives no polynomial runtime or deadline. A finite budget can expire with the interval still straddling the cutoff. An ensemble restricted to a lower-dimensional family, such as zero initial velocities, needs its own measure argument. Rational inputs as a whole have Lebesgue measure zero. Worst-case hardness on strings and this almost-everywhere result can coexist.

## A testable plan for ThreeBody

Start with the domain-bounded, fixed-physical-step experiment in the [simulation design](simulation-design.md) and [unsoftened treatment](no-softening-treatment.md). Keep the analytic rotating control alongside the proposed triangle released from rest. Use the same masses, pair order, integrator, units and sampling times in the arithmetic comparison. Test regularization separately because it changes the integration variables and schedule.

### 1. Check the whole step

Checking $r$ at sample times can miss a close approach between samples. Here is one sufficient condition derived for the unsoftened three-body model. Suppose every pair starts above $r_{\min}>0$. For each pair $i,j$ let $d^-_{ij}$ bound its initial separation from below and $v^+_{ij}$ bound its initial relative speed from above. Use enclosures of the **true** state. Let $k$ be the remaining body and $\Delta$ the physical step length. Require all three inequalities

$$
d^-_{ij}-v^+_{ij}\Delta-\frac{G(m_i+m_j+2m_k)}{2r_{\min}^2}\Delta^2>r_{\min}.
$$

Until the first possible contact with the boundary, the magnitude of each body's acceleration is bounded by the sum of the other masses times $G/r_{\min}^2$. Add the two bounds and integrate twice to bound relative displacement. At a first contact the inequality for that pair would still put the bodies strictly outside the boundary, a contradiction. The test works in either direction with absolute step length.

For the analytic orbit at $r_{\min}=1/2$, the weakest lower bound at $\Delta=1/8$ is $97/128$, which passes. At $\Delta=1/4$ it is $9/32$, which fails despite the known safe solution. Report **uncertified** on that failure. Failure of this sufficient test gives no evidence of a collision. Use conservative rounding and separately check every numerical stage before a singular evaluation. A valid first step does not enclose the next initial state.

### 2. Measure the right arithmetic

Keep FP64, FP64 with Kahan compensation, b-posit32 with an adequate quire, and a separately labeled reversible lattice method. One detail matters at three bodies. A single Cartesian force component receives only two pair contributions. For two already-rounded finite terms, ordinary [Kahan summation](https://mathworld.wolfram.com/KahanSummation.html) initialized at zero has zero compensation after the first term. It returns the ordinary rounded sum after the second. There is no third term to consume the correction. This assumes standard evaluation, no overflow and no persistent compensation across steps.

Add a comparison holding **operand format** fixed while varying whether products round before accumulation. For a binary64 check with ties to even,

$$
(1+2^{-27})(1-2^{-27})+(-1)\cdot1=-2^{-54}.
$$

The first product rounds to 1 if rounded separately. Both ordinary and Kahan addition then give zero. Exact products and one final rounding give $-2^{-54}$. This calculation was checked with binary64 and an integer numerator over $2^{54}$. It isolates product rounding and provides a control for an exact accumulator. Adapt the inputs to values actually representable in the target format. A quire needs [coverage of products, partial sums and merges](https://clef-lang.com/spec/draft/06-types/#6216-exact-accumulator). Division, square roots, lost input information and the integration scheme still contribute error.

### 3. Keep three results separate

* **Exact recovery.** Compare the complete declared state, including any surviving compensation, chart and schedule information. A return to the right physical equivalence class may still fail a raw-value match. Flip one lifted sign or corrupt one increment to check rejection.
* **Numerical accuracy.** Plot forward error against an independent convergence-checked reference, return error against the start, and invariant drift separately. Use a scaled norm. [Haynes, Proposition 5 and §7.2](https://arxiv.org/pdf/2606.04352v3#page=13) gives $E_{j+1}\le L_jE_j+\epsilon_j$. Bound amplification over the admitted neighborhood and charge local rounding, integration and recovery defects to the appropriate target. A measured [Lyapunov window](https://clef-lang.com/docs/design/types/lyapunov-window/) is useful empirical evidence. Certification needs justified bounds.
* **Decision.** Given a validated distance interval $[d_-,d_+]$, answer a strict question $d<R$ with yes if $d_+<R$ and no if $d_-\ge R$. Otherwise refine or report unresolved. Individual position error radii $e_1,e_2$ contribute at most $e_1+e_2$ by the triangle inequality, even without statistical independence. Add timing and readout errors. A high-precision reference alone supplies a comparison. A validated enclosure requires error bounds.

Report computation time, live state and workspace bytes, retained schedule or checkpoint bytes, and recomputation per answered query. For regularized runs, deliberately change the lift while preserving the physical projection, and separately change only one momentum factor. The first must pass physical comparison and fail raw matching. The second must fail the joint equation against the original physical momentum. Count unresolved cases alongside correct and incorrect decisions.

**The claim worth testing** is whether retaining the joint constraints lets a solver recover state with less storage or certify more distance decisions at fixed cost, without accepting a mismatched resource or an unsupported inverse. Regularizing close encounters may improve local numerical behavior. The hard family is already collision-free, and a coordinate transformation that preserves its answers and covers every input in polynomial bit cost would still face the same complexity consequence.
