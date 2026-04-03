# EECE235 — Digital Logic Design

A completed course repository containing all homeworks and projects from EECE235. All assignments were implemented in **Verilog HDL** and synthesized for the **Terasic MAX10 FPGA** development board.

---

## Topics Covered

| Category | Concepts |
|---|---|
| **Logic Design** | Boolean algebra, combinational logic, gate-level design, propagation delay |
| **HDL Development** | Verilog module design, structural vs. behavioral modeling, testbenches, VCD waveform simulation |
| **Finite State Machines** | Mealy/Moore FSMs, explicit state encoding, multi-state game engines |
| **Sequential Logic** | Registers, counters, BCD counters, edge detection, button debouncing |
| **Clock Management** | Clock dividers, multi-clock domain design (50 MHz → 1 kHz / 100 Hz / 100 kHz) |
| **Display Systems** | 7-segment decoder design, multiplexed multi-digit displays, decimal point control |
| **LED Matrix Driving** | 8×8 multiplexed matrix, row/column scanning, quadrant mapping |
| **Random Number Generation** | Pseudo-random counters, Linear Feedback Shift Registers (LFSR) |
| **FPGA Toolchain** | Quartus Prime synthesis, `.sof`/`.pof` programming files |

---

## Repository Structure

```
EECE235/
├── HW5/                        # Homework 5 — Combinational Logic with Gate Delays
│   ├── HW5.v
│   └── HW5TestBench.v
├── HW9ReactionTimer/           # Homework 9 — Reaction Timer
│   ├── ReactionTimer2025.v     # Top-level module
│   ├── reaction2.v             # BCD reaction timing logic
│   ├── reaction25.v            # Extended 4-digit display version
│   ├── ClockDivider100.v       # 50 MHz → 100 Hz divider
│   ├── ClockDivider1k.v        # 50 MHz → 1 kHz divider
│   ├── seg7.v                  # 7-segment BCD decoder
│   ├── ReactionTimer2025.sof   # FPGA programming file (JTAG)
│   └── ReactionTimer2025.pof   # FPGA programming file (EEPROM)
├── Project3GuessTheNumber/     # Project 3 — Guess the Number Game
│   └── GuessTheNumber.v
└── Proj4WhackAMole.v           # Project 4 — Whack-A-Mole Game
```

---

## Assignments

### HW5 — Combinational Logic with Gate Delays

Designed and verified a combinational logic circuit at the gate level using AND, OR, and NOT primitives. Each gate was assigned a 2-unit propagation delay to study timing behavior through the circuit.

- Implemented max-term (Product of Sums) logic synthesis
- Wrote a testbench that exhaustively stimulates all 16 input combinations
- Generated VCD waveform files for visual timing analysis

**Key concepts:** structural Verilog, gate delays, max-term logic, testbench methodology

---

### HW9 — Reaction Timer

A human reaction-time measurement game implemented as a 4-state FSM on the MAX10 board.

**Game flow:**
1. **IDLE** — Waiting for the player. Displays `0.00`.
2. **DELAY** — Pseudo-random wait (50–950 ms). LED[9] lights to indicate the game is armed.
3. **TIMING** — All LEDs illuminate; BCD counters begin counting milliseconds.
4. **DISPLAY** — Reaction time shown on HEX displays. LED pattern alternates.

**Hardware used:** 50 MHz oscillator, 6× HEX displays, 10× LEDs, 2× KEY buttons, DIP switches  
**Key concepts:** FSMs, BCD ripple counters, clock dividers, millisecond-precision timing

---

### Project 3 — Guess the Number

An interactive number-guessing game where the player tries to identify a randomly generated 2-digit number (0–99) within 7 attempts.

**Gameplay:**
- Feedback shown as **HI** (too high), **LO** (too low), or **OK** (correct)
- Remaining guesses tracked and displayed
- Wins and losses recorded across rounds in a stats register

**Hardware used:** 6× HEX displays, 2× KEY buttons, 10× SW switches, 10× LEDR LEDs  
**Key concepts:** pseudo-random generation, edge detection, hold-repeat key logic, FSM-based UI with 5 states (Input, Error, Feedback, Win, Stats)

---

### Project 4 — Whack-A-Mole

A real-time multiplexed LED matrix game — the most complex project in the course.

**Gameplay:**
- A "mole" appears at a random quadrant of an 8×8 LED matrix
- The player presses the corresponding button to "whack" it before the timer runs out
- 3 lives total; each miss or wrong button costs one life
- Score increases with each successful hit; the time window shrinks with each round
- **Easy mode:** 2.0 s per mole &nbsp;|&nbsp; **Hard mode:** 1.2 s per mole (minimum 0.6 s)

**Key subsystems:**
| Module | Description |
|---|---|
| `WhackFSM_QSMASH` | 7-state game FSM (Idle → Light → Wait → Check → Score → Next → Game Over) |
| `MatrixDriver2x2` | Multiplexed 8×8 LED matrix driver at 100 kHz scan rate |
| `SevenSeg` | 7-segment decoder supporting digits 0–9 and letters S, T, A, R, L, O, E |
| Clock dividers | 50 MHz → 100 kHz (matrix) and 100 Hz (game FSM) |
| LFSR | 8-bit linear feedback shift register for mole position randomization |

**Hardware used:** 8×8 LED matrix (GPIO), 4× GPIO buttons, 6× HEX displays, 10× LEDR, DIP switches  
**Key concepts:** hierarchical design, multiplexed matrix driving, LFSR, multi-clock domain FSM

---

## Technology Stack

| Tool / Component | Details |
|---|---|
| **Language** | Verilog HDL |
| **FPGA Board** | Terasic MAX10 (50 MHz on-board oscillator) |
| **EDA Toolchain** | Intel Quartus Prime (synthesis, place & route, programming) |
| **Simulation** | Verilog testbenches with VCD waveform output |
| **Inputs** | Push buttons (KEY), DIP switches (SW), GPIO buttons |
| **Outputs** | 7-segment displays (HEX0–5), LEDs (LEDR), GPIO matrix drivers |

---

## Design Patterns

- **Hierarchical module design** — complex systems decomposed into reusable submodules (dividers, decoders, drivers)
- **Explicit FSMs** — all projects use clearly defined state registers with parameterized state constants
- **Clock division** — single 50 MHz source divided to multiple derived clocks per subsystem
- **Multiplexed I/O** — 7-segment displays and LED matrix share drive lines, switched at high refresh rates to prevent flicker
- **BCD representation** — digit values stored and displayed as binary-coded decimal throughout
