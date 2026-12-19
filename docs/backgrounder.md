# The Three Body Problem: From Fiction to Precision

> **Status:** project motivation and intended demonstration. ThreeBody has design documents, but its simulation and end-to-end heterogeneous pipeline are not implemented yet. Numerical outcomes below are questions to test, not results already obtained.

## The Cultural Moment

In 2008, Liu Cixin published *The Three-Body Problem*, the first volume of a trilogy that would become one of the most celebrated works of science fiction in any language. The novels brought hard science fiction to a global audience, culminating in the 2024 Netflix adaptation that introduced millions of viewers to concepts from orbital mechanics, computational physics, and the fundamental limits of prediction.

We owe Liu Cixin and the production teams at Netflix, Plan B, and Yoozoo a genuine debt of gratitude. Their work cultivated interest in physics and mathematics at a scale that no textbook or lecture series could match. When a Netflix viewer asks "is the three-body problem really unsolvable?" they have taken the first step toward understanding computational complexity, numerical methods, and the relationship between mathematical models and physical reality. That curiosity is a gift to STEM education, and this project exists in part because of the cultural space they created.

## Where the Story Stops

The novels and series frame the three-body problem as fundamentally chaotic, depicting a system so unpredictable that an advanced civilization cannot determine when their next stable era will arrive. This is not wrong. The three-body problem *is* chaotic. It *is* sensitive to initial conditions. Small differences in starting values produce large differences in outcomes over time, and Poincaré proved in the 1890s that no single algebraic formula produces a general solution for arbitrary initial conditions.

The fiction tells this part of the story well, and it makes for extraordinary drama.

> But the story stops here, and the physics continues.

### The Question the Fiction Doesn't Ask

What Poincaré proved is that a certain line of mathematical inquiry was closed. He did not prove that the problem is unknowable. The absence of a closed-form general solution does not mean we cannot compute trajectories. It means we compute them numerically, step by step, and the quality of that computation depends on the precision of our arithmetic.

“Chaotic” does not mean that useful prediction is impossible. It means that small uncertainties can grow rapidly, so the useful horizon depends on initial-state knowledge, the model, the integration method, and arithmetic. ThreeBody asks how much of that horizon better arithmetic can recover.

### Numerical Integration Works

In practice, physicists and aerospace engineers solve n-body gravitational problems routinely. The solar system is an n-body problem, and we navigate spacecraft through it with extraordinary precision. The key is numerical integration: compute forces at each timestep, update positions and velocities, repeat.

The challenge is not whether this works. The challenge is *how accurately* it works over long time horizons, and arithmetic precision is one part of that challenge that we can isolate and measure.

### The Arithmetic We Can Improve

Many floating-point operations round, while some are exact on their represented inputs. In a gravitational simulation, rounding and discretization introduce errors throughout the run; chaotic dynamics can amplify them. The experiment separates those effects instead of attributing every departure to the number format.

IEEE 754 floating-point arithmetic is the standard used by virtually every processor manufactured today. It has specific, well-understood precision limits. A 64-bit IEEE float (double precision) carries about 15-16 significant decimal digits. When two bodies approach closely, their small separation can be sensitive to errors already present in large coordinates. Subtraction may be exact on those represented coordinates and still reveal a large relative error in the separation.

> This is arithmetic with choices attached and consequences that result.

The physical sensitivity does not disappear with better arithmetic. Reducing numerical error can nevertheless postpone the point where a computed answer ceases to be useful. The fiction gave us the drama of chaos. The question it left on the table is: "can we solve this *precisely enough* with the arithmetic available to us?"

## Enter B-Posit Arithmetic

Most readers will not have encountered this yet. John Gustafson has spent decades studying the relationship between numerical formats and computational accuracy, and his posit number format has been a known alternative to IEEE 754 floats in the numerical computing community for several years. What is newer, and not yet widely available, is the *b-posit* refinement.

B-posit is a draft specification (Jonnalagadda, Thotli, and Gustafson, currently in review as of early 2026) that addresses the main practical objection to posit hardware. Standard posits use a variable-length regime field. B-posit bounds that field to simplify the decoder and improve the hardware tradeoff. The draft motivates a parallel-MUX implementation; actual latency and throughput depend on the synthesized datapath, so no universal hardware ranking follows from the format alone. (Quantitative decode-speed figures are still in review and are deliberately not cited here as fact; the demo does not load-bear on a specific percentage.)

We are building Three Body on b-posit because we believe the draft will support that next revision of the posit standard. That is a direction we want to help explore, not a claim that the draft has already become the standard. The contribution we want to make is a concrete, reproducible demonstration of its numerical value and implementation cost.

Alongside the decoder design, the quire accumulator is directly material:

