# Day 2: Timing Libraries, Synthesis Approaches, and Efficient Flip-Flop Coding

## Table of Contents

1. [Timing Libraries](#timing-libraries)
    - SKY130 PDK Overview
    - Decoding `tt_025C_1v80` in the SKY130 PDK
    - Opening and Exploring the .lib File
2. [Hierarchical vs. Flattened Synthesis](#hierarchical-vs-flattened-synthesis)
    - Hierarchical Synthesis
    - Flattened Synthesis
    - Key Differences
3. [Flip-Flop Coding Styles](#flip-flop-coding-styles)
    - Asynchronous Reset D Flip-Flop
    - Asynchronous Set D Flip-Flop
    - Synchronous Reset D Flip-Flop
4. [Simulation and Synthesis Workflow](#simulation-and-synthesis-workflow)
    - Icarus Verilog Simulation
    - Synthesis with Yosys
5. [Summary](#summary)

---

## Timing Libraries

### SKY130 PDK Overview

The **SKY130 PDK** is an open-source Process Design Kit based on SkyWater Technology's 130nm CMOS technology.  
It provides essential models and libraries for IC design, including timing, power, and process variation information.

### Decoding `tt_025C_1v80` in the SKY130 PDK

- `tt`: Typical process corner  
- `025C`: Temperature = 25°C  
- `1v80`: Core voltage = 1.8V  

This naming convention clarifies which process, voltage, and temperature conditions the library models.

### Opening and Exploring the `.lib` File

To open the `sky130_fd_sc_hd__tt_025C_1v80.lib` file:
# 1. Install a text editor:
```bash
sudo apt install gedit   # Install a text editor
```
# 2. Open the file:
```
gedit sky130_fd_sc_hd__tt_025C_1v80.lib
```
# Hierarchial vs. Flattened Synthesis
- Definition: Retains the module hierarchy as defined in RTL, synthesizing modules separately.
- How it Works: Tools like Yosys process each module independently, using commands such as hierarchy to analyze and set up the design structure.

# Advantages:
- Faster synthesis time for large designs.
- Improved debugging and analysis due to maintained module boundaries.
- Modular approach, aiding integration with other tools.
# Disadvantages:
- Cross-module optimizations are limited.
- Reporting can require additional configuration.

# Flattened Synthesis
- Definition: Merges all modules into a single flat netlist, eliminating hierarchy.
- How it Works: The flatten command in Yosys collapses the hierarchy, allowing whole-design optimizations.
# Advantages:
- Enables aggressive, cross-module optimizations.
- Results in a unified netlist, sometimes simplifying downstream processes.
# Disadvantages:
- Longer runtime for large designs.
- Loss of hierarchy complicates debugging and reporting.
- Can increase memory usage and netlist complexity.

# Simulation and Synthesis Workflow
# Icarus Verilog Simulation
# 1. Compile:
```
iverilog dff_asyncres.v tb_dff_asyncres.v
```
# 2. Run:
```
./a.out
```
# 3. View Waveform:
```
gtkwave tb_dff_asyncres.vcd
```
# Synthesis with Yosys
# 1.Start Yosys:
```
yosys
```
# 2.Read Liberty library:
```
read_liberty -lib /address/to/your/sky130/file/sky130_fd_sc_hd__tt_025C_1v80.lib
```
# 3.Read Verilog code:
```
read_verilog /path/to/dff_asyncres.v
```
# 4.Synthesize:
```
synth -top dff_asyncres
```
# 5.Map flip-flops:
```
dfflibmap -liberty /address/to/your/sky130/file/sky130_fd_sc_hd__tt_025C_1v80.lib
```
# 6.Technology mapping:
```
abc -liberty /address/to/your/sky130/file/sky130_fd_sc_hd__tt_025C_1v80.lib
```
# 7.Visualize the gate-level netlist:
show
