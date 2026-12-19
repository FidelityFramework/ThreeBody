# Three Body: Heterogeneous Compute Demo

## Overview

ThreeBody's core experiment asks how much posit/quire arithmetic improves useful
precision and live numerical reversal in a chaotic gravitational simulation.
The first target is three bodies, a fixed timestep, independent reference and
control runs, and reversal by recomputation without a stored trajectory tape.
This document describes the planned heterogeneous extension: four processor
architectures from one Clef codebase, eventually scaling to large body counts.
`src/` is still a placeholder; the numerical advantage and the complete target
pipeline remain to be demonstrated.

## Four-Way Decomposition

The fractions below are early workload estimates, not measurements or selection
rules. The initial three-body comparison evaluates every pair directly. The
[FMM extension](fmm-regime-mapping.md) still needs its force model reconciled with
that experiment before the two can be called one kernel.

| Regime | Fraction | Precision | Parallelism | Processor |
|--------|----------|-----------|-------------|-----------|
| Close encounters | ~0.1% | Critical | Low, streaming | FPGA (b-posit) |
| Medium distance | ~90% | Standard FP32 | Massive, uniform | GPU (SIMT) |
| Far field | ~10% | Approximate OK | Sustained inference | NPU (dataflow) |
| Orchestration | 1 thread | N/A | Sequential | CPU |

### GPU: Bulk Force Computation
Vast majority of pairwise interactions. Standard FP32, massively parallel.

### NPU: Far-Field Approximation
Trained neural surrogate approximating Barnes-Hut tree for distant body groups.
Streaming, sustained, low-power inference.

### FPGA: Close Encounters with B-Posit Arithmetic
The Newtonian force magnitude is `G·m₁·m₂/r²`, with `r = |qᵢ−qⱼ|`.
Close encounters amplify errors in represented coordinates and force evaluation.
The intended bounded format is bposit32, eS=5/rS=6, with an 800-bit quire
(25 × 32-bit words). It can accumulate products exactly when each product and
every partial sum fit the selected layout. Coordinate subtraction, reciprocal,
square root, integration updates, and final rounding retain their own errors.
The quire cannot recover digits lost before accumulation. FP64 + Kahan and an
independent reference distinguish these sources and establish any measured gain.

**The singularity is carried, not smoothed.** The point-mass experiment keeps the
unsoftened law. A minimum-approach condition `r ≥ r_min` must be justified for its
declared domain, or an explicit runtime guard must stop an excursion outside it;
the condition does not enter the force denominator. Regularization is a separate
numerical-method choice still to settle. Current numeric selection permits a
representation declaration at a platform boundary, subject to range coverage;
it supplies no source-level `seal` that waives missing bounds. Unresolved
dimensioned ranges and quire-adequacy obligations must be diagnosed before
commitment. These checks support a trustworthy arithmetic comparison; they are
not the numerical result themselves. See
[`no-softening-treatment.md`](no-softening-treatment.md) and the current
[Clef numeric representation rules](https://clef-lang.com/spec/draft/06-types/#6220-rules).

### CPU: Orchestration
Simulation loop, timestep integration, regime classification, tree construction,
visualization dispatch.

## Actor Topology

The planned topology gives each processor's workload an Olivier actor, supervised
by Prospero:

```
Prospero (Supervisor -- OneForOne restart strategy)
+-- CpuOrchestrator   actor  ->  tree build, timestep, regime classification
+-- GpuBulkForce      actor  ->  medium-distance FP32 force computation
+-- NpuFarField       actor  ->  neural surrogate inference
+-- FpgaBPosit        actor  ->  close-encounter b-posit pipeline
+-- Telemetry         actor  ->  hardware counter collection + display
```

The intended recovery path is FPGA link loss -> actor failure -> restart on
reconnection. An arithmetic comparison must stop or label any changed execution
path: silent fallback, changed reduction order, or a different routing decision
could invalidate its reversal and accuracy controls.

## Dimensional Types

```clef
type [<Measure>] kg
type [<Measure>] m
type [<Measure>] s
type [<Measure>] N = kg * m / s^2

type Body = {
    Mass:     float<kg>
    Position: Vector3<m>
    Velocity: Vector3<m/s>
}
```

Zero runtime cost. Errors caught at design time.

## Native Rendering

Platform.Display (Wayland pixel buffer), not WebView. Pure Clef functions compiled
to native by Composer:
- Body positions as dots, colored by regime
- Halos on close-encounter bodies (visual FPGA correlation)
- Per-processor telemetry panels (htop-like)
- Energy conservation graph (b-posit vs FP64 drift)

## Hardware

- ASUS ROG Z13 Flow: Strix Halo (Zen 5 + RDNA 3.5 + XDNA 2), 64GB unified LPDDR5X
- Digilent Arty A7-100T: raw Layer 2 Ethernet sidecar for the b-posit pipeline; USB for programming and console
- Arch Linux (Omarchy), kernel 6.18+

## Compilation Targets

Intended lowering paths, not an implemented end-to-end ThreeBody build:

```
Alex emits MLIR ->
  CPU:   arith/scf/llvm  -> mlir-opt -> LLVM -> native binary
  NPU:   aie/aievec/aiex -> MLIR-AIE -> Peano/LLVM -> XCLBIN
  GPU:   gpu/rocdl       -> MLIR GPU -> LLVM AMDGPU -> HSA code object
  FPGA:  handshake/hw/comb -> CIRCT -> Verilog -> Vivado -> bitstream
```

## Related Projects

- **Composer**: Compiler (Alex middle-end, MLIR backends)
- **Fidelity.Platform**: Display, Console, Compute, Perf subsystems
- **BAREWire**: IPC/memory/wire data-contract glue connecting actors and the FPGA sidecar
- **Warhol**: Three-target predecessor (CPU/GPU/NPU, no FPGA)
