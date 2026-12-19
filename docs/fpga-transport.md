# FPGA Transport: Layer 2 Ethernet and the Host USB Adapter

> **Status:** design rationale. Records *why* the FPGA sidecar link is raw Layer 2
> over RJ45 rather than the board's USB port, so the decision is not re-litigated
> from scratch later. Confidence is marked per claim; the load-bearing numbers are
> flagged for confirmation against primary sources before they appear in a talk.

## The decision

The planned Arty A7-100T sidecar communicates with the host over **raw Layer 2 Ethernet
frames on RJ45**, bridged on the host side with eBPF/XDP. No IP stack in the data
path. This describes the intended transport, not an implemented host-to-FPGA loop.

The logical path is CPU userspace simulation → host transmit handoff → host USB-C
Ethernet adapter → raw Ethernet frame → Arty PHY, FPGA MAC and arithmetic pipeline
→ result frame through the same physical link → host receive/XDP handoff → userspace
continuation. BAREWire supplies data-contract and transport glue. It is not the
arithmetic engine, and eBPF is not where the posit/quire force kernel runs.
The userspace handoff, request/result schemas, correlation and failure handling,
MAC implementation, and target bitstream remain to be specified and built.
No particular socket, queue, EtherType, or zero-copy guarantee is implied here.

For the reversal experiment the returned value must also preserve the declared
numeric representation and error contract. Latency, batching, or a retry must not
silently change reduction order or replay a state update.

The **Arty's USB-UART/JTAG connection** remains the programming and console
channel. The host's USB-C Ethernet adapter is part of the data path. Raw Layer 2
avoids IP processing; it does not remove USB transfers, adapter buffering or host
scheduling from the end-to-end cost. The actual adapter, driver and supported
XDP/AF_XDP modes must be recorded before making a zero-copy or latency claim.

The numerical contract and complete placement cost are developed in
[Arithmetic Construction and Placement](https://clef-lang.com/docs/internals/numerics/arithmetic-construction-and-placement/),
with the broader experiment in
[Pondering Fearless Parallelism](https://clef-lang.com/blog/pondering-fearless-parallelism/).

## Why not USB — the mechanism, not the folklore

The reflexive objection to USB is "it has a stack." True but imprecise, and the
precise version is stronger.

**The Arty's USB port is not a data path.** The board's own bindings say so:
`ArtyA7_100T.Bindings.clef` defines `uart_tx` and `uart_rx` as *"USB-UART TX from
FPGA"* / *"RX to FPGA"*, and HelloArty's monitor reads `/dev/ttyUSB1`. The
connector fronts an FTDI bridge presenting JTAG on one channel and a UART on the
other. Artix-7 has no hard USB device controller and the board carries no ULPI
PHY, so "USB" here means **a serial port tunnelled over USB** — not bulk transfer.

That stacks three latency sources, none of which are bandwidth problems:

| source | cost | can it be tuned away? |
| --- | --- | --- |
| UART serialisation | per-byte, with start/stop framing | only by raising baud, which has a hard ceiling |
| USB host scheduling | transfers wait for a host-polled slot on 125 µs microframe boundaries | no — the device cannot shorten its own wait |
| FTDI latency timer | small transfers buffer until the timer expires | floor is 1 ms; **default is 16 ms** |

The FTDI timer can dominate small replies, but its configured value is not the
whole round-trip time. Buffer fill, driver behavior, UART serialization, host
scheduling, and FPGA computation all matter. The figures above are estimates to
verify on this board, not a measured latency floor for every transaction.

## Why Layer 2 is the selected path

At 100 Mbit/s, 64 bytes serialize in **5.12 µs**, before Ethernet wire overhead,
inter-frame spacing, the return frame, or processing. Native-driver XDP can act
early in receive processing, but that fact does not establish the cost of the
userspace handoff or a complete request/reply. A tens-of-microseconds round trip
is a design hypothesis to measure, not a benchmark already obtained.

**Round-trip latency is important for this workload.** A close-encounter regime
hands work to the FPGA and needs the answer within a timestep. Raw Layer 2 avoids
an IP data path and uses the board's Ethernet interface, making it the selected
route to test against the available USB-UART path. The advantage must include
host USB transfers and scheduling, FPGA compute, frame overhead, and batching,
not wire rate alone.

## The honest counterpoints

Recorded so the decision can be revisited on evidence rather than re-argued from
memory.

1. **USB 2.0 High Speed has more raw bandwidth** — 480 Mbit/s against 100BASE-T's
   100 Mbit/s. But that ceiling requires a real USB device controller this board
   does not have. Through an FTDI UART it is unreachable, so the comparison is
   theoretical.
2. **PCIe is not exposed on this board.** It is a possible transport for a
   different hardware design, not an available alternative in this setup; its
   end-to-end advantage would also need measurement.
3. **Ethernet is not free.** It needs a 10/100 MAC in fabric, where the FTDI
   bridge is already on the board and costs no logic. Real work, but well-trodden.

## The constraints to measure: bandwidth and latency

100BASE-T has a raw ceiling of **12.5 MB/s**, with lower usable payload throughput.
Both latency and bandwidth remain open measurements; the payload budget depends
on a number not yet computed:

> **Open item — compute the per-timestep payload.** How many bytes of
> close-encounter state cross the link each timestep? Include request/result layouts, batching, wire overhead, and
> the timestep deadline. The measured budget may support this choice or reopen it.

This is the number to measure early. It is also the number that would justify
PCIe-class hardware if the demo outgrows the Arty.

## Claims to confirm before a talk

- **FTDI latency timer: 16 ms default, 1 ms floor.** This is the load-bearing
  figure in the whole argument. Confirm against the FT2232H datasheet and the
  driver documentation.
- **Arty A7 Ethernet PHY is 10/100, not gigabit.** Affects the bandwidth headroom
  above, not the latency conclusion. Confirm against the Arty A7 reference manual.
- **XDP round-trip figures.** The single-digit-microsecond host-side claim is
  an initial estimate, not a measurement of this hardware or the full userspace path. Worth
  a bench number before it goes on a slide.

## A possible second use for USB

Not a data path, but potentially a *payload* path: if the project home-rolls
bitstream loading to bypass OpenFPGALoader, the JTAG channel is where that would
live. Configuration is throughput-tolerant and latency-indifferent — exactly the
profile USB serves well and Layer 2 does not especially. The two links would then
have clean, separate roles rather than competing for one.
