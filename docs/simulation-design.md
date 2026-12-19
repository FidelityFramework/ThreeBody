# Three Body: Simulation Design

## Overview

The Three Body demo is being built to show how much further posit/quire arithmetic can carry useful precision and numerical reversal in a chaotic gravitational system. The audience will watch the same initial conditions evolve under different arithmetic, then watch each simulation recompute its return without a stored trajectory tape. An independent high-precision reference, FP64 + Kahan control, invariant measurements, and reversal residuals determine how strong a claim the results support.

This is a design, not a measured result: `src/` is still a placeholder. The dual-pane presentation below is the visual core; the control and reference measurements are part of the experiment, whether shown as panes or overlays.

## Initial Conditions

Three equal-mass bodies placed at the vertices of a right triangle on a 2D gravitational plane, with zero initial velocity. All motion stays in the initial plane.

This configuration is chosen deliberately:

- **Equal masses** eliminate any asymmetry in the physics. The only asymmetry comes from the triangle geometry.
- **Right triangle** (not equilateral) breaks the equal-separation symmetry. The rotating equilateral Lagrange solution is not the zero-velocity initial condition here; a triangle released from rest must be assessed for close approaches and possible collisions.
- **Zero initial velocity** gives zero initial linear and angular momentum and negative total energy. Negative total energy does not rule out one body escaping while a tighter binary remains.
- **The triangle aspect ratio is a tuning parameter.** A more elongated right triangle (one short leg, one long leg) produces an early two-body near-collision with the third body arriving later. A 1:1 isosceles right triangle has all three bodies converging at roughly the same time. Both are valid; the elongated version is easier for an audience to follow because events happen sequentially.

## Dual-Pane Layout

Two simulation panes are planned side by side, using the same force law, initial conditions, fixed timestep, and integrator. The arithmetic-only control swaps the number format over the whole force-plus-integration path with a reproducible pair/reduction order. A second placement experiment can isolate the effect of routing close encounters to the FPGA:

**Left pane (b-posit):** Close-encounter force computations route to the FPGA sidecar running bposit32 arithmetic (eS=5, rS=6) with an 800-bit quire. For the initial N=3 experiment every pair is evaluated directly; GPU bulk forces belong to the later large-N extension. FPGA board LEDs blink when pairs stream through the b-posit pipeline.

**Right pane (IEEE FP64):** All computation runs on CPU. Close encounters use standard IEEE double precision. Its simulation force path does not use the FPGA. If shared diagnostics use the FPGA quire, telemetry must distinguish those requests from simulated force work.

Both panes share the same viewport (zoom level, center point) so the visual comparison remains valid at all times. Bodies are rendered with colored trails showing their trajectory history.

## Dynamic Viewport

The three-body dynamics produce dramatic scale changes. Close encounters bring bodies within fractions of the initial separation, while slingshot ejections fling a body to 100x or 1000x the initial separation. The viewport must adapt.

**Automatic zoom.** Each frame, compute the combined bounding box of the bodies in both panes, add padding, and set the viewport to encompass everything. Both panes use this viewport.

**Smooth transitions.** The viewport tracks toward the target bounds using exponential interpolation rather than snapping. The zoom feels fluid, not jarring.

**Picture-in-picture inset.** When the viewport is zoomed out to track a distant body, the close-encounter region becomes too small to see. A magnified inset window in the corner shows the close-encounter pair at high zoom. The inset appears when close encounters are active (FPGA LEDs blinking) and disappears when all bodies are at comparable separations. This preserves the "see the FPGA working" story even at wide zoom.

## Validation: Measuring the Numerical Advantage

The demo must answer “more accurate, or merely different?” with independent measurements. Use a reference trajectory whose higher precision and smaller timestep have been checked for convergence over the reported interval. Report the reference configuration and the tolerance used to define a useful horizon. A return to the initial state and a flat invariant line are valuable diagnostics; neither alone proves forward trajectory accuracy.

### Energy Conservation (Quantitative)

Total energy is conserved in the ideal closed Newtonian model. Compute initial energy `E₀` from the declared initial state using the reference evaluator. Exactly specified coordinates do not make the square roots, reciprocals, or potential-energy terms exactly representable.

At each timestep, evaluate the same invariant expressions for every pane using a common independent evaluator. A quire can remove accumulation rounding from represented products if its adequacy conditions hold; it does not remove evaluation error from the other operations. Energy drift therefore combines integration and arithmetic effects with the evaluator's own uncertainty. Report these separately where the controls permit it. Better energy conservation is evidence about the invariant, not a definition of a better trajectory.

### Linear and Angular Momentum

The planar experiment has four scalar conserved quantities to display: energy, two linear-momentum components, and one angular-momentum component. From rest the momenta begin at zero. For a pairwise antisymmetric, momentum-preserving update, linear-momentum residual is a useful arithmetic sensor, subject to diagnostic rounding and implementation checks. It can remain zero while positions drift, so retain the reference and reversal measurements.

### Time-Reversal (Live Recalculation)

1. Show the starting right triangle and the declared error tolerance.
2. Run both panes forward for `N` fixed steps of size `h`.
3. Flip every momentum (equivalently velocity for fixed mass): `S(q,p) = (q,−p)`.
4. Apply the same forward step map another `N` times at the same positive `h`.
5. Flip momenta a second time for comparison of the complete final state with the initial state.
6. Overlay positions and plot position and momentum residuals for every arithmetic path.

For the chosen symmetric, reversible mathematical step map, `S Φ_h S = Φ_h⁻¹` under its stated assumptions. Finite arithmetic need not satisfy that identity bit for bit. The experiment measures how long recomputation stays within tolerance; it reads no trajectory tape and uses no saved intermediate states to restore the answer. Display trails are output only.

