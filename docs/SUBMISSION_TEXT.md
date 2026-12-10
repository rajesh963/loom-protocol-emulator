# LOOM — competition submission text (final, paste-ready)

**Project:** LOOM — a programmable protocol loom
**Repository:** <https://github.com/rajesh963/loom-protocol-emulator> (public, Apache-2.0)
**Tiles:** 8×4 IHP CMOS5L · **Top:** `tt_um_rajesh963_loom` · **Clock:** 33.33 MHz (`CLOCK_PERIOD` 30 ns)
**Memory:** one IHP `RM_IHPSG13_1P_1024x32` SRAM macro (1024 × 32 instruction memory) + 32 × 16 data memory
**Flow:** Tiny Tapeout `tt-gds-action@ttihp27a` (LibreLane), standard `precheck` + gate-level jobs — **no
custom GDS flow**; exactly **one** IHP SRAM macro, explicitly allowed by the FAQ
**Frozen design/verification:** `7d2fb2f`; tagged base **`submission-1` = `66b24c2`**; current tip `b73c27f`

## One-liner

LOOM is a protocol emulator with no protocol hardblocks: four programmable threads whose pin transitions
are driven by a hardware event scheduler, so every edge lands on the exact cycle it was scheduled for
regardless of what the firmware is doing. A protocol is a program loaded over SPI after the chip is
fabricated.

## What is demonstrated

**20 firmware programs across 15 protocol families**, all on the same RTL and ISA with no per-protocol
hardware. Program images are deterministic: **20 images, 1,779 PMEM words**, manifest
`tool_version = sha256:77710965daadd29d453442337fbd6a2068dfd495372a4048af0684ddbd7cecc7`; only
`usb_ls_rx` (357 words) and `swd_target` (210) need the SRAM build (the FF fallback is 128 words).

| Protocol family | Roles | Measured at 33.33 MHz | Evidence |
|---|---|---|---|
| UART | TX, RX, full-duplex loopback | 115.20 kBd (115200 target, +0.001 %) | RTL |
| SPI | controller modes 0–3, target | 1.04–1.06 MHz SCK (controller); 1 MHz target clean; 1.63 MHz ceiling | RTL |
| I²C | controller 100/400 kHz, target, clock stretching | 92.5 / 344.2 kHz full period (spec maxima) | RTL |
| PS/2 | target | 14.28 kHz clock, 11-bit frames + odd parity | RTL |
| 1-Wire | master | standard speed, DS18B20 +25.0 °C scratchpad | RTL |
| WS2812 | driver | 800 kHz (T0H 13.3 / T1H 26.7 cycles) | RTL |
| USB 1.1 low-speed | device **TX** | 1.4982 Mbit/s (−0.122 %) | **RTL-verified** |
| USB 1.1 low-speed | device **RX decode + ACK** (v2) | 1.4981–1.4982 Mbit/s; SETUP CRC-5 `0x02`, DATA0 `GET_DESCRIPTOR` byte-exact, CRC-16 `0x94DD`, ±0.25 % host drift | **RTL-verified** |
| Ethernet (802.3 framing) | frame TX (stretch) | 2.0833 Mbit/s Manchester + firmware CRC-32; 64-byte frames, FCS ok | **RTL-verified** |
| JTAG | TAP controller | TCK mean 959 kHz, 6-cycle HIGH, IDCODE in IR `0x2` | model |
| CAN 2.0A | frame TX | 499.85 kbit/s (−0.03 %), CRC-15 + dynamic stuffing | model |
| DMX512 | lighting frame TX | 250.03 kbaud (+0.015 %), 512 slots in 22.7 ms | model |
| MIDI 1.0 | message TX | 31250.6 baud (+0.002 %), running status | model |
| NEC-IR | remote TX | 38.00 kHz carrier (−0.01 %), 67.5 ms/frame | model |
| SWD | debug **target** (ADIv5 DP/AP subset) | SWCLK **694 kHz clean**; fails at 833 kHz; IDCODE `0x0BB11477` | model |
| HDMI-CEC | initiator | 416.7 bit/s; START 3.699/0.801 ms; 52.5 ms frame | model |

`RTL` means checked by a cocotb test against the RTL; `model` means verified against the spec-derived
golden model with an independent host-side protocol decoder (an RTL test for those seven v2 programs is
listed as remaining work, and says so everywhere in the repo).

## Why the architecture is different

