# KARPAGAM-P_RISC-V-Week_1-RTL-Workshop

# Day 1: Introduction to Verilog RTL Design & Synthesis


## Table of Contents

1. [What is a Simulator, Design, and Testbench?](#1-what-is-a-simulator-design-and-testbench)
2. [Getting Started with iverilog](#2-getting-started-with-iverilog)
3. [Lab: Simulating a 2-to-1 Multiplexer](#3-lab-simulating-a-2-to-1-multiplexer)
4. [Verilog Code Analysis](#4-verilog-code-analysis)
5. [Introduction to Yosys & Gate Libraries](#5-introduction-to-yosys--gate-libraries)
6. [Synthesis Lab with Yosys](#6-synthesis-lab-with-yosys)
7. [Summary](#7-summary)

---

## 1. What is a Simulator, Design, and Testbench?

### Simulator
A **simulator** is a software tool that checks your digital circuit’s functionality by applying test inputs and viewing outputs. This helps you verify your design before hardware implementation.

### Design
The **design** is your Verilog code describing the intended logic functionality.

### Testbench
A **testbench** is a simulation environment that applies various inputs to your design and checks if the outputs are correct.

<div align="center">
  <img src="images/design_testbench_overview.png" alt="Design & Testbench Overview" width="70%">
</div>

---

## 2. Getting Started with iverilog

**iverilog** is an open-source simulator for Verilog. Here’s the typical simulation flow:

<div align="center">
  <img src="images/iverilog_simulation_flow.png" alt="iverilog Simulation Flow" width="70%">
</div>

- Both the design and testbench are provided as input to iverilog.
- The simulator produces a `.vcd` file for waveform viewing in GTKWave.

---

## 3. Lab: Simulating a 2-to-1 Multiplexer

### Step 1: Clone the Workshop Repository

```bash
git clone https://github.com/kunalg123/sky130RTLDesignAndSynthesisWorkshop.git
cd sky130RTLDesignAndSynthesisWorkshop/verilog_files
```
### Step 2: Install Required Tools

```bash
sudo apt update
sudo apt install iverilog
sudo apt install gtkwave
```
### Step 3: Simulate the Design

Compile the design and testbench:

```
iverilog good_mux.v tb_good_mux.v
```
### Run the simulation:

```
./a.out
```
### View the waveform:
```
gtkwave tb_good_mux.vcd
```
### 4. Verilog Code Analysis
The code for the multiplexer (good_mux.v):
```
module good_mux (input i0, input i1, input sel, output reg y);
always @ (*)
begin
    if(sel)
        y <= i1;
    else 
        y <= i0;
end
endmodule
```
### How It Works
Inputs: i0, i1 (data), sel (select line)
Output: y (registered output)
Logic: If sel is 1, y gets i1; if sel is 0, y gets i0.
### 5. Introduction to Yosys & Gate Libraries
### What is Yosys?
Yosys is a powerful open-source synthesis tool for digital hardware. It takes your Verilog code and converts it into a gate-level netlist—a hardware blueprint.

### Yosys Features
Synthesis: Converts HDL to a logic circuit
Optimization: Improves speed or area
Technology Mapping: Matches logic to actual hardware cells
Verification: Checks correctness
Extensibility: Supports custom flows
### Why Do Libraries Have Different Gate "Flavors"?
A .lib file contains many versions of each gate (like AND, OR, NOT) with different properties:
Performance: Faster gates for critical paths, slower for power savings
Power: Some gates use less energy
Area: Smaller gates for compact chips
Drive Strength: Stronger gates to drive more load
Signal Integrity: Specialized gates for noise/performance
Mapping: Synthesis tools pick the best flavor for your needs
### 6. Synthesis Lab with Yosys
Let’s synthesize the good_mux design using Yosys!
### Step-by-Step Yosys Flow
# Start Yosys
```
yosys
```
# Read the liberty library
```
read_liberty -lib /address/to/your/sky130/file/sky130_fd_sc_hd__tt_025C_1v80.lib
```
# Read the Verilog code
```
read_verilog /home/vsduser/VLSI/sky130RTLDesignAndSynthesisWorkshop/verilog_files/good_mux.v
```
# Synthesize the design
```
synth -top good_mux
```
# Technology mapping
```
abc -liberty /address/to/your/sky130/file/sky130_fd_sc_hd__tt_025C_1v80.lib
```
# Visualize the gate-level netlist
```
show
```
# 7. Summary
You learned about simulators, designs, and testbenches.<br>
You ran your first Verilog simulation with iverilog and visualized waveforms.<br>
You analyzed the 2-to-1 mux code.<br>
You explored Yosys and learned why gate libraries have various flavors.<br> 
