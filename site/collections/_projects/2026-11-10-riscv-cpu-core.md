---
date: 2026-11-10
title: RV32I RISC-V CPU Core
subtitle: Silicon Jackets – RTL Design & Physical Design
image: '/images/project-1.jpg'
---

## Overview

As a Physical Design Engineer with Silicon Jackets, Georgia Tech's student-run silicon design team, I took an RV32I RISC-V CPU core through the full RTL-to-GDS flow: writing and verifying the core in SystemVerilog, synthesizing and closing timing in Synopsys Design Compiler, and completing place-and-route sign-off in Cadence Innovus and Pegasus. The goal was to build a core that could realistically tape out, not just simulate correctly, so every stage after RTL was judged against the same bar the team uses for our actual tapeout pipeline.


## Technical Details

The core implements the RV32I base integer ISA (32-bit registers and datapath, 32 general-purpose registers), with all R-type instructions and a subset of I-type and B-type instructions passing verification so far. Correctness was validated with a UVM-style testbench of 30+ constrained-random, functional, and assertion-based tests run in Cadence Xcelium and debugged in SimVision. Once functionally verified, the design moved into the physical design flow: synthesis in Synopsys Design Compiler with clock gating inserted via custom Tcl scripts, multi-corner static timing analysis across SS, TT, and FF libraries, and manual critical-path optimization that improved worst negative slack (WNS) by ~18% and total negative slack (TNS) by ~2%.

<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/styles/atom-one-dark.min.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/highlight.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/verilog.min.js"></script>

<style>
.code-accordion details {
  border: 1px solid #30363d;
  border-radius: 8px;
  margin-bottom: 10px;
  background: #161b22;
  overflow: hidden;
}
.code-accordion summary {
  padding: 14px 20px;
  font-size: 15px;
  font-weight: 600;
  color: #e6edf3;
  cursor: pointer;
  list-style: none;
  display: flex;
  align-items: center;
  gap: 10px;
  user-select: none;
}
.code-accordion summary::-webkit-details-marker { display: none; }
.code-accordion summary::before {
  content: '▶';
  font-size: 11px;
  color: #58a6ff;
  transition: transform 0.2s ease;
  flex-shrink: 0;
}
.code-accordion details[open] summary::before {
  transform: rotate(90deg);
}
.code-accordion details[open] summary {
  border-bottom: 1px solid #30363d;
}
.code-accordion .code-description {
  padding: 14px 20px;
  font-size: 14px;
  line-height: 1.6;
  color: #8b949e;
  border-bottom: 1px solid #30363d;
  background: #161b22;
}
.code-accordion .code-description strong {
  color: #c9d1d9;
}
.code-accordion pre {
  margin: 0 !important;
  border-radius: 0 !important;
  font-size: 13px !important;
  line-height: 1.6 !important;
}
.code-accordion pre code.hljs {
  padding: 20px !important;
}
/* Accordion group */
.code-accordion details.accordion-group {
  border-color: #21262d;
  background: #0d1117;
  margin-bottom: 16px;
}
.code-accordion details.accordion-group > summary {
  font-size: 17px;
  color: #58a6ff;
}
.code-accordion details.accordion-group[open] > summary {
  border-bottom-color: #21262d;
}
.accordion-group-body {
  padding: 10px 12px;
  background: #0d1117;
}
.accordion-group-body details:last-child {
  margin-bottom: 0;
}
.accordion-group-body > .code-description {
  border: 1px solid #30363d;
  border-radius: 8px;
  margin-bottom: 10px;
}
.accordion-group-body > .code-description:last-child {
  margin-bottom: 0;
}
</style>

<div class="code-accordion">


<details class="accordion-group">
<summary>RTL Design</summary>
<div class="accordion-group-body">

<div class="code-description">
  <strong>Approach:</strong> The CPU core was written in SystemVerilog, implementing the RV32I datapath and control logic needed to execute R-type, I-type, and B-type instructions. The datapath covers instruction fetch, register file access, ALU operations, and the control signals that route data between them for each instruction class. Writing the control logic class-by-class, rather than attempting the full instruction set at once, kept each stage of the datapath verifiable in isolation before integrating the next instruction type.