Fixed `h` is deliberate. State-dependent CPU/FPGA routing, reduction order, asynchronous updates, and ordinary adaptive stepping can break the symmetry of the complete computation. Establish a reproducible symmetric schedule for the routed experiment or keep it separate from the arithmetic-only control. Symplecticity alone is not a reversibility proof; an AD adjoint or a `Neg` type is not an inverse execution map. See [Hairer and Söderlind on reversible step control](https://www.unige.ch/~hairer/preprints/revstep.pdf).

The intended visual result is a smaller return residual for b-posit + quire over a longer run. Show the measured outcome, including runs where the controls match or outperform it.

## Demo Arc

A single run follows a natural narrative arc:

**Act 1: Setup.** Show the starting right triangle in both panes. Explain the initial conditions. Point out the FPGA board. Start the simulation.

**Act 2: Divergence.** The simulations run in lockstep. Trails accumulate. At first the panes look identical. Gradually, the trails begin to separate. The energy and reference-error graphs show whether the arithmetic paths separate, and by how much. The PnP inset appears during close encounters, FPGA LEDs blink for the left pane only. The audience watches the gap grow.

**Act 3: Scale.** A slingshot ejection sends a body on a wide orbit. The viewport zooms out smoothly. The PnP inset shows the remaining tight binary. The scale change is dramatic and visceral.

**Act 4: Reversal.** When the divergence between panes is visually obvious, freeze both simulations. Reverse velocities. Run backward. Compare the return residuals with the declared tolerance. The hoped-for separation is b-posit returning usefully close after FP64 has crossed that threshold; the measurement decides whether it occurs.

**Act 5: Overlay.** Freeze-frame. Superimpose the trail histories from both panes. Show the energy conservation graph side by side. Include reference error, controls, timestep, precision, and tolerance with the overlay so a screenshot carries the conditions of the comparison.

**Reset.** Return to initial conditions. Optionally vary the triangle aspect ratio or masses for a second run with different pacing. Publish the range of outcomes, including ties and counterexamples; a selected presentation run must not stand in for the sweep.

## Reversibility Horizon

The useful numerical horizon is the interval before an error measure exceeds a declared tolerance. The reversal horizon measures return residual as a function of forward step count; the forward horizon uses error against the independent reference. They depend on initial conditions, timestep, integrator, arithmetic, and execution schedule. Neither is solely a property of the physical system.

The aim is a more distant useful Lyapunov break point: reduce numerical error enough to stay useful longer under the same chaotic dynamics. Better arithmetic does not change the physical Lyapunov exponent. Other rounding and discretization errors continue to enter and be amplified; an illustrative exponential-growth estimate is not a certified error bound.

Sweep step count, timestep, and declared initial configurations. If a range exists where b-posit remains within tolerance and FP64 does not, it is a compelling demonstration. Show the full residual curves and controls that establish that range.

### Arithmetic Comparisons

**IEEE FP64.** A 53-bit significand is the baseline. Include a matched FP64 + Kahan accumulation control. For three bodies, summing two already-rounded pair terms per component leaves no third term to use the Kahan correction. Also compare separate product rounding with single final rounding at the same operand precision. See the [worked arithmetic control](prediction-and-reversal.md#2-measure-the-right-arithmetic).

**Bposit32 + quire (eS=5, rS=6).** The intended bounded format uses an 800-bit quire, 25 × 32-bit words, as specified for b-posits of width `n > 12`. Exact accumulation requires every product and every reachable partial sum to fit its layout; only that accumulation has a single final rounding. It does not repair prior coordinate errors or make division, square roots, or timestep updates exact. This is the adequacy contract in [Clef §6.2.16](https://clef-lang.com/spec/draft/06-types/#6216-exact-accumulator).

**Standard posit.** A separate finite-width format, not unlimited precision. Under Posit Standard 2022 its quire has `16n` bits (512 for posit32). Greater dynamic range does not establish a longer horizon, and neither format has a universal accuracy ranking against FP64. The bounded decoder's hardware advantage must be measured on the chosen implementation.

**Fixed-point control.** A useful contrast in representation and cost. Bit-exact reversal requires a bijective integer-lattice update with explicit overflow behavior; selecting fixed-point alone does not supply it. Such an update is a separately labeled method control, since it need not be the same discretization as the floating paths.

The reference, Kahan control, and arithmetic/placement separation let the demo test both numerical benefit and implementation cost without assuming the winner.

## Technical Notes

**2D only.** All computation and rendering is in a 2D plane. No camera rotation, no perspective projection. The viewport is a 2D affine transform: translate to center the bounding box, scale to fit. Negligible rendering cost.

**Trails.** Each body leaves a colored trail (ring buffer of recent positions, rendered as a polyline). This buffer is never read by reversal or used to reconstruct state. Trail length is a tuning parameter. Longer trails show more history but can clutter the display at wide zoom.

**Timestep.** Fixed timestep for both simulations (not adaptive). This eliminates any "different timestep" objection and keeps the simulations in lockstep. The timestep size is a tuning parameter that affects how quickly divergence becomes visible.

**Rendering.** Platform.Display (Wayland pixel buffer). Pure Clef functions compiled to native by Composer. No external rendering library. Body positions as filled circles, trails as polylines, PnP inset as a clipped sub-viewport, energy graph as a line plot. Bitmap font for labels.

**Actor topology.** Each simulation pane is its own actor subtree under Prospero. The b-posit pane has an FpgaBPosit actor; the FP64 pane does not. Both share the CpuOrchestrator for timestep coordination. Telemetry actor reads hardware counters and updates the energy graph and processor metrics.
