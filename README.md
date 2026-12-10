![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/fpga/badge.svg)

# LOOM: a programmable protocol loom

**LOOM is a protocol emulator**: four programmable threads, a hardware event scheduler, and exact
timing. A thread does not toggle pins — it enqueues `(time, pin value)` events into a 4-deep hardware
queue, and the scheduler applies each one on the exact cycle it is due (33.33 MHz shipped). The instruction stream
can branch, stall on a host FIFO, or wait for another protocol without moving an edge, and four
threads run four protocols concurrently on 19 pins. Nothing is hard-wired: a protocol is a program
loaded over SPI after the chip is fabricated, so the same silicon is a UART, an SPI controller *and*
target, an I2C controller, a PS/2 host, a 1-Wire master, a WS2812 driver — or something invented next
year. Discrete logic blocks would have needed a mask; LOOM needs an assembler.

```
                          ┌──────────────────────────────────────────────────────┐
                          │  tt_um_rajesh963_loom      IHP CMOS5L 8x4            │
                          │  33.33 MHz · 19 protocol pins · ~1.0 mm²             │
  ┌──────────┐  SPI      ├──────────────────────────────────────────────────────┤
  │ host MCU │  mode 0    │  ┌─────────────┐   ┌────────────┐                    │
  │ (RP2350) │  ≤10 MHz   │  │ host bridge │   │ 4 threads  │                    │
  │  loads   │ ─────────▶ │  │ 13 commands │──▶│ 1 per cycle│                    │
  │  program │ ◀───────── │  │ 8×8 FIFOs   │   │ 4 × R0-R7  │                    │
  │  streams │ MISO/IRQ   │  └──────┬──────┘   │ PERIOD 12.4│                    │
  └──────────┘            │         │          └──────┬─────┘                    │
                          │         │   ┌───────────────┘                        │
                          │         ▼   ▼                                        │
                          │  ┌──────────────┐  ┌──────────────┐   ┌────────┐     │
                          │  │ PMEM 1024×32 │  │ 4× event     │   │ wave   │     │
                          │  │ DMEM 64×16   │  │ schedulers,  │   │ player │     │
                          │  └──────────────┘  │ depth 4 each │   └────────┘     │
                          │                    └──────┬───────┘                  │
                          │   priority: t0 > t1 > t2 > t3 > OUT, wave overrides  │
                          │                    ▼                                 │
                          │  19 pins: ui[7:3] in · uo[7:2] out · uio[7:0] bidir  │
                          └──────────────────────────────────────────────────────┘
```

Read [`docs/writeup.md`](docs/writeup.md) for the argument, [`docs/architecture.md`](docs/architecture.md)
for how it works, [`docs/isa.md`](docs/isa.md) for the instruction set, and
[`docs/examples.md`](docs/examples.md) for protocols with verified code.

## How this submission maps to the judging criteria

The FAQ says there is no fixed weighting, that **flexibility is the main thing**, and that the
write-up will be weighed heavily. Mapped row by row:

