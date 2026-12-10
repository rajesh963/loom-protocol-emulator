<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

# LOOM: a programmable protocol loom

**What this is.** LOOM is a general-purpose *protocol emulator*: four programmable threads queue
timed pin events into four hardware event schedulers, which drive 19 of the chip's 24 digital pins
with per-edge timing that does not depend on what the program is doing. A program and its data are
loaded over SPI at run time, so the same silicon can be a UART, an SPI controller or target, an I2C
controller, a PS/2 host, a 1-Wire master, a WS2812 driver — or a protocol that did not exist when
the chip was fabricated. No protocol is hard-wired.

![LOOM block diagram](images/block.svg)

## How it works

A conventional bit-banging CPU decides an edge time by when an instruction retires, so every
protocol becomes a cycle-counted loop. LOOM separates the two questions: `emit` enqueues
`(time, pin value)` into a 4-entry hardware queue, and the event scheduler applies the value on the
exact 33.33 MHz cycle the free-running 16-bit counter `TMR` reaches that time. The instruction stream
can branch, stall on a host FIFO, or wait for another protocol without touching an edge.

* **4 threads**, one shared instruction slot, one instruction per cycle. Program memory is
  1024 × 32 words (IHP `1024x32` SRAM macro; a 128-word flip-flop build is the area-safe fallback).
* **Fractional periods.** Each thread has a 12.4 fixed-point period register with a carry
  accumulator, so a 115200-baud bit cell (289.352 cycles at 33.33 MHz) is 289.375 cycles in the
  register — the divider is −80 ppm and the **RTL-measured** rate is 289.35 cycles/bit = 115.20 kBd
  (+0.001 %). The fractional carry means the phase error never accumulates.
* **Event kinds:** timed (`emit`), relative one-shot (`emitd`), absolute (`emita`), and
  edge-triggered (`emite`, fires on a pin-pattern match — the mechanism for target/slave
  protocols, with one-cycle reaction and no missed pulses).
* **Timed sampling.** `inat rd, t` latches the pin vector on a chosen cycle, giving decoders a
  jitter-free sample point.
* **Wave player.** Streams 16-bit pin patterns from data memory, one per fractional-period tick, for
  sustained high-rate waveforms (10BASE-T class).
* **Host link.** 4-wire SPI slave, mode 0, ≤ `clk/6` SCK (≈5.5 MHz at 33.33 MHz), 13 commands, 24-bit address space, level
  interrupt. Per-thread 8-byte FIFOs decouple host latency from wire timing.

**I/O capability.** Tiny Tapeout quotes ~10 ns pad round trip and ~66 MHz maximum output frequency
through the pad ring; inside the chip, LOOM's pin updates are scheduled at **1-cycle (30 ns)
granularity**, one event stream per thread (up to 33.3 M events/s per thread, 133 M/s aggregate), with
**1/16-cycle (1.875 ns) period resolution**, a wave player at up to **33.3 M patterns/s**, and a host
SPI link at **`clk/6` = 5.56 MHz**. These are design numbers, not silicon measurements.

Timing vocabulary: a 12.4 period register is `int[15:4].frac[3:0]`, unit 1/16 cycle = 1.875 ns at
33.33 MHz; time comparisons are modular over 16 bits, so `TMR` wraps every 1.966 ms and scheduling
look-ahead must stay below 983 µs. An event that is already due fires on the next cycle — an armed
edge is never dropped.

## Build results (hardened silicon image)

The submitted build is the SRAM 1024×32 + 32-word-DMEM configuration at **33.33 MHz** (`CLOCK_PERIOD`
30 ns), commit `d7bec7a`. The Tiny Tapeout flow reports: **GDS built, precheck 10/10, DRC/antenna
clean, timing closed at all three corners** (setup/hold WNS and TNS 0.0; worst setup slack **+1.6 ns**
at the 1.08 V/125 °C slow corner against a 30 ns period), **658 414 µm²** instance area (**54.5 %** of
the 1 208 170 µm² core; 518 231 µm² stdcells + a 140 183 µm² SRAM macro; 35 971 stdcell instances),
**8.60 mW** at VDD 1.2 V. These are flow results for the hardened netlist — **no silicon exists yet**.

## Program memory (SRAM build)

