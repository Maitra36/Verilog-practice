# Verilog RTL Practice

A structured collection of synthesizable Verilog HDL modules and testbenches built to practice digital design fundamentals across gate-level, dataflow, structural, and behavioral modeling styles.

## Combinational Logic (`Combinational/`)

| Module | Modeling Style | File |
| :--- | :--- | :--- |
| 2:1 Multiplexer | Behavioral / Dataflow | [`mux_2x1.v`](Combinational/mux_2x1.v) |
| 4:1 Multiplexer (with Testbench) | Behavioral + TB | [`mux_4x1_with_tb.v`](Combinational/mux_4x1_with_tb.v) |
| 4:1 Multiplexer (using 2:1 MUX) | Structural | [`mux_4x1_structural.v`](Combinational/mux_4x1_structural.v) |
| 8:1 Multiplexer | Behavioral / Dataflow | [`mux_8x1.v`](Combinational/mux_8x1.v) |
| 3-to-8 Decoder | Behavioral / Dataflow | [`decoder_3to8.v`](Combinational/decoder_3to8.v) |
| 1-Bit Full Adder | Gate-Level | [`full_adder_gate.v`](Combinational/full_adder_gate.v) |
| 1-Bit Full Adder | Dataflow | [`full_adder_dataflow.v`](Combinational/full_adder_dataflow.v) |
| 1-Bit Full Adder (using Half Adder) | Structural | [`full_adder_structural.v`](Combinational/full_adder_structural.v) |

## Tools Used
* **Simulation:** Icarus Verilog (`iverilog`), GTKWave, ModelSim & Quartus