| Criterion (FAQ) | How LOOM answers it | Evidence in repo |
|---|---|---|
| **Flexibility is the main thing** — reprogrammable for protocols it wasn't designed for | **No protocol hardblocks.** Protocols are *programs loaded over SPI after fabrication*; the ISA exists to express timing (event enqueue, fractional periods, absolute waits, timed sampling, shifts/masks). The same datapath runs **20 programs across 15 protocol families** *(as of `5ed0d87`)* — **9 exercised by RTL tests** (the newest is USB-LS RX decode/ACK at `b73c27f`), the rest golden-model verified with independent decoders | `sw/examples/`, [`docs/examples.md`](docs/examples.md), [`docs/isa.md`](docs/isa.md) |
| **Which protocols are demonstrated** | UART TX, RX and loopback; SPI controller **modes 0–3** *and* SPI target; I²C controller 100 kHz **and 400 kHz** and I²C target; PS/2 target; 1-Wire master; WS2812; **USB low-speed TX** + **RX decode/ACK** (stretch, **RTL-verified**); **Ethernet frame TX** at 2.0833 Mbit/s with firmware CRC-32 (**RTL-verified**); and post-freeze firmware — **JTAG TAP**, **CAN 2.0A TX**, **DMX512 TX**, **MIDI TX**, **NEC-IR TX**, **SWD target**, **HDMI-CEC initiator** (model-verified, with measured ceilings where they hit the IPC wall) — **20 programs covering 15 protocol families** *(as of `5ed0d87`)* | `sw/examples/README.md`, `test/test_protocols.py` (9/9 protocol tests passing) |
| **Anything unique the architecture makes possible** | Absolute-timeline multi-protocol scheduling; 1-cycle timed sampling as an in-system analyser primitive; a DMEM wave player (33.3 M patterns/s); capture/record-replay RTL (unit-verified, revision B for silicon); host bridge + Python toolchain making the chip a *protocol workstation* — see [`docs/writeup.md` §8](docs/writeup.md#8-extensibility-after-fabrication) "Beyond the obvious" | `docs/writeup.md` §8, `test/unit_wave` |
| **How it was designed and verified** | Independent spec-derived golden model + **100/100 random-program differential co-simulation**, cycle-exact on the pin trace *and* full architectural state; **65-test cocotb suite on both memory builds** (host, ISA, timing, co-sim, protocol VIPs); **3 bounded formal proofs** (yosys SMT2 + z3); gate-level run of the hardened netlist; clean-clone reproducibility | [`docs/verification.md`](docs/verification.md) |
| **Write-up readability, new techniques explained** | A narrative write-up (problem → insight → fractional-timing math → honest results → comparison → AI workflow) plus the **flow-attempt log** that shows exactly how the area and timing problems were found and fixed | [`docs/writeup.md`](docs/writeup.md), [`docs/FLOW_STATUS.md`](docs/FLOW_STATUS.md) |

**Rules compliance.** We use the required Tiny Tapeout flow — `tt-gds-action@ttihp27a` (LibreLane) on
IHP CMOS5L, 8×4 tiles, with the standard `precheck` and gate-level jobs; **no custom GDS flow**. The
design uses **one IHP SRAM macro** (`RM_IHPSG13_1P_1024x32`, 1024 × 32) for instruction memory, which
the competition FAQ explicitly allows. The program is loaded by the host over SPI — this is the
"how does the program get loaded" answer in hardware.

### The hardened die

The 8×4 tile as placed and routed (rendered from the flow's own GDS artifact), and a detail view showing
the SRAM instruction-memory macro beside the standard-cell logic:

![GDS render of the 8×4 LOOM die](docs/images/gds_render.png)

![GDS detail: SRAM macro + logic](docs/images/gds_detail.png)

Result of attempt 8 (`d7bec7a`): **658 414 µm² instance area (54.5 % of the core), 35 971 instances,
timing closed at 33.33 MHz with +1.6 ns slow-corner margin, 8.60 mW, precheck 10/10.**

## Explore the design (interactive hierarchy)

`viewer/index.html` is a self-contained module explorer for the RTL — no build
step, no dependencies. It shows the hierarchy the way the RTL is instantiated
(top → `u_core`/`u_mem`/`u_host`/`u_wave` → threads, event scheduler, CSRs,
FIFOs, memory, wave player), with per-block details, badges and spec references.

```bash
xdg-open viewer/index.html        # or open the file in any browser
```

- **Online:** <https://rajesh963.github.io/loom-protocol-emulator/modules/> — deployed together with the 3D GDS viewer
- **The die in 3D:** <https://gds-viewer.tinytapeout.com/?pdk=ihp-sg13cmos5l&model=https%3A%2F%2Frajesh963.github.io%2Floom-protocol-emulator%2Ftinytapeout.oas> · landing page with both: <https://rajesh963.github.io/loom-protocol-emulator/>
- **Deep links:** `viewer/index.html#/u_core/thread0` opens a specific module
- **SiliconPulse compatible:** `viewer/loom.diagram.json` uses the `diagram.v1`
  schema (validated against their schema, nested modules included) and loads into
  [siliconpulse-3d](https://github.com/rajesh963/siliconpulse-3d) via
  *Architecture → Load JSON* — see [viewer/README.md](viewer/README.md#siliconpulse-compatible--how-to-view-loom-in-a-siliconpulse-3d-fork)
  for the exact fork-and-import steps
- regenerate with `python3 viewer/gen_diagram.py` (see [viewer/README.md](viewer/README.md))

![LOOM module explorer — top level](docs/images/module_explorer_top.png)

![LOOM module explorer — loom_core internals](docs/images/module_explorer_core.png)

## The competition

This is an entry to the [Jane Street × Tiny Tapeout protocol emulator ASIC
competition](https://blog.janestreet.com/protocol-emulator-asic-competition/): design an
open-source, general-purpose, *reprogrammable* protocol emulator, harden it through the Tiny Tapeout
flow on IHP 130 nm CMOS5L, maximum 8×4 tiles, and submit by **2027-01-18** for the March 2027
shuttle. Start with UART, SPI and I2C; stretch goals are low-speed USB and 10 Mbit Ethernet. The
judging is explicitly about *flexibility* — can the chip be reprogrammed to support protocols it was
not designed for — plus how the design was verified and how well the write-up explains it.

## Why this is not another PIO or PRU

Both RP2040 PIO and TI PRU make a pin transition *be* an instruction. LOOM makes the pin transition a
*scheduled event* and lets the CPU get on with the program:

| | RP2040 PIO | TI PRU | **LOOM** |
|---|---|---|---|
| timing source | SM instruction issue, 16.8-divided SM clock | instruction issue at 200 MHz | hardware comparator against a 16-bit cycle counter |
| fractional baud | yes (16.8 divider — average rate exact) | no (cycle-counted loops) | yes — 12.4 per-thread period, drift-free carry, per **edge** (115200 → 0x1216 at 33.33 MHz) |
| edge-triggered events | no | no | **yes** — `emite` fires on a pin-pattern match in hardware |
| timed sampling | no | no | **yes** — `inat` latches pins on a chosen cycle |
| wave player | no (DMA→FIFO is host-paced) | no | **yes** — DMEM patterns at a 12.4 period, 33.3 M patterns/s |
| host streaming | 4-deep FIFOs + DMA | shared memory / RPMsg | 8-byte FIFOs per thread, SPI bridge with IRQ, no DMA needed |
| program size | 32 words shared per 4 SMs, per block | 8 KB IRAM | 1024 words, relocatable, 4 threads |
| what it is worst at | code-shaped timing | code-shaped timing + clock rate | small memory, no interrupts |

The defensible claim is not raw toggle rate — a 133 MHz PIO wins that — it is that **timing belongs
to the schedule, not to the code**: adding a feature, restructuring a loop, loading another protocol
on another thread, or a slow host cannot move an edge. See
[`docs/writeup.md` §9](docs/writeup.md) for the honest limitations.

## Features

* **4 threads**, one instruction/cycle shared issue slot, work-conserving round robin; a stalled
  thread never blocks the others and never affects an edge.
* **Event scheduler per thread**, depth 4, four kinds: periodic (`emit`), relative (`emitd`),
  absolute (`emita`), edge-triggered (`emite`).
* **12.4 fixed-point periods** (1/16 cycle = 1.875 ns at 33.33 MHz) with a carry accumulator —
  UART 115200 is measured at **115.20 kBd (+0.001 %)** and does not drift.
* **Timed sampling** (`inat`/`waitu`/`waitd`) with a fractional-delay chain that cannot drift.
* **Wave player**: 1–64 patterns of 16 pin bits, 12.4 period, loop/one-shot, up to 33.3 M patterns/s.
* **Protocol work in firmware, not hardware**: Ethernet framing + Manchester line coding + a CRC-32 FCS, USB NRZI/bit-stuffing/CRC16, I²C ACK and clock stretching are all verified programs on this datapath.
* **19 protocol pins** — 14 drivable, 13 readable, 8 true bidirectional with per-pin `DIR` for
  open-drain (I2C/PS/2/1-Wire without external buffers).
* **SPI host bridge**: mode 0, ≤ 10 MHz, 13 commands, 24-bit address space, level IRQ,
  per-thread 8-byte FIFOs.
* **Reset-complete, single clock, synthesizable Verilog-2005** with no vendor primitives except the
  optional IHP SRAM macro.
* **Two build variants**: 128-word FF PMEM (zero flow risk) and 1024-word SRAM PMEM (flagship).

## Pinout

The 24 Tiny Tapeout pads: 3 inputs and 2 outputs are the host SPI link, leaving 19 protocol pins.
Names are the example firmware assignment; **every protocol function can be moved to any protocol
pin by software**.

| Pad | Function | Pad | Function |
|---|---|---|---|
| `ui[0]` | `H_CS_N` — host SPI select | `uo[0]` | `H_MISO` — host SPI out |
| `ui[1]` | `H_SCK` — host SPI clock | `uo[1]` | `H_IRQ` — interrupt (level) |
| `ui[2]` | `H_MOSI` — host SPI in | `uo[2]` | `UART_TX` |
| `ui[3]` | `UART_RX` | `uo[3]` | `SPI_CS_N` |
| `ui[4]` | `SPI_CS_IN` (SPI target select) | `uo[4]` | `WS2812_DATA` |
| `ui[5]` | `TRIG_IN` (spare input) | `uo[5]` | `SPARE_OUT` |
| `ui[6]` | `WAVE_IN0` (10BASE-T RX+) | `uo[6]` | `WAVE_OUT0` |
| `ui[7]` | `WAVE_IN1` (10BASE-T RX-) | `uo[7]` | `WAVE_OUT1` |
| `uio[0]` | `I2C_SCL` (open drain) | `uio[4]` | `ONEWIRE` (open drain) |
| `uio[1]` | `I2C_SDA` (open drain) | `uio[5]` | `SPI_SCK` |
| `uio[2]` | `PS2_CLK` (open drain) | `uio[6]` | `SPI_MOSI` |
| `uio[3]` | `PS2_DAT` (open drain) | `uio[7]` | `SPI_MISO` |

`clk` = **33.33 MHz** (the shipped clock; 60 MHz failed timing — see [flow status](docs/FLOW_STATUS.md)), `rst_n` asynchronous active low, `ena` ignored; the design accepts 10–66 MHz with the firmware constants re-swept. The full
pad map, the instruction-level pin vector and the in/out overlap are in
[`docs/architecture.md` §5](docs/architecture.md#5-pins) and [`docs/images/pinout.svg`](docs/images/pinout.svg).

## Repository layout

```
loom/
├── rtl/            synthesisable Verilog-2005 (the design)
│   ├── loom_core.v        4 threads, scheduler, ALU, event queues, CSRs
│   ├── loom_mem.v         PMEM (FF or IHP SRAM) + DMEM
│   ├── loom_host.v        SPI slave host bridge, 13-command FSM, IRQ latch
│   ├── loom_wave.v        wave player
│   ├── loom_capture.v     capture engine (stretch: unit-verified, silicon integration rev B)
│   ├── loom_fifo.v        FIFO primitive (unit-test helper)
│   ├── loom_bus.vh        FROZEN: opcodes, CSRs, host commands
│   └── tt_um_rajesh963_loom.v   top level, TT pin mapping
├── src/            files compiled by the Tiny Tapeout flow (mirror of rtl/ + config.json)
├── sw/             assembler (loom_asm.py), golden ISA model, ISA tables (isa.py), program gen
├── host/           Python host-protocol client + MicroPython/PIO reference snippets  [in progress]
├── test/           iverilog/cocotb benches: unit_core, unit_host, unit_wave, integration, VIPs
├── formal/         bounded proofs (yosys write_smt2 + z3)                             [in progress]
├── tools/          sync_src.sh, area_synth.sh, helpers                               [area script in progress]
├── docs/           datasheet, architecture, ISA, host protocol, examples, verification, write-up
├── info.yaml       Tiny Tapeout project metadata (8×4, 33.33 MHz, source_files, pinout)
└── spec/           the frozen architecture/interface spec and ownership map
```

## Quickstart

Requires `iverilog` (Icarus 12) and Python 3 (stdlib only for the toolchain; `../.venv/bin/python`
has cocotb/yosys for the fuller flow).

```sh
# 1. ISA tables and the assembler's self-test
python3 -m sw.isa

# 2. assemble any protocol example (sources in docs/examples_src/, more in sw/examples/)
python3 -m sw.loom_asm docs/examples_src/uart_tx.asm -o uart_tx.hex \
        --format hex32 --rom-words 1024 --fill 0x02000000 --lst uart_tx.lst --sym uart_tx.sym

# 3. run the self-checking RTL benches
bash test/unit_core/run.sh        # two concurrent periodic streams, exact intervals
bash test/unit_host/run.sh        # all 13 host commands at 10 MHz and 100 kHz SCK
bash test/unit_wave/run.sh        # wave player pattern walk / loop / done
bash test/integration/run.sh      # host loads PMEM, runs a thread, 16-cycle square wave

# 4. drive the chip from a host: the reference client lives in host/ (in progress) and
#    speaks the byte protocol specified in docs/host-protocol.md §1-§4; test/host.py is the
#    cocotb-side driver used by the benches above.
```

Protocols are demonstrated by assembling and running a program: `docs/examples_src/uart_tx.asm`
plus the host loader gives a 115200-baud frame on `uo[5]` (the integration bench already does the
equivalent end-to-end run with a 16-cycle square wave).

The end-to-end story — load a program, start a thread, watch a protocol appear on a pin — is in
[`docs/host-protocol.md` §5](docs/host-protocol.md#5-captured-wire-traces).

## Verification

Landed RTL, `make` from `test/` (Icarus Verilog 12 + cocotb): **65 tests, 65 PASS, 0 FAIL, 0 SKIP** —
both configurations run the matrix in ≈315 s per configuration (FF build and `make SRAM_SIM=1024`), and the
the design is frozen at `7d2fb2f`, the 65-test verification tip is `b73c27f` (also 65/65 from a clean clone) — and the `test` GitHub Actions workflow reproduces that matrix on every push; the golden-model self-test
(`sw/examples/model_selftest.py`) passes **186/186 checks** over every firmware example, so these
claims are CI-verifiable. Two independent implementations — hand-written RTL and a
Python golden model written from the spec — agree on the exact cycle of every pin transition and on
the full architectural state for 100/100 random programs. The two I²C gates that were skipped during
bring-up are now closed: VER-007 was a real firmware bug (SCL-first byte boundary) and VER-006 a VIP
artifact (illegal clock-stretch injection).

| Suite | Result | What it proves |
|---|---|---|
| host link | **PASS** | all 13 commands, global-CSR read matrix, FIFOs, IRQ/ACK, CS-abort, STATUS |
| ISA | **22/22 PASS** | every mnemonic; coverage meta-test covers every mnemonic |
| timing | **7/7 PASS** | drift-free fractional stream, UART 115200 at the shipped clock, `waitu` jitter-free, `inat` exact-cycle sample, `emite` latency, 4 concurrent periods, queue back-pressure (`max_eq = 4`) |
| differential co-sim | **PASS** | 100/100 random programs cycle-exact on the full `(pins_out, DIR)` trace **and** architectural state; 12/12 pull/reactive seeds; 6/6 hand-written; 0 artefacts |
| protocol VIPs | **9/9 PASS** | UART TX, UART back-to-back decoder, UART RX, SPI modes 0–3, SPI target, I2C 100 kHz + 400 kHz + clock stretching, I2C target |
| USB low-speed TX | **2/2 PASS** | NRZI + sync + DATA0 PID + CRC16 + bit stuffing + EOP, decoded independently |
| Ethernet frame TX | **1/1 PASS** | 802.3 Manchester, 64-byte minimum frame, firmware CRC-32, cells at exactly 8.000 cycles (2.0833 Mbit/s), 0.00-cycle edge residual — two host-preloaded frames decoded from the RTL pin trace (FCS `0xF57743B9` / `0x696CF29E`) |
| USB-LS RX decode/ACK (v2 firmware) | **RTL-verified** (1/1 PASS) | 357-word program, SRAM-1024 build only. **Method: model-derived pin replay** — the golden model's cycle-by-cycle differential D+/D− stimulus is recorded and replayed byte-identically into the RTL with the same program/PC; the RTL produces an **identical 32-word DMEM image** and the identical summary `[2,0xC3,0x00,0x01,0x01]`, and the ACK symbol decodes (SYNC + PID `0xD2` + EOP). Model decode evidence: SETUP CRC-5 `0x02`, DATA0 `GET_DESCRIPTOR` byte-exact, CRC-16 `0x94DD`, ±0.25 % host drift. ACK remains **functional-only at 199.8 bit times** — a measured architectural ceiling vs USB LS's 7.5 ([examples §8.1](docs/examples.md), [results §10](docs/results.md)) |
| USB-LS RX pin path | **1/1 PASS** | chip high-Z after reset; testbench drives differential D+/D− through the open-drain pad model, RTL `pins_in` decoded by the reference receiver — 0 pad-path mismatches at ±0.25 % drift. Proves the pin path + algorithm, **not** enumeration; the RX *firmware* has its own row above |
| JTAG / CAN / DMX / MIDI / NEC-IR / SWD / CEC (v2 firmware) | **model-verified** (RTL tests pending) | independent decoders: JTAG (TCK mean 959 kHz), CAN (**499.85 kbit/s**), DMX512 (**250.03 kbaud**), MIDI (**31250.6 baud**), NEC-IR (**38.00 kHz**), **SWD target** (SWCLK **694 kHz** ceiling, IDCODE/FAULT/dropped-write), **HDMI-CEC** (**416.7 bit/s**, 52.5 ms frame); RTL tests pending |
| formal | **3 proofs + 1 conditional invariant harness PASS** | bounded proofs, `yosys write_smt2` + `yosys-smtbmc -s z3`: FIFO/queue k=8, core reset+event k=6, host command ordering k=6, plus **(v2) conditional bounded scheduler-invariant harness k=16** (`formal/h_sched.v`, `83a9352`/`f15933e`): duplicate-`fv0` harness bug fixed, P5 enqueue due-time invariants **exercised**, but fired-event/head covers unreached and a +1-cycle-late mutation undetected ⇒ P1–P4 unexercised, claim conditional ([verification §5.1](docs/verification.md)) |
| gate-level | **✅ PASSED (64-test suite) — `64/60/4` (tests/pass/skip); measured `TESTS=65 PASS=61 FAIL=0 SKIP=4` (run `48467471086`, 3 302 s)** | run `44068106013` on `7d2fb2f`, 2 739.85 s; skips are the four RTL-backdoor tests. First run was `57/60`: DMEM was zeroed only by an unsynthesised `initial`, so GL read X and it reached MISO; fixed by `start_loom()` zeroing all 64 DMEM words over the host port. Evidence is `results.xml` + log (no GL FST is produced) |
| **`gds` + `precheck`** | **✅ PASSED 10/10** | attempt 8 (`d7bec7a`), ~2.5 h, DRT 0 violations; **658 414 µm² (54.5 % of core), 35 971 instances, timing closed at all three corners (worst setup +1.6 ns slow), 8.60 mW**, DRC/antenna clean — see [flow status](docs/FLOW_STATUS.md) |

The bring-up caught **sixteen real deviations** worth reading as evidence the methodology works,
including a host global-CSR read-path bug (VER-003), unmasked `pins_out[9:8]` (VER-001), a three-way
a computed-jump/`pc+1` bug where the golden model was right and the RTL wrong (VER-000), a `TFIFO`
layout disagreement (VER-002), an undriven DMEM address (VER-004), an `INAT` register-bank
truncation (VER-013) and peripheral event-chain pollution (VER-014) — all closed with regressions.
Detail in [`docs/verification.md` §9](docs/verification.md#9-results), including how the two I²C gates
closed and why one was a design bug and one a test bug.

**Flow status, reported as measured — the area problem is solved.** Three hardening attempts on the
FF (flop-array) build failed on area (1 147 604 / 1 190 170 / 1 223 970 µm² against an 8×4 budget of
≤ ~750 k µm²), and the probes were informative: relaxing `MAX_FANOUT_CONSTRAINT` and dropping the
clock to 25 MHz both made it *worse*, localising the 305 304 µm² of buffers (27 % of the design) to
ABC's SCL sequential-mapping pass — constraint knobs are a dead end, structure is the lever.
**Attempt 3 (SRAM 1024×32 macro + 32-word DMEM) measured 622 401 µm² = 51.5 % raw area ratio /
44.7 % flow utilisation (movable area over the free, non-macro core area) — a −46 % area
reduction**. Attempt 4 fixed the placement-mode check and reached global routing, where the 16.67 ns
clock also failed setup (**WNS −4.125 ns, TNS −1658.6**, 20.8 ns path) — and **attempt 5 at 33.33 MHz
closed setup** (`RSZ-0098 No setup violations found`, 3 177 hold endpoints repaired). The routing abort
turned out to be neither congestion nor timing: the netlist held **four stray `IOPadOut16mA` cells
(57 600 µm², 12 % of moved cell area) that ABC had mapped onto internal high-fanout nets** because the
IO library was in the synthesis set — and a Tiny Tapeout design owns no pads, so IO placement never
placed them. **Attempt 6 excluded `sg13cmos5l_IOPad*`** — the IO-pad fix worked, and every stage through global
routing finished in **15 minutes**; detailed routing then ran 5 h 45 m and was **cancelled at GitHub
Actions' 6-hour cap with 6 violations left**, root-caused (measured, not guessed) to the template's
`GRT_ALLOW_CONGESTION: true` handing 47 track overflows to DRT. **Attempt 7 made it worse** (5 198
violations left) — the router knob was never the lever. **Attempt 8 attacked placement instead**
(routability-driven placement, now that the stray pads are gone, plus target density 60 → 50 %):
detailed routing converged **28 461 → … → 0** and the full flow finished in **~2.5 h**.

**✅ GDS BUILD PASSED · PRECHECK 10/10 · DRC/antenna clean · timing closed at all three corners ·
8.60 mW.** The submitted build is **658 414 µm² (54.5 % of the core, 35 971 instances) at 33.33 MHz**
with worst setup slack **+1.6 ns** at the slow corner. Gate level was `57/60`, with one root cause
(DMEM zeroed by an unsynthesised simulation-only `initial`, so GL started undefined and X reached MISO),
fixed in `7d2fb2f`, and the rerun is green at **`64/60/4`** on the then-current 64-test suite (measured `TESTS=65 PASS=61 FAIL=0 SKIP=4` (run `48467471086`, 3 302 s)) — all four CI jobs
pass on that SHA. **No silicon measurements exist.** Both build
configurations pass the full **65/65 simulation matrix (0 skips)**, with the design frozen at `7d2fb2f` and the 65-test verification tip at `b73c27f`. Canonical log:
[`docs/FLOW_STATUS.md`](docs/FLOW_STATUS.md); tables in [`docs/results.md`](docs/results.md).

## Documentation

| Document | Contents |
|---|---|
| [`docs/info.md`](docs/info.md) | Tiny Tapeout datasheet: how it works, how to test, pinout, CSR summary |
| [`docs/writeup.md`](docs/writeup.md) | the competition write-up: problem, insight, timing math, results, comparison, AI workflow |
| [`docs/architecture.md`](docs/architecture.md) | beginner-friendly architecture: scheduler semantics, memory, area strategy |
| [`docs/isa.md`](docs/isa.md) | full ISA reference, CSR map, assembler syntax, worked UART tutorial |
| [`docs/host-protocol.md`](docs/host-protocol.md) | byte-level SPI protocol with captured wire traces |
| [`docs/examples.md`](docs/examples.md) | per-protocol walkthroughs with timing budgets and verified code |
| [`docs/verification.md`](docs/verification.md) | verification methodology and results tables |
| [`docs/results.md`](docs/results.md) | area, timing, sign-off |
| [`docs/FLOW_STATUS.md`](docs/FLOW_STATUS.md) | canonical LibreLane attempt log (what failed, measured numbers, diagnosis, fix) |
| [`docs/SUBMISSION_CHECKLIST.md`](docs/SUBMISSION_CHECKLIST.md) | what must be true before submitting |
| [`spec/ARCHITECTURE.md`](spec/ARCHITECTURE.md) | the frozen architecture and interface specification |
| [`docs/images/`](docs/images/) | hand-written SVG diagrams (block, pinout, timing, event queue) |

## How we used AI tools

The competition asks for this to be documented, so: the design was built by an **AI agent team**
(DeepSeek Harness) under human direction, starting from a human-frozen specification
(`spec/ARCHITECTURE.md` + `rtl/loom_bus.vh`) that every artefact — RTL, assembler, ISA model, host
client, tests, this README — was generated against by separate agents with per-file ownership
(`spec/OWNERS.md`). AI did the broad, mechanical layers well: testbench scaffolding, the assembler
and relocation records, the golden model, the 13-command host client, hand-written SVG diagrams and
first drafts of every document. It also produced confidently wrong details — a 6-bit opcode field
that silently turned `jmp` into `nop`, CSR bit diagrams wider than a 16-bit read, an ambiguous
`waitp` encoding — all caught by cross-checking artefacts against each other and fixing the source
of truth, never the symptom. The discipline that made the collaboration productive is the same one
that makes the verification credible: derive documents from machine-readable sources, execute every
example before publishing it, and never let a claim exist without an artefact. The full account is
in [`docs/writeup.md` §11](docs/writeup.md).

## License

Apache License 2.0 — see [LICENSE](LICENSE). The design is open source so others can build on it
(the competition requires this). Tiny Tapeout tooling and the IHP PDK carry their own licenses.

## Links

* [Tiny Tapeout](https://tinytapeout.com/) · [protocol emulator competition](https://blog.janestreet.com/protocol-emulator-asic-competition/) · [IHP CMOS5L](https://www.ihp-microelectronics.com/)
* [`docs/writeup.md`](docs/writeup.md) — start here if you read one document.