**The quire accumulator.** The intended bposit32 configuration is eS=5, rS=6, with an 800-bit quire (25 × 32-bit words). That fixed width applies to the bounded design for `n > 12`; standard posit is a different finite format. The quire accumulates represented products exactly only when each product and every partial sum fit its field layout. Final conversion rounds once. These finite-capacity obligations are explicit in [Clef §6.2.16](https://clef-lang.com/spec/draft/06-types/#6216-exact-accumulator).

This is exactness of accumulation. It cannot reconstruct coordinate information already lost, undo earlier rounding, or make the reciprocal and square root in a force evaluation exact. Posits' precision is concentrated near magnitude 1, not near zero. Natural-unit scaling can help place a workload in a favorable range, but the resulting range and precision must still be checked.

For gravitational simulation, the consequence we want to demonstrate is higher effective precision and a longer useful return horizon at a worthwhile hardware cost. Run forward, flip momenta, and recompute the return without a trajectory tape. Compare the residual with FP64, FP64 + Kahan, and an independent high-precision reference. If b-posit + quire stays useful longer, the measured separation — including the conditions where it disappears — is the result.

## Why This Demo Matters

The purpose of ThreeBody is to make the numerical promise watchable: more useful precision, a later error-threshold crossing under chaotic dynamics, and reversal by live recomputation. Workload-aware heterogeneous compute supplies the implementation setting. Compiler and boundary checks help establish that the arithmetic being measured is the arithmetic the source intended.

### The Turning Point

Different regimes of the same problem have different computational characteristics. Bulk pairwise force calculation is massively parallel and tolerant of FP32 precision. Far-field approximation is a sustained inference workload. Close-encounter precision demands custom arithmetic. Orchestration is sequential and control-heavy.

> No single processor architecture is optimal for all four.

A GPU offers high bulk throughput; custom formats there may require emulation. An FPGA lets us build a dedicated b-posit datapath. An NPU offers a candidate inference path, and the CPU handles control and can supply software arithmetic controls. Their relative cost is workload-dependent and must include transport.

The larger design explores using all four together. The initial three-body experiment keeps direct pairwise forces and a controlled schedule so placement and approximation do not obscure the arithmetic comparison.

### What the Application Surfaces

Two identical simulations run side by side from the same initial conditions: three equal-mass bodies at the vertices of a right triangle, released from rest. The left pane routes close-encounter force computation through b-posit arithmetic on the FPGA. The right pane uses IEEE FP64 on the CPU. Same physics, same timestep, same code.

The planned presentation lets the audience watch both panes evolve. At first, the trails are identical. Gradually, they diverge. The left pane's FPGA board blinks as close-encounter pairs stream through the b-posit pipeline. The right pane's close encounters go through standard float arithmetic and nobody touches the board.

After a declared number of steps, both simulations freeze and flip their velocities. Each applies the same fixed-step forward map again, then flips velocities a second time for full-state comparison. The hoped-for result is that the b-posit pane returns closer to the starting triangle for longer runs. No stored trail is read to produce that return.

> How much further can a simulation travel and still find its way home?

The starting triangle gives the return comparison a visible anchor. The independent reference checks forward accuracy, while conservation and reversal residuals provide complementary diagnostics. A successful return alone does not prove an accurate trajectory. The controlled comparison fixes the integrator, timestep, reduction order, and routing; a separate placement run tests the FPGA handoff.

### The Compiler Story

The intended design compiles all four processor targets from a single Clef codebase by the same compiler (Composer). The Alex middle-end emits target-appropriate MLIR dialects: `arith/scf/llvm` for CPU, `gpu/rocdl` for GPU, `aie/aievec` for NPU, and `handshake/hw/comb` for FPGA. The application developer writes ML-family source code that describes the function, the display characteristics for the front end of the application, and the mechanics for shared data contracts and failover scenarios.

This is the thesis of the entire Fidelity framework: one language, one compiler, any processor. ThreeBody is intended to exercise all four targets under one actor topology, with workload placement decisions at runtime without a managed runtime. This remains an implementation goal. Reversal experiments need a reproducible symmetric schedule; arbitrary changes of target or reduction order can change the numerical map.

### The Reversibility Horizon

For this experiment, the reversal horizon is the forward step count beyond which the return residual exceeds a declared tolerance. It depends on the method, timestep, initial state, arithmetic, and schedule. The useful forward horizon is measured separately against the independent reference.

We want b-posit + quire to move that useful Lyapunov break point farther away by reducing numerical error. This does not change the physical Lyapunov exponent, and ongoing rounding and truncation remain. A sweep over step counts and initial conditions must establish whether and where the intended advantage appears.

There is no guaranteed ranking of IEEE, bounded posit, and standard posit. All have finite precision. More dynamic range does not by itself imply more accurate force computation, and fixed-point becomes bit-reversible only with a deliberately bijective update and explicit overflow behavior. The quire offers a specific mechanism — exact accumulation under finite-capacity conditions — whose impact can be measured without claiming that the whole dynamics is exact.

The visual aim stays ambitious: a live return after a longer outward journey, without a saved trajectory tape. The numerical controls determine how much of that aim the implementation achieves.

### A New Era

We believe this represents a meaningful shift in how systems workloads will be structured. The era of "write for one processor, hope the hardware is fast enough" is giving way to workload-aware targeting where the compiler and runtime cooperate to place computation on the silicon best suited for it.

The fiction raised a question that invites an experiment. The physics gives us the equations, numerical analysis gives us methods and controls, and new arithmetic gives us a promising lever. ThreeBody is being built to show how far that lever reaches — in useful precision, in the length of the journey, and in the ability to recompute the way home.
