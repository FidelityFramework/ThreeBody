# Three Body

How much further can better arithmetic carry a chaotic simulation — and can it
find its way back without a stored trajectory?

ThreeBody is being built to demonstrate posit/quire arithmetic's potential for
higher effective precision, a longer useful numerical horizon, and live numerical
reversal. The first experiment follows three gravitating point masses forward,
flips their momenta, and recomputes their return. It compares b-posit32 + quire
with IEEE FP64 and FP64 + Kahan, using an independent high-precision reference,
conservation diagnostics, and reversal residuals to measure the advantage.

The ambition is a more distant useful Lyapunov break point: a later crossing of a
declared error tolerance under the same dynamics, not a change to the physical
Lyapunov exponent. The simulation design below sets out the reference and reversal
protocol that will make that comparison assessable.

**Status:** design work; `src/` is a placeholder. The numerical experiment is the
core demonstration. Compiler preservation and boundary checks support it, and a
larger heterogeneous simulation extends it toward four processor architectures:

| Regime | Processor | Why |
|--------|-----------|-----|
| Close encounters | FPGA (b-posit arithmetic) | Exact accumulation within the quire's finite capacity |
| Medium distance | GPU (SIMT) | Parallel force computation with a measured error budget |
| Far field | NPU / GPU | Candidate approximation paths; the force model and error contract remain to be settled |
| Orchestration | CPU | Timestep integration, regime classification |

The intended compilation path is one Clef codebase through
[Composer](https://github.com/speakez-tools/Composer), the Alex middle-end, and MLIR
backends. See [the simulation design](docs/simulation-design.md) for the controlled
experiment and [the synthesis](docs/gustafson-synthesis-design.md) for its wider scope.

[Reversing a three-body computation](docs/prediction-and-reversal.md) examines
what the new complexity result means for this experiment. It includes a
quaternion constraint for the Program Hypergraph and a small orbit calculation
that returns exactly while predicting the wrong distance.

## Project Structure

```
docs/       Design documents
src/        Clef source
```

## Key Technologies

- **Clef** -- Concurrent language targeting heterogeneous compute
- **B-posit arithmetic** -- Intended bposit32 configuration: eS=5, rS=6, with an 800-bit quire (25 × 32-bit words). Exact accumulation requires representable products and coverage of every partial sum; it does not recover earlier input or arithmetic error. Standard posit is a separate format with a different quire layout.
- **Prospero/Olivier** -- Actor supervision across all four processors
- **BAREWire** -- Data-contract and transport glue connecting actors and the FPGA sidecar over Layer 2 Ethernet
- **Platform.Display** -- Native Wayland rendering (no WebView)

## Hardware

- ASUS ROG Z13 Flow (Strix Halo: Zen 5 + RDNA 3.5 + XDNA 2)
- Digilent Arty A7-100T (FPGA sidecar over Layer 2 Ethernet, RJ45)

> **Why Layer 2 Ethernet.** Latency dominates this workload: close-encounter
> regimes hand work to the FPGA and need the result back inside a timestep, so
> round-trip cost matters more than raw bandwidth. Raw Layer 2 frames over RJ45
> — with a planned host eBPF/XDP bridge and no IP stack in the data path — are
> the selected design to test on this board. End-to-end latency and the userspace
> handoff still need implementation and measurement. The board's USB connection
> serves programming and console duties. See [the transport rationale](docs/fpga-transport.md).

## License

[MIT](LICENSE)