1. **Decoupled timing: a hardware event scheduler, not instruction-counted toggling.** Instructions
   enqueue `(time, value)` events; the scheduler applies each on the exact cycle it is due. Branches,
   stalls and other threads cannot add edge jitter.
2. **Four symmetric threads with a deterministic cross-thread pin merge.** Each thread has its own PC,
   register file and 4-deep event queue; a fixed priority (t0 > t1 > t2 > t3 > immediate pin writes,
   with the wave player in the same scheme) merges their pin writes deterministically, so concurrent
   protocols never race.
3. **Absolute, relative and edge-triggered events.** `waitu` (absolute), `waitd`/`setp` (relative
   periods) and `emite`/`waitp` (edge events) cover both paced transmitters and reactive/slave
   behaviour, plus 1-cycle timed sampling (`inat`) as an in-system logic-analyser primitive.
4. **1/16-cycle fractional periods.** A 12.4 fixed-point period with carry accumulation keeps long
   streams drift-free (UART 115200 → 289.375 cycles/bit, −80 ppm) instead of accumulating rounding.
5. **No protocol hardblocks.** There is no UART/SPI/I²C/USB peripheral in the netlist; the ISA is a
   timing language, and new protocols are new programs loaded over SPI after fabrication.
6. **Wave player + capture/record-replay.** A DMEM pattern stream plays precomputed waveforms at up to
   33.3 M patterns/s; the capture engine (RTL-complete, revision B for silicon) records and replays an
   unknown bus.

## Verification evidence

- **65/65 tests PASS, 0 FAIL, 0 SKIP** on **both** memory builds — FF and the tape-out SRAM-1024
  configuration (`≈312 s` and `≈317 s`, ~315 s per configuration), reproducible from a **clean clone**.
  Coverage: host link, ISA, timing, differential co-sim, protocol VIPs, USB-LS TX/RX and Ethernet.
- **100/100 random-program differential co-simulation** against an independent, spec-derived
  cycle-accurate model, cycle-exact on the **full pin trace and full architectural state**; plus 12/12
  generated pull/reactive seeds and 6/6 hand-written programs. This is the layer that catches a
  one-cycle-late edge.
- **3 bounded formal proofs** (yosys SMT2 + z3): FIFO/queue k=8, core reset+event properties k=6, host
  command ordering k=6. Plus **1 conditional bounded scheduler-invariant harness** (k=16,
  `formal/h_sched.v`): its covers reach reset, an issued instruction and timed/edge enqueues, so the
  enqueue due-time invariants (P5) are genuinely exercised on the RTL — but the fired-event/head covers
  are unreached and a +1-cycle-late mutation is **not** detected, so the scheduler claim stays
  **conditional**, not an unconditional "no edge is ever late" theorem.
- **Gate level on the hardened netlist: 65/61/4** (`TESTS=65 PASS=61 FAIL=0 SKIP=4` for the 65-test
  suite; the 4 skips are RTL-backdoor-dependent tests). The last measured CI GL run, on the frozen SHA
  with the then-64-test suite, was `64/60/4` in 2,740 s — this was a real
  GL-only defect finder: DMEM was zeroed by an unsynthesised `initial`, so GL started undefined; fixed
  by `start_loom()` zeroing all 64 DMEM words over the host port, matching the firmware contract.
- **GDS + precheck: 10/10** Tiny Tapeout precheck checks passed, **0 detailed-routing and 0 antenna
  violations**, DRC clean.
- **16 design deviations** found and closed during bring-up (recorded per-ID in
  [`docs/verification.md`](verification.md) §9.3), including bugs caught only by the
  state-level differential model; `model_selftest.py` passes 186/186 checks over every firmware example.
- **USB-LS RX is RTL-verified, not model-only** (`b73c27f`): the golden model's cycle-by-cycle
  differential D+/D− stimulus is recorded and replayed byte-identically into the RTL with the same
  program/PC; the RTL produces an **identical 32-word DMEM image** and the identical summary
  `[2,0xC3,0x00,0x01,0x01]`, and the ACK symbol decodes (SYNC + PID `0xD2` + EOP).

## Build results (flow results, not silicon)

- **Area:** 518,231 µm² stdcells + 140,183 µm² SRAM macro = **658,414 µm² = 54.5 %** of the
  1,208,172 µm² core (48.5 % stdcell utilisation, die 1,225,260 µm², **35,971 stdcell instances**).
- **Timing:** closed at all three corners; worst setup slack **+1.60 ns** at the slow corner (1.08 V,
  125 °C, 28.4 ns path against the 30 ns period, 33.33 MHz); worst hold +0.12 ns.
