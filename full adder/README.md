# Full Adder using Verilog

## Project Overview

A Full Adder is a combinational logic circuit that adds three binary inputs:

- A
- B
- Carry Input (Cin)

It produces:

- Sum (S)
- Carry Output (Cout)

This project implements a Full Adder using Verilog HDL and verifies its functionality through simulation.

---

## Truth Table

| A | B | Cin | Sum | Cout |
|---|---|-----|-----|------|
|0|0|0|0|0|
|0|0|1|1|0|
|0|1|0|1|0|
|0|1|1|0|1|
|1|0|0|1|0|
|1|0|1|0|1|
|1|1|0|0|1|
|1|1|1|1|1|

---

## Logic Equations

Sum = A ⊕ B ⊕ Cin

Carry = (A & B) + (B & Cin) + (A & Cin)

---

## Files

| File | Description |
|------|-------------|
|full_adder.v|Verilog design|
|full_adder_tb.v|Testbench|
|simulation_results.md|Simulation output|
|README.md|Project documentation|

---

## Tools Used

- Verilog HDL
- ModelSim / Vivado / Icarus Verilog
- GTKWave (optional)

---

## Simulation

Compile:

```bash
iverilog -o fulladder full_adder.v full_adder_tb.v
```

Run:

```bash
vvp fulladder
```

View waveform:

```bash
gtkwave dump.vcd
```

---

## Author

Your Name