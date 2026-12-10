# Digital Design and Computer Architecture

> *"Software does not run on magic—it runs on voltage levels, combinational gates, clocked state elements, and deterministic datapaths."*

## Overview

This directory forms **Track B of Tier 0 (The Bedrock)** in the `foundations-of-computation` curriculum, guided by Sarah L. Harris and David Money Harris's *Digital Design and Computer Architecture*.

Where `Mathematical_Foundations` builds the formal analytical bedrock, this track constructs the **physical and architectural bedrock**—tracing computation from raw binary representations and CMOS transistors up to Hardware Description Languages (SystemVerilog/Verilog), assembly language, and a working processor microarchitecture.

---

## Chapter-by-Chapter Roadmap

| Directory | Book Chapter | Core Concepts & Deliverables |
| :--- | :--- | :--- |
| `01_From_Zero_to_One/` | Ch. 1: From Zero to One | Number systems, two's complement, logic gates, noise margins, and CMOS transistor-level switch models. |
| `02_Combinational_Logic_Design/` | Ch. 2: Combinational Logic | Boolean algebra theorems, Karnaugh maps, multiplexers, decoders, propagation/contamination delay, and glitch analysis. |
| `03_Sequential_Logic_Design/` | Ch. 3: Sequential Logic | SR/D latches, D flip-flops, Finite State Machines (Moore & Mealy), setup/hold timing constraints, and metastability. |
| `04_Hardware_Description_Languages/` | Ch. 4: HDLs | Structural and behavioral SystemVerilog/Verilog, parameterized modules, and self-checking testbenches. |
| `05_Digital_Building_Blocks/` | Ch. 5: Digital Building Blocks | Ripple-carry & carry-lookahead adders, ALUs, shifters, counters, register files, and SRAM/ROM arrays. |
| `06_Architecture/` | Ch. 6: Architecture | Instruction Set Architecture (ISA), assembly programming, machine-code encoding, memory addressing, and calling conventions. |
| `07_Microarchitecture/` | Ch. 7: Microarchitecture | Single-cycle, multi-cycle, and pipelined CPU implementations (datapath + control unit + hazard resolution). |
| `08_Memory_and_IO_Systems/` | Ch. 8: Memory & I/O Systems | Cache hierarchies (direct-mapped, set-associative), virtual memory, page tables, and memory-mapped I/O. |

---

## Dual-Implementation Methodology

To eliminate abstraction dependency from both ends of the stack, major components are built in two complementary forms:

1. **Software Gate & Datapath Models (`C` / `C++` / `Python`):**
   Cycle-accurate emulators and gate-level simulators written from scratch to inspect register states, control signals, and instruction execution step by step.
2. **Synthesizable HDL + Automated Testbenches (`SystemVerilog` / `Verilog`):**
   Hardware modules verified via open-source simulation toolchains (`iverilog` / `verilator`) and inspected with waveform viewers (`gtkwave`).

---

## Directory Structure per Chapter

Each chapter directory follows a uniform layout:

```text
0X_Chapter_Name/
├── Makefile          # Build and simulation targets (`make sim`, `make clean`)
├── src/              # Synthesizable HDL (.sv / .v) and C/Python reference models
├── tb/               # Self-checking testbenches and test vectors
└── notes.md          # Timing diagrams, truth tables, and architectural derivations