</div>

<details>
<summary>ALU</summary>
<div class="code-description">
  <strong>Approach:</strong> Performs the RV32I integer operations on 32-bit operands: add/subtract, logical AND/OR/XOR, shifts (SLL, SRL, SRA), and set-less-than comparisons (SLT, SLTU).
</div>
</details>


<details>
<summary>Branch EQ</summary>
<div class="code-description">
  <strong>Approach:</strong> Compares the two source register values to resolve branch conditions and decide whether the next PC is the branch target or PC + 4.
</div>
</details>


<details>
<summary>Decode</summary>
<div class="code-description">
  <strong>Approach:</strong> Splits each 32-bit instruction into opcode, funct3/funct7, register addresses, and sign-extended immediate, and generates the control signals that steer the datapath for each instruction class.
</div>
</details>


<details>
<summary>Fetch</summary>
<div class="code-description">
  <strong>Approach:</strong> Holds the program counter, reads the current instruction from instruction memory, and selects the next PC (sequential or branch target).
</div>
</details>


<details>
<summary>Memory</summary>
<div class="code-description">
  <strong>Approach:</strong> Instruction and data memory interfaces for fetching instructions and servicing load/store accesses.
</div>
</details>


<details>
<summary>Register File</summary>
<div class="code-description">
  <strong>Approach:</strong> 32 × 32-bit general-purpose registers with two read ports and one write port; register x0 is hardwired to zero.
</div>
</details>


<details>
<summary>CPU Top</summary>
<div class="code-description">
  <strong>Approach:</strong> Top-level module that instantiates and wires together fetch, decode, register file, ALU, branch logic, and memory into the full core.
</div>
</details>

</div>
</details>


<details class="accordion-group">
<summary>UVM Design + Testbench</summary>
<div class="accordion-group-body">

<div class="code-description">
  <strong>Approach:</strong> Rather than hand-checking waveforms instruction by instruction, I built a UVM-style testbench with 30+ constrained-random, directed-functional, and assertion-based tests, run in Cadence Xcelium and debugged in SimVision. Constrained-random tests exercised the datapath with randomized instruction sequences and operands to surface edge cases a hand-written test plan would miss, directed-functional tests targeted specific instruction behaviors, and assertions caught protocol and control-logic violations as soon as they occurred rather than only showing up as a wrong final result. The core currently passes all R-type tests and a subset of I-type and B-type tests, with remaining instruction coverage in progress.
</div>

</div>
</details>


<details class="accordion-group">
<summary>Physical Design</summary>
<div class="accordion-group-body">

<div class="code-description">
  <strong>Approach:</strong> Once RTL was functionally verified, I synthesized the design in Synopsys Design Compiler and inserted clock gating through custom Tcl scripts to reduce dynamic power without hand-editing RTL for every clocked register. I ran multi-corner static timing analysis across the SS (slow-slow), TT (typical-typical), and FF (fast-fast) process corners to make sure the design would meet timing across worst-case, nominal, and best-case silicon, then optimized the dominant critical paths, improving worst negative slack (WNS) by ~18% and total negative slack (TNS) by ~2%.
  <br><br>
  Place-and-route was completed in Cadence Innovus. SRAM macros were placed manually with halos (keepout margins) rather than left to the auto-placer, since macro placement has an outsized effect on routing congestion and timing at this utilization. The core was targeted at 50% utilization to leave enough routing headroom around the macros, and I built the power rings to distribute VDD/VSS before clock tree synthesis (CTS). After CTS, I ran final signoff checks in Cadence Pegasus, closing the design with zero DRC and zero LVS violations.
</div>

</div>
</details>


</div>

<script>document.addEventListener('DOMContentLoaded', function() { hljs.highlightAll(); });</script>


## Outcome

[Writeup in progress — final RTL coverage (full I-type/B-type instruction set), waveform captures, and post-PnR layout screenshots will be added as the design matures toward a Silicon Jackets tapeout.]