The tape-out candidate's instruction memory is one **IHP `RM_IHPSG13_1P_1024x32` SRAM macro**
(416.64 × 336.46 µm = 140 183 µm²) holding **1024 instruction words**, read in **one cycle**
(`A_DLY=1`). The host writes it through the normal `SET_ADDR`/`WRITE_MEM` command stream — but
**only while the owning threads are halted/disabled**; loading a program into an address range a
running thread is fetching from is not supported. `STOP`/`SET_PC`/`RUN` are the synchronisation
points, and a `TPC` write invalidates the thread's prefetched instruction. The **512-word reserve
build** (`tools/select_build.sh sram512`) trades 60 k µm² for a documented firmware limit: four
128-word slots at `0x000`/`0x080`/`0x100`/`0x180`, highest usable word 509. The flip-flop program
memory build exists for simulation and regression only — it measured 1 147 604 µm² and does not fit
8×4.

![Pinout](images/pinout.svg)

## Pinout

Tiny Tapeout gives 24 digital pads. LOOM spends 3 inputs and 2 outputs on the host link, leaving
**19 protocol pins**: 5 input-only, 6 output-only and 8 true bidirectional (open-drain capable via
`uio_oe`). *Any protocol function can be assigned to any protocol pin by firmware*; the names below
are the example assignment used by the documented example programs (`docs/examples_src/`, and
`sw/examples/` as the firmware workstream lands).

| Pad | Function | Notes |
|---|---|---|
| `ui[0]` | `H_CS_N` | host SPI chip select, active low |
| `ui[1]` | `H_SCK` | host SPI clock (sampled, 2-FF sync) |
| `ui[2]` | `H_MOSI` | host SPI data in |
| `ui[3]` | `UART_RX` | protocol input P11 |
| `ui[4]` | `SPI_CS_IN` | SPI-target chip select in, P12 |
| `ui[5]` | `TRIG_IN` | spare input / edge-event trigger, P13 |
| `ui[6]` | `WAVE_IN0` | 10BASE-T RX+ / generic, P14 |
| `ui[7]` | `WAVE_IN1` | 10BASE-T RX- / generic, P15 |
| `uo[0]` | `H_MISO` | host SPI data out |
| `uo[1]` | `H_IRQ` | interrupt to host, level |
| `uo[2]` | `UART_TX` | P10 |
| `uo[3]` | `SPI_CS_N` | SPI-controller chip select, P11 |
| `uo[4]` | `WS2812_DATA` | P12 |
| `uo[5]` | `SPARE_OUT` | P13 / generic output |
| `uo[6]` | `WAVE_OUT0` | 10BASE-T TX+ / generic, P14 |
| `uo[7]` | `WAVE_OUT1` | 10BASE-T TX- / generic, P15 |
| `uio[0]` | `I2C_SCL` | open drain, P0 |
| `uio[1]` | `I2C_SDA` | open drain, P1 |
| `uio[2]` | `PS2_CLK` | open drain, P2 |
| `uio[3]` | `PS2_DAT` | open drain, P3 |
| `uio[4]` | `ONEWIRE` | open drain, P4 |
| `uio[5]` | `SPI_SCK` | P5 (controller out / target in) |
| `uio[6]` | `SPI_MOSI` | P6 (controller out / target in) |
| `uio[7]` | `SPI_MISO` | P7 (controller in / target out) |

