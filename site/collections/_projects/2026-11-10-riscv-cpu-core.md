---
date: 2026-11-10
title: RV32I RISC-V CPU Core
subtitle: Silicon Jackets – RTL Design & Physical Design
image: '/images/riscv-virtuoso-layout.png'
---

## Overview

To earn my role as a Physical Design Engineer with Silicon Jackets, I was required to take an RV32I RISC-V CPU core through the full RTL-to-GDS flow. I wrote the core RTL in SystemVerilog and designed a UVM-style testbench and test plan to verify its functionality. I then synthesized the design, closed timing, and completed place-and-route sign-off. The goal was to build a core that could realistically tape out, so every stage of this project was held to the same standard the team uses for our actual tapeout pipeline. In this project, I didn't just learn how to build a VLSI architecture and run a design flow. I learned how to truly engineer a design, from writing clean, working RTL to optimizing it for power, timing, and area all the way through to layout.


## Technical Details

This core implements an RV32I-style ISA, with all R-type instructions and a subset of I-type and B-type instructions passing verification so far. All work was done SSH'd into the Georgia Tech ECE servers, and respective repositories cloned from github. The RTL was designed in SystemVerilog, and initially verified against a provided set of 12 functional tests. The UVM style testbench was designed in Verilog, with errors debugged in Cadence SimVision, compilation and simulation in Cadence Xcelium, and Cadence IMC to diagnose complete code coverage. Lastly, the design was synthesized with Synopsys Design Compiler, then by modifing Tcl scripts interfacing with Cadence Innovus, place and routed until GDS. DRC and LVS were characterized and fixed through Cadence Virtuoso and Innovus.  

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

<details>
<summary>ALU</summary>
<div class="code-description">
  <strong>Approach:</strong> For the RTL, I wanted a clean yet effective approach. To do this I organized certain steps and stages of the datapath flow into seperate files, which would then be interconnected through a head file called cpu_top, which is described below. This sections describes the code for the arithmetic logic unit to conduct functions like ADD, SUB, SRL, SLL. Although there is more functions for the full RISC-V ALU instruction set, the idea was just to create working model with this set of functions. <p>

  This section has 3 inputs: the 2 32 bit operands and 2 bit alu operation (set to 2 bits for the 4 instruction set requirement). The function for assignment uses always_comb begin since the ALU is purely combinational and once any input changes, the deliverance of an output should be asynchronous. 

  </p> 

  add a section here to make code look like code, like i did in steering system firmware:

  module alu(
    input logic [31:0] operand_a_i,
    input logic [31:0] operand_b_i,
    input logic [1:0]  alu_op_i, //2 bits for 4
    output logic [31:0] alu_result_o

);

    always_comb begin
        case(alu_op_i)
            2'b00: alu_result_o = operand_a_i + operand_b_i; //add
            2'b01: alu_result_o = operand_a_i - operand_b_i; //sub
            2'b10: alu_result_o = operand_a_i << operand_b_i[4:0]; //shift leftr logical
            2'b11: alu_result_o = operand_a_i >> operand_b_i[4:0]; //shift right logical
            default: alu_result_o = 32'd0;
        endcase
    end

endmodule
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
