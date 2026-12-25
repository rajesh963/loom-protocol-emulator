# Submission-form answers (paste-ready)

**Status: SUBMITTED — 2026-12-25.** The official Google Form
(`https://docs.google.com/forms/d/e/1FAIpQLSedL7exSkltl9oOoXaoSXMcSUmv0WwTRk4mNAC9xCSn_HaEyQ/viewform`)
was filled from this file and returned **"Your response has been recorded."**
The submitted facts are in `.form/payload.json` (working copy) and summarised in
`docs/SUBMISSION_CHECKLIST.md`. Judge tag: **`submission-2`**. Contact email used:
**rajeshmalladi23@gmail.com**. One entry per team — do not resubmit; corrections go
to `asic-competition@janestreet.com`.

**Original note (form was not open):** as of 2026-12-10 both the [competition blog post](https://blog.janestreet.com/protocol-emulator-asic-competition/)
and the [Tiny Tapeout competition page](https://tinytapeout.com/competitions/jane-street-tt-protocol-emulator/)
say *"a final submission form will be added closer to the deadline"*. Deadline:
**11:59 pm AoE (Anywhere on Earth), 18 January 2027**. The sign-up form only
collects an email so Jane Street can send the submission link.

When the form opens, paste the fields below.

## Identity / contact

| Field | Value |
|---|---|
| Name | Rajesh Malladi |
| Email | rajeshmalladi963@gmail.com |
| Affiliation | *(none)* |
| Team | Solo |
| Repo URL | https://github.com/rajesh963/loom-protocol-emulator |
| Public repo? | Yes (public since 2026-11-17) |
| Release / tag | https://github.com/rajesh963/loom-protocol-emulator/releases/tag/submission-2 (tag `submission-2`, current; `submission-1` is the tape-out-only release) |
| Design SHA (frozen tape-out) | `7d2fb2f` |
| Project name | LOOM — a programmable protocol loom |
| Top module | `tt_um_rajesh963_loom` · 8×4 tiles · IHP CMOS5L · 33.33 MHz shipped design point |

## Short description (one paragraph)

LOOM is an open-source, general-purpose protocol emulator ASIC for the Tiny
Tapeout IHP CMOS5L shuttle. It has no protocol hardblocks: four programmable
threads whose pin transitions are driven by a hardware event scheduler (absolute,
relative and edge-triggered events, with 1/16-cycle fractional periods), so every
pin edge lands on the exact cycle it was scheduled for regardless of what the
firmware is doing. Protocols are programs loaded over an SPI host bridge after
fabrication; the repo ships an assembler, an ISA spec, a cycle-accurate golden
model, a host client, and 20 example firmware programs covering 15 protocol
families — UART, SPI (master modes 0–3 and target), I²C (controller 100/400 kHz
and target, both RTL-verified), PS/2, 1-Wire, WS2812, USB 1.1 low-speed TX and
RX/ACK (both RTL-verified), Ethernet-class Manchester frame TX (RTL-verified),
JTAG TAP, CAN 2.0A, DMX512, MIDI, NEC-IR, SWD target and HDMI-CEC.

## Build results (Tiny Tapeout flow — no custom GDS)

| | |
|---|---|
| GDS | built with `tt-gds-action@ttihp27a` (LibreLane) |
| Precheck | **10/10 checks passed** (KLayout SG13CMOS5L DRC, pins, boundary, layers, cell names, analog, Verilog syntax) |
| Routing / antenna | 0 violations |
| Area | 658,414 µm² = **54.5 %** of the 1,208,172 µm² core (518,231 std-cell + 140,183 SRAM macro; 35,971 std cells) |
| Timing | closed at **33.33 MHz** (CLOCK_PERIOD 30 ns); 0 setup/hold violations at all three PVT corners; worst setup slack **+1.60 ns** at the slow corner |
| Power | **8.60 mW** |
| Memory | one IHP `RM_IHPSG13_1P_1024x32` SRAM (1024×32) + 32×16 DMEM |

## Verification (summary for the "verification approach" field)

- **RTL: 65/65 tests pass on both memory builds** (FF and SRAM-1024; ≈315 s each),
  reproducible from a clean clone.
- **Gate-level: 65 tests, 61 pass / 4 skips (measured** in CI run `48467471086`, 3,302 s) on the hardened netlist
  (the 4 skips are the RTL-backdoor-dependent tests; CI evidence is `results.xml`
  plus the job-log matrix).
- **100/100 differential co-simulation seeds** against an independent,
  specification-derived cycle-accurate model, comparing the full pin trace *and*
  the full architectural state cycle-by-cycle.
- **Formal:** three bounded proofs (FIFO/queue bounds k=8, core reset/event
  properties k=6, host command ordering k=6) plus a **conditional** bounded
  scheduler-invariant harness (k=16) whose enqueue-due-time invariants are
  exercised on the RTL; the harness is not yet a no-late-edge theorem and the
  docs say exactly why (unreached covers, undetected late-cycle mutation).
- **Measured architectural ceilings**, documented with arithmetic rather than
  claimed: true 10BASE-T is out of reach at 33.33 MHz (20 Mbaud = 1.67
  cycles/cell; single-issue IPC ≈2.4× over budget; measured same-code ceiling
  3.03 Mbit/s); USB RX ACK is functional-only at ≈199.8 bit times vs the 7.5
  allowed; SWD target is clean to 694 kHz SWCLK.
- AI-assisted workflow is disclosed in `docs/writeup.md` §"How AI tools were used".

## Links to paste

- Repo: https://github.com/rajesh963/loom-protocol-emulator
- Write-up: https://github.com/rajesh963/loom-protocol-emulator/blob/master/docs/writeup.md
- Architecture + ISA: https://github.com/rajesh963/loom-protocol-emulator/blob/master/docs/architecture.md · https://github.com/rajesh963/loom-protocol-emulator/blob/master/docs/isa.md
- Verification evidence: https://github.com/rajesh963/loom-protocol-emulator/blob/master/docs/verification.md
- Results (GDS/precheck/timing/power/GL): https://github.com/rajesh963/loom-protocol-emulator/blob/master/docs/results.md
- Interactive RTL module explorer (live): https://rajesh963.github.io/loom-protocol-emulator/modules/
- 3D GDS viewer (Tiny Tapeout): https://gds-viewer.tinytapeout.com/?pdk=ihp-sg13cmos5l&model=https%3A%2F%2Frajesh963.github.io%2Floom-protocol-emulator%2Ftinytapeout.oas
- Release: https://github.com/rajesh963/loom-protocol-emulator/releases/tag/submission-2

## Honest limitations (include if the form asks; do not omit)

- True IEEE 802.3 10BASE-T is not physically defensible on this build; the chip
  demonstrates Manchester framing + firmware CRC-32 at 2.083 Mbit/s instead, with
  the measured arithmetic for the ceiling.
- USB is a single-ended low-speed prototype: TX is timing-exact and RTL-verified;
  RX/ACK is RTL-verified by model-derived replay but the ACK is functional-only
  (≈199.8 bit times late), and full enumeration is not implemented.
- The capture/record-replay engine is RTL-complete but excluded from this
  revision (DMEM port aliasing) — documented as revision B.
- No silicon measurements exist yet; every number above is simulation, flow
  sign-off, or gate-level evidence.