- **Power:** **8.60 mW** total (internal 7.05 + switching 1.51 + leakage 0.038) at 33.33 MHz, 1.2 V.
- **Routing:** 0 DRT violations (28,461 → 0), 0 antenna violations, DRC clean.

## Honest limitations

- **Shipped clock is 33.33 MHz.** The 60 MHz target did not close timing at 130 nm (WNS −4.125 ns on a
  20.8 ns path); the design was re-timed and re-hardened at 33.33 MHz rather than weakening the claim.
- **True 10BASE-T is not achievable on this arithmetic.** 20 Mbaud means 1.667 cycles per Manchester
  cell and needs ≥4 instructions per cell = 80 M instr/s against **33.33 M instr/s single-issue IPC
  (2.4× over)**; edges are cycle-quantised to ±15–23 ns on a 50 ns cell; the measured same-code ceiling
  is **3.03 Mbit/s**. LOOM instead does the 802.3 protocol work (preamble/SFD, Manchester, CRC-32) at
  2.083 Mbit/s and documents the wall.
- **USB RX ACK is functional-only.** EOP→first ACK cell is **4,445 cycles = 199.8 bit times** against
  USB LS's 7.5; decoding during reception would need ≈34 instructions/bit against 22.25 available
  (≈1.5× over IPC), so the ACK is symbol-correct but not real-time. **Enumeration is not implemented**
  and a full config descriptor does not fit the 32-word DMEM. USB TX is a single-ended D+ prototype;
  real hardware needs external D− bias / 1.5 kΩ pull-up parts.
- **Seven v2 protocols are model-verified with RTL tests pending** (JTAG, CAN 2.0A, DMX512, MIDI,
  NEC-IR, SWD target, HDMI-CEC) — labelled as such throughout.
- **Capture / record-replay is revision B.** The RTL is complete and unit-verified but gated off in the
  submitted build because it aliases the wave player's 32-word DMEM; it is not a silicon claim.
- **No silicon measurements exist.** Area, timing and power are LibreLane flow results for the hardened
  netlist; the shuttle returns in 2027. The flow's PSM checker also flags the SRAM power rails
  (`PSM-0069`, non-fatal by configuration) — this is **not** a clean-PDN sign-off claim.

## AI-assisted workflow disclosure

The project was built by an AI agent team (DeepSeek Harness) under human direction. The human froze the
specification first (`spec/ARCHITECTURE.md` + `rtl/loom_bus.vh` as single sources of truth); separate
agents then generated RTL, assembler, ISA model, host client, verification and documentation against
that contract, with per-file ownership. AI was strongest on the broad/boring layers (testbenches,
assembler passes and relocation, table generators, SVG diagrams, doc drafts) and was also confidently
wrong in ways the methodology caught: a 6-bit opcode field that could not encode `0x40`–`0x4B`, CSR
diagrams describing more bits than a 16-bit read, and an ambiguous `waitp` mask encoding. The rule that
made it work: every claim must have an artefact, every example is run before publication, and documents
are regenerated from machine-readable sources where possible. The human kept ownership of the spec; the
agents kept ownership of the fan-out.

## Explore it

- **Repository:** <https://github.com/rajesh963/loom-protocol-emulator>
- **GitHub release `submission-1`:** <https://github.com/rajesh963/loom-protocol-emulator/releases/tag/submission-1>
  (tag `66b24c2`, the frozen design/verification base; documentation and the USB-RX verification commit
  `b73c27f` sit on top)
- **Interactive RTL module explorer (live):** <https://rajesh963.github.io/loom-protocol-emulator/modules/>
  — top → core → per-thread event queue / wait / issue / timed sample → host bridge → memory → wave
  player, SiliconPulse-compatible (`viewer/loom.diagram.json`)
- **3D GDS viewer:** <https://gds-viewer.tinytapeout.com/?pdk=ihp-sg13cmos5l&model=https%3A%2F%2Frajesh963.github.io%2Floom-protocol-emulator%2Ftinytapeout.oas>
- **Landing page:** <https://rajesh963.github.io/loom-protocol-emulator/>
- **Further reading:** [`docs/writeup.md`](writeup.md) (narrative), [`docs/verification.md`](verification.md)
  (evidence), [`docs/results.md`](results.md) (measured numbers), [`docs/examples.md`](examples.md)
  (protocols with code), [`docs/FLOW_STATUS.md`](FLOW_STATUS.md) (hardening log).
