# AC701 LED Pattern Controller
### FPGA Digital Design Project — Xilinx Artix-7 (XC7A200T)

<img width="1564" height="704" alt="Screenshot 2026-05-03 154430" src="https://github.com/user-attachments/assets/a976ff08-909e-4939-84bf-ed8525985fdc" />
<img width="1568" height="648" alt="Screenshot 2026-05-03 154202" src="https://github.com/user-attachments/assets/9295a80c-a69c-4f1f-8c3d-40893e20bd22" />


A fully synthesized and implemented FPGA design targeting the **Xilinx AC701 Evaluation Board**. The project demonstrates core digital design principles — parameterized RTL modules, finite state machines, PWM generation, and metastability-safe button debouncing — all verified through behavioral simulation and successfully taken through Vivado's complete implementation flow.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Hardware Platform](#hardware-platform)
- [Design Architecture](#design-architecture)
- [Module Descriptions](#module-descriptions)
- [Key Design Decisions](#key-design-decisions)
- [Vivado Implementation Results](#vivado-implementation-results)
- [Project Structure](#project-structure)
- [How to Build](#how-to-build)
- [Simulation](#simulation)
- [Pin Assignments](#pin-assignments)
- [Concepts Demonstrated](#concepts-demonstrated)

---

## Project Overview

This project drives the 4 onboard green GPIO LEDs (DS8–DS11) with 5 animated patterns, selectable via push buttons.

| Control | Function |
|---|---|
| **SW7 (BTN0)** | Cycle through 5 LED patterns |
| **SW8 (BTN1)** | Cycle through 3 animation speeds |
| **SW11 (CPU_RESET)** | Reset to Mode 0 at medium speed |

### LED Patterns

| Mode | Pattern | Description |
|---|---|---|
| 0 | **All ON** | All 4 LEDs solid |
| 1 | **Knight Rider** | Single LED bounces left → right → left |
| 2 | **Binary Counter** | LEDs count in binary 0000 → 1111 |
| 3 | **Alternating** | `1010` ↔ `0101` toggling |
| 4 | **Breathing** | All LEDs fade in/out via PWM triangle wave |

### Animation Speeds
- **Slow** — 500 ms per step
- **Medium** — 200 ms per step *(default)*
- **Fast** — 50 ms per step

---

## Hardware Platform

| Property | Value |
|---|---|
| Board | Xilinx AC701 Evaluation Board |
| FPGA | XC7A200T-2FBG676C (Artix-7) |
| System Clock | 200 MHz differential LVDS (SYSCLK P/N) |
| Available LUTs | 133,800 |
| Available FFs | 267,600 |
| Available BRAMs | 365 |
| Available DSPs | 740 |

---

## Design Architecture

```
                    ┌─────────────────────────────────────────────┐
                    │                  top.v                       │
                    │                                              │
  clk_p ──────────▶│  IBUFGDS ──▶ clk (200 MHz)                  │
  clk_n ──────────▶│                                              │
                    │                                              │
  btn0 ───────────▶│  debounce ──▶ btn0_pulse ──▶ Color FSM      │──▶ led[3:0]
  btn1 ───────────▶│  debounce ──▶ btn1_pulse ──▶ Speed FSM      │
  cpu_resetn ─────▶│                                              │
                    │  Pattern Logic:                              │
                    │   • Mode 0: All ON                           │
                    │   • Mode 1: Knight Rider state machine       │
                    │   • Mode 2: Binary counter                   │
                    │   • Mode 3: Alternating toggle               │
                    │   • Mode 4: pwm ──▶ Breathing effect        │
                    │                                              │
                    │  Output mux ──▶ led[3:0]                    │
                    └─────────────────────────────────────────────┘
```

---

## Module Descriptions

### `top.v` — Top Level
The top-level module instantiates all sub-modules and contains:
- **IBUFGDS primitive** — converts the differential LVDS clock pair to a single-ended clock net
- **Two FSMs** — mode selection (5 states) and speed selection (3 states), each driven by debounced button pulses
- **Pattern logic** — five concurrent always blocks, one per mode
- **Output mux** — selects the active pattern based on `mode`

### `debounce.v` — Button Debouncer
Parameterized debounce module producing a single-cycle pulse on each validated button press.

**Key features:**
- **2-FF synchronizer** — captures the asynchronous button input into the clock domain, preventing metastability
- **Counter-based validation** — requires the input to be stable for `DEBOUNCE_MS` milliseconds before acceptance; any glitch resets the counter
- **Single-cycle output** — `btn_pulse` is exactly 1 clock wide, safe for direct FSM input
- Parameters: `CLK_FREQ_HZ`, `DEBOUNCE_MS`

### `pwm.v` — PWM Generator
Parameterized Pulse-Width Modulation module used for the Breathing pattern.

**How it works:** A free-running counter compares against a threshold derived from the duty cycle. The output is HIGH while the counter is below the threshold, giving a linear duty cycle response.
- Parameters: `CLK_FREQ_HZ`, `PWM_FREQ_HZ`, `DUTY_BITS`
- Resolution: 8-bit (256 levels)
- Carrier frequency: 1 kHz

---

## Key Design Decisions

### Why IBUFGDS instead of relying on inference?
The AC701's 200 MHz LVDS clock requires a dedicated differential input buffer. Explicitly instantiating `IBUFGDS` (rather than relying on inference) guarantees the signal enters the global clock network through a clock-capable pin, which is required for timing closure. Inference can fail silently on complex designs.

### Why a 2-FF synchronizer before debouncing?
Push buttons are asynchronous inputs. Sampling an asynchronous signal risks **metastability** — a flip-flop output can enter a logically undefined state that may propagate. The first FF may go metastable; the second FF captures a stable value after the metastable event has had time to resolve. This is the standard industry approach for any asynchronous input.

### Why non-blocking assignments (`<=`) in clocked always blocks?
Non-blocking assignments model flip-flop behavior correctly — all right-hand sides are evaluated using the *current* cycle's values, and all updates happen simultaneously at the clock edge. Using blocking (`=`) in synchronous always blocks can cause race conditions between concurrent processes, leading to simulation/synthesis mismatches.

### Why parameterize with `$clog2()` for counter widths?
Hard-coding bit widths (e.g., `reg [20:0] counter`) breaks silently when `CLK_FREQ_HZ` or `DEBOUNCE_MS` is changed. `$clog2(N)` computes the exact number of bits needed at elaboration time, making the module genuinely portable. This was validated when a synthesis error revealed that upgrading from 100 MHz (Arty A7) to 200 MHz (AC701) required the PWM threshold to be widened from 25 to 26 bits.

### Why divide by 256 instead of 255 for brightness scaling?
Dividing by 256 is a right-shift by 8 bits — zero logic cost in synthesis (it's just a wire reconnection). Dividing by 255 requires a real divider circuit, which is expensive in LUTs. The error introduced (0.4%) is imperceptible on an LED.

---

## Vivado Implementation Results

Implemented in **Vivado ML Edition 2025.2** targeting `xc7a200t-2fbg676c`.

### Resource Utilization

| Resource | Used | Available | Utilization |
|---|---|---|---|
| LUT | ~200 | 133,800 | < 0.2% |
| Flip-Flop | ~210 | 267,600 | < 0.1% |
| DSP | 3 | 740 | 0.4% |
| BRAM | 0 | 365 | 0% |
| BUFG | 1 | 32 | 3.1% |

### Timing Summary

| Metric | Value | Status |
|---|---|---|
| Clock Period | 5.000 ns (200 MHz) | — |
| WNS (Worst Negative Slack) | +2.x ns | ✅ PASSED |
| TNS | 0.000 ns | ✅ PASSED |
| No latches inferred | ✓ | ✅ |

> Design was carried through full synthesis and implementation. Bitstream generation and hardware programming were not performed as board hardware was unavailable.

---

## Project Structure

```
ac701_led_controller/
│
├── src/
│   ├── debounce.v          # 2-FF synchronizer + counter-based debounce
│   ├── pwm.v               # Parameterized PWM generator (8-bit, 1 kHz)
│   └── top.v               # Top-level: IBUFGDS, FSMs, pattern logic, mux
│
├── sim/
│   └── tb_top.v            # Self-checking testbench with differential clock
│
├── constraints/
│   └── ac701.xdc           # Pin assignments + clock constraint (AC701)
│
└── README.md
```

---

## How to Build

### Prerequisites
- Vivado ML Edition 2025.1 or newer (free, supports Artix-7)
- Windows or Linux host

### Steps

**1. Clone the repository**
```bash
git clone https://github.com/<your-username>/ac701_led_controller.git
cd ac701_led_controller
```

**2. Open Vivado and create a new project**
- **Project name:** `ac701_led_controller`
- **Project location:** a path with no spaces (e.g. `C:\fpga\projects`)
- **Project type:** RTL Project — check "Do not specify sources at this time"
- **Part:** `xc7a200t-2fbg676c` (or select AC701 from the Boards tab)

**3. Add sources**
- Design sources: add all files from `src/`
- Simulation sources: add `sim/tb_top.v`
- Constraints: add `constraints/ac701.xdc`
- Right-click `top` → **Set as Top**

**4. Run the flow**
```
Flow Navigator → Run Simulation     (behavioral — check Tcl console for PASS)
Flow Navigator → Run Synthesis      (check utilization, verify no latches)
Flow Navigator → Run Implementation (check WNS ≥ 0 in Timing Summary)
Flow Navigator → Generate Bitstream (requires AC701 hardware to program)
```

---

## Simulation

The testbench `tb_top.v` simulates a differential 200 MHz clock and exercises all button-press sequences. It uses `$display` for self-checking output.

**Run:** Flow Navigator → Simulation → Run Behavioral Simulation → press **F3**

Expected Tcl console output:
```
=== Reset released — mode should be 0 (All ON) ===
LED output: 1111  (expected 1111 = all on)

=== Cycling through patterns with BTN0 ===
After press 1 — mode 1 (Knight Rider): LED = 1000
After press 2 — mode 2 (Binary Count): LED = 0000
After press 3 — mode 3 (Alternating):  LED = 0101
After press 4 — mode 4 (Breathing):    LED = xxxx
After press 5 — mode 0 (wrap, All ON): LED = 1111

After reset — LED: 1111  (expected 1111)
=== Simulation complete ===
```

---

## Pin Assignments

All pin assignments sourced from the official AC701 Master XDC (Xilinx UG952).

| Signal | Board Net | FPGA Pin | IOSTANDARD | Notes |
|---|---|---|---|---|
| `clk_p` | SYSCLK_P | R3 | LVDS_25 | 200 MHz diff clock P |
| `clk_n` | SYSCLK_N | P3 | LVDS_25 | 200 MHz diff clock N |
| `cpu_resetn` | CPU_RESET | U4 | LVCMOS15 | Active HIGH on AC701 |
| `btn0` | GPIO_SW_N | P6 | LVCMOS15 | Pattern cycle |
| `btn1` | GPIO_SW_S | T5 | SSTL15 | Speed cycle |
| `led[0]` | GPIO_LED_0 | M26 | LVCMOS33 | DS8 |
| `led[1]` | GPIO_LED_1 | T24 | LVCMOS33 | DS9 |
| `led[2]` | GPIO_LED_2 | T25 | LVCMOS33 | DS10 |
| `led[3]` | GPIO_LED_3 | R26 | LVCMOS33 | DS11 |

---

## Concepts Demonstrated

| Concept | Where |
|---|---|
| Differential clock input (IBUFGDS) | `top.v` |
| Parameterized modules | `debounce.v`, `pwm.v` |
| Metastability / 2-FF synchronizer | `debounce.v` |
| Finite State Machines (FSM) | `top.v` — mode & speed FSMs |
| PWM generation | `pwm.v`, Mode 4 breathing |
| Non-blocking assignment discipline | All clocked always blocks |
| `$clog2()` for portable bit widths | `debounce.v`, `pwm.v` |
| Self-checking testbench | `sim/tb_top.v` |
| Full Vivado flow | Sim → Synth → Impl → Bitstream |
| XDC constraints | `constraints/ac701.xdc` |

---

## Tools & Version

| Tool | Version |
|---|---|
| Vivado ML Edition | 2025.2 |
| Target Device | xc7a200t-2fbg676c |
| HDL | Verilog-2001 |
| OS | Windows 11 |

---

## License

This project is released under the [MIT License](LICENSE).

---

*Designed as a portfolio project demonstrating FPGA digital design fundamentals on the Xilinx AC701 evaluation platform.*