The instruction-level pin vector is 16 bits and overlaps input and output halves:
`pins_out[15:10] = uo_out[7:2]`, `pins_out[9:8]` = host outputs (writes ignored),
`pins_out[7:0] = uio_out[7:0]`; `pins_in[15:8] = ui_in[7:0]`, `pins_in[7:0] = uio_in[7:0]`;
`DIR[7:0] = uio_oe`. Every write to the pin register is masked with `0xFCFF`, so `P[9:8]` (the host
link's own outputs) can never be driven by firmware — `csrr POUT` after `out 0xFFFF` reads `0xFCFF`.
`ena` is ignored; `rst_n` is asynchronous and resets everything.

## How to test

Nothing is pre-programmed: the chip comes out of reset with all threads halted and waits for a host.

1. **Wire the host link.** `ui[0]=CS_N`, `ui[1]=SCK`, `ui[2]=MOSI`, `uo[0]=MISO`,
   `uo[1]=IRQ`, `clk` = 33.33 MHz, `rst_n` high. Any 4-wire SPI master up to `clk/6` ≈ 5.5 MHz works (1 MHz is plenty); the
   protocol needs no clock stretching and no dummy byte.
2. **PING.** Send `0D 5A`; MISO returns `80 A5`. This proves clock sampling, the command FSM and
   MISO all work.
3. **Load a program.** `SET_ADDR 0x000000` (`01 00 00 00`) then one `WRITE_MEM` (`02` + four
   payload bytes, LSB first) per instruction word. An assembly listing's `--format hex32` output is
   exactly what this expects.
4. **Start a thread.** `SET_PC` (`08` + thread byte + two address bytes), then `RUN` (`09` + mask).
5. **Watch a pin.** The simplest observable program is a 16-cycle square wave on `uo_out[2]`
   (P10): a thread with `setp` = 16 cycles (`0x0100`) and a two-event `emit` loop. The repo's
   integration test does exactly this and asserts 25 edges with every interval exactly 16 cycles.
6. **A UART.** Load the UART transmitter, `RUN` thread 0, then `TX_PUSH` (`06 t d`) a byte; the
   frame appears on `uo_out[5]` (P13) at 115200 baud, 8N1. `STATUS` (`0B`) and `RX_POP` (`07`)
   read back thread state and any bytes the firmware pushed.

Host-side reference code: the client in `host/` (Python, any SPI transport; the wire protocol above
is normative and `test/unit_host/run.sh` exercises it). The Tiny
Tapeout demo board host is an RP2350; the reference implementation bit-bangs the SPI master in PIO
because `H_MISO` is on `uo[0]` = GPIO33. A full byte-level protocol reference is in
`docs/host-protocol.md`, and every command's transfer count is documented there.

## Register / CSR summary

Per-thread bank: `0x00 TPERIOD` (12.4 period), `0x01 TMASK`, `0x02 TSTATUS` (`[1]=halt`,
`[0]=en`), `0x03 TFIFO` (`[11:8]=rx_count`, `[7:4]=tx_count`, `[1]=tx_full`, `[0]=rx_empty`),
`0x04 TNEXTT`, `0x05 TEQ`, `0x06 TEMASK`, `0x07 TECOND`, `0x08 TPC`. Thread code addresses its own
bank as `0x00`–`0x0F`; the host addresses thread *t* at `0x40 + 16t + n`.

Global: `0x10 POUT`, `0x11 PDIR`, `0x12 TMR`, `0x13 EVT`, `0x14 IRQ` (non-destructive read;
`ACK_IRQ` clears), `0x15 WCTRL`, `0x16 WADDR`, `0x17 WLEN`, `0x18 WPER`, `0x19 WSTATUS`
(`[1]=busy`, `[0]=done`), `0x1A/0x1B` capture (stretch), `0x1C GSTATUS` (`[8:5]=en[3:0]`,
`[0]=irq`). Host-only `0x20` = soft reset. `CAPCTRL`/`CAPSTAT` are the capture
engine's CSRs: RTL complete and unit-verified, silicon integration deferred to revision B (enabling
it aliases the wave player's 64-word DMEM), so they read as zero in the submitted build. The full field-level reference is
[`isa.md` §5](isa.md#5-csr-map).

## Host protocol summary

SPI mode 0, MSB first. Command byte first after CS falls (its MISO byte is `0x80` = accepted;
`0x81` busy is reserved). Then argument bytes (`0x00` on MISO), then payload bytes LSB first.
CS must stay low for a whole command.

| CMD | Command | Transfers | Payload |
|---|---|---|---|
| `01` | `SET_ADDR` | 4 | `a[23:0]` LSB first |
| `02` | `WRITE_MEM` | 5 | `w[31:0]` LSB first, address auto-increments |
| `03` | `READ_MEM` | 5 | 4 bytes out on the transfers after the command |
| `04` | `WRITE_CSR` | 4 | `csr`, `d[15:0]` |
| `05` | `READ_CSR` | 4 | 2 bytes out |
| `06` | `TX_PUSH` | 3 | `t[1:0]`, byte → thread RX FIFO |
| `07` | `RX_POP` | 3 | 1 byte out from thread TX FIFO |
| `08` | `SET_PC` | 4 | `t[1:0]`, `pc[15:0]` |
| `09` | `RUN` | 2 | `mask[3:0]` |
| `0A` | `STOP` | 2 | `mask[3:0]` |
| `0B` | `STATUS` | 5 | 4 status bytes (thread 0..3) |
| `0C` | `ACK_IRQ` | 1 | clears the IRQ latch |
| `0D` | `PING` | 2 | returns `A5` |

A thread status byte is `[7]=halt`, `[6]=en`, `[5]=tx_full`, `[4]=tx_empty`, `[3]=rx_full`,
`[2]=rx_empty`, `[1:0]=00`. `H_IRQ` is a sticky level set by the `irq` instruction (CSR `0x14`)
and cleared only by `ACK_IRQ`; FIFO conditions do not raise it.

## Example programs

| Program | Pins | Rate | Strategy |
|---|---|---|---|
| UART TX / RX | UART_TX, UART_RX | 9600–921600 | periodic `emit`; hunt + `waitd`/`in` |
| SPI controller modes 0–3 | SPI_SCK/MOSI/CS, SPI_MISO | 1.04–1.06 MHz SCK measured (1.63 MHz ceiling) | two events per bit, `PERIOD` = half period |
| SPI target | re-mux to `uio[5..7]` | as master | `emite` pattern match |
| I2C controller / target | I2C_SCL/SDA | 100 / 400 kHz | open-drain `DIR` + fractional `waitd` |
| PS/2 host / device | PS2_CLK/DAT | 10–16.7 kHz | `waitp` edge detect, `in` sample |
| 1-Wire master | ONEWIRE | standard/fast | chained `waitd` (60 µs units) |
| WS2812 driver | WS2812_DATA | 800 kHz | `emitd` edge pairs, 75-cycle bit |
| wave player demo | WAVE_OUT0 | ≤ 33.3 M patterns/s | DMEM pattern stream |
| USB 1.1 low-speed TX (stretch) | D+ on one pin (single-ended prototype) | 1.5 Mbit/s (22.2 cycles/bit) | periodic `emit` × NRZI/stuffing/CRC16 firmware |
| USB 1.1 low-speed RX decode + ACK (v2, post-freeze) | D+ / D− (differential) | 1.4981–1.4982 Mbit/s | 22.25-cycle grid sampler + NRZI/unstuff/CRC-5/16/EOP; **RTL-verified** via model-derived pin replay (identical DMEM image + summary, ACK symbol decodes); ACK functional-only (199.8 bit times — measured ceiling); SRAM-1024 build |
| JTAG TAP controller (v2, post-freeze) | TCK/TMS/TDI out, TDO in | TCK 31–39 cycles (mean 959 kHz) | chained `waitd` pulses, `in` on TDO; 115 instructions |
| CAN 2.0A transmitter (v2, post-freeze) | TXD, RXD poll | **499.85 kbit/s** (−0.03 %) | `setp` 66.6875 cycles/bit, one `emit`/bit, CRC-15 + stuffing firmware |
| DMX512 transmitter (v2, post-freeze) | DMX (8N2, needs RS-485) | **250.03 kbaud** (+0.015 %) | `setp` 133.3125 cycles/bit + `emit`/cell; BREAK/MAB via `waitd`; 512 slots / 22.7 ms |
| MIDI 1.0 transmitter (v2, post-freeze) | MIDI (8N1, needs current-loop output) | **31250.6 baud** (+0.002 %) | `setp` 1066.6875 cycles/bit + `emit`/bit; bytes from the RX FIFO |
| NEC-IR transmitter (v2, post-freeze) | IR (carrier-gated, needs LED driver) | **38.00 kHz** (−0.01 %); 67.5 ms/frame | scheduler-synthesised carrier half-cells + pulse-distance envelope |
| SWD target (v2, post-freeze) | SWCLK in, SWDIO bidir | SWCLK **694 kHz** clean ceiling | probe-clocked `waitp` edge waits + ADIv5 DP/AP subset; SRAM-1024 build |
| HDMI-CEC initiator (v2, post-freeze) | CEC open-drain | **416.7 bit/s**, 52.5 ms/frame | 12.4 `waitd` phase chunks (START/header/opcode) |
| Ethernet frame TX (stretch) | TXD on one pin, Manchester | **2.0833 Mbit/s** (4.167 Mbaud) | `setp` 8-cycle cells + firmware CRC-32; RTL-verified, 64-byte minimum frames |

Ready-to-assemble sources are in `docs/examples_src/`; the walkthroughs (with timing budgets and
the reasoning) are in `docs/examples.md`. The assembler is `python3 -m sw.loom_asm`.

## External hardware

The chip is digital-only, 3.3 V I/O on the demo board. What each demo needs:

* **UART**: a USB-serial adapter (3.3 V) — TX/RX only, no flow control.
* **I2C**: two pull-up resistors (4.7 kΩ to 3.3 V) on `uio[0]`/`uio[1]`; the chip provides the
  open-drain drive itself.
* **1-Wire / PS/2**: a 4.7 kΩ pull-up on each open-drain line.
* **SPI**: one external SPI device, or a second LOOM pin group looped back for a self-test.
* **WS2812**: an LED strip (5 V, level-shift or a 3.3 V-compatible strip).
* **USB low-speed / 10BASE-T** (stretch): external transceivers — the pads are digital and the chip
  does line coding, framing and CRC in firmware, not electrical signalling.

No PMOD, no external clock and no analog block is required for the core protocol demonstrations.
