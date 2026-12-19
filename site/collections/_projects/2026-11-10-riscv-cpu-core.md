---
date: 2026-11-10
title: RV32I RISC-V CPU Core
subtitle: Silicon Jackets – RTL Design & Physical Design
image: '/images/riscv-virtuoso-layout.png'
---

## Overview

To earn my role as a Physical Design Engineer with Silicon Jackets, I was required to take an RV32I RISC-V CPU core through the full RTL-to-GDS flow. I wrote the core RTL in SystemVerilog and designed a UVM-style testbench and test plan to verify its functionality. I then synthesized the design, closed timing, and completed place-and-route sign-off. The goal was to build a core that could realistically tape out, so every stage of this project was held to the same standard the team uses for our actual tapeout pipeline. In this project, I didn't just learn how to build a VLSI architecture and run a design flow. I learned how to truly engineer a design, from writing clean, working RTL to optimizing it for power, timing, and area all the way through to layout.


## Technical Details

This core implements an RV32I-style ISA, with all R-type instructions and a subset of I-type and B-type instructions passing verification so far. All work was done over SSH on the Georgia Tech ECE servers, with the respective repositories cloned from GitHub. The RTL was designed in SystemVerilog and initially verified against a provided set of 12 functional tests. The UVM-style testbench was designed in Verilog, with compilation and simulation in Cadence Xcelium, debugging in Cadence SimVision, and code coverage analysis in Cadence IMC. Lastly, the design was synthesized with Synopsys Design Compiler, then placed and routed through to GDS in Cadence Innovus with EDA interfacing through Tcl. DRC and LVS violations were identified and fixed in Cadence Virtuoso and Innovus.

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
  <strong>Approach:</strong> For the RTL, I wanted a clean yet effective approach. To do this, I organized the steps and stages of the datapath flow into separate files, which are then interconnected through a top-level file called cpu_top, described below. This section covers the arithmetic logic unit (ALU), which performs ADD, SUB, SLL, and SRL. Although the full RISC-V ALU instruction set has more functions, the goal was to create a working model with this set.
  <br><br>
  The ALU has 3 inputs: the two 32-bit operands and a 2-bit ALU operation (2 bits to cover the 4 required operations). The logic uses always_comb since the ALU is purely combinational: whenever any input changes, the output updates immediately without waiting on a clock edge.
</div>
<pre><code class="language-verilog">module alu(
    input logic [31:0] operand_a_i,
    input logic [31:0] operand_b_i,
    input logic [1:0]  alu_op_i, //2 bits for 4
    output logic [31:0] alu_result_o
);

    always_comb begin
        case(alu_op_i)
            2'b00: alu_result_o = operand_a_i + operand_b_i; //add
            2'b01: alu_result_o = operand_a_i - operand_b_i; //sub
            2'b10: alu_result_o = operand_a_i &lt;&lt; operand_b_i[4:0]; //shift left logical
            2'b11: alu_result_o = operand_a_i &gt;&gt; operand_b_i[4:0]; //shift right logical
            default: alu_result_o = 32'd0;
        endcase
    end

endmodule</code></pre>
</details>


<details>
<summary>Branch EQ</summary>
<div class="code-description">
  <strong>Approach:</strong> The branch-if-equal (BEQ) instruction checks whether the values in two source registers are equal and, if they are, jumps to the branch target encoded in the instruction's immediate. This module has 3 inputs: the two 32-bit register values and a single-bit branch valid signal, which decode drives high only when the current instruction is a BEQ. Its single output, branch_taken, tells the core whether to take the branch. The actual PC redirect happens in cpu_top during the execute stage.
  <br><br>
  Like the ALU, this module uses always_comb since it is purely combinational and independent of the clock.
</div>
<pre><code class="language-verilog">module branch_eq(
    input  logic [31:0] rs1_data_i,
    input  logic [31:0] rs2_data_i,
    input  logic        branch_vld_i,
    output logic        branch_taken_o
);

    always_comb begin
        case(branch_vld_i)
            1'b1: branch_taken_o = (rs1_data_i == rs2_data_i) ? 1'b1 : 1'b0;
            1'b0: branch_taken_o = 1'b0;
        endcase
    end

endmodule</code></pre>
</details>


<details>
<summary>Decode</summary>
<div class="code-description">
  <strong>Approach:</strong> Decode is the datapath stage where the processor takes the 32-bit instruction it just fetched and works out what it means: which registers to read and write, which immediate to use, and which control signals to drive for the execute stage. The module has clock, reset, and enable ports for interface consistency, but they are unused because all stage timing is handled in cpu_top. Its only real input is the 32-bit instruction. Its outputs are the two 5-bit source register addresses, the 5-bit destination register address, the immediate sign-extended to 32 bits (so it can feed the ALU directly as operand B), the 2-bit ALU operation, and a set of control signals that open or close paths through the datapath.
  <br><br>
  The module is entirely combinational. I first slice the instruction into the fields of the RISC-V instruction formats shown below, then build the I-, S-, and B-type immediates. An always_comb block sets every control signal to a safe default and then switches on the opcode (and on funct3/funct7 for R-type) to enable only the signals that the instruction needs in execute.
  <br><br>
  <img src="/images/riscv-instr-formats.svg" alt="RISC-V R, I, S, and B instruction formats with bit fields" style="width:100%;max-width:910px;display:block;margin:6px 0 0;">
</div>
<pre><code class="language-verilog">module decode(
    input  logic        clk_i,
    input  logic        rst_i,
    input  logic        en_i,
    input  logic [31:0] instr_i,

    output logic [4:0]  rs1_addr_o,
    output logic [4:0]  rs2_addr_o,
    output logic [4:0]  rd_addr_o,
    output logic [31:0] imm_o,
    output logic [1:0]  alu_op_o,     // 2 bits for 4 ALU ops

    output logic        rd_write_en_o,
    output logic        mem_en_o,
    output logic        mem_write_en_o,
    output logic        branch_vld_o,
    output logic        halt_o,
    output logic        imm_format_o
);

    logic [6:0] opcode;
    logic [2:0] funct3;
    logic [6:0] funct7;

    assign opcode = instr_i[6:0];
    assign funct3 = instr_i[14:12];
    assign funct7 = instr_i[31:25];

    assign rs1_addr_o = instr_i[19:15];
    assign rs2_addr_o = instr_i[24:20];
    assign rd_addr_o  = instr_i[11:7];

    // S-type immediate is split across two fields
    logic [6:0] imm_1_s;
    logic [4:0] imm_2_s;
    assign imm_1_s = instr_i[31:25];
    assign imm_2_s = instr_i[11:7];

    // immediates sign-extended to 32 bits so they can feed ALU operand B
    logic [31:0] imm_i;
    assign imm_i = {{20{instr_i[31]}}, instr_i[31:20]};

    logic [31:0] imm_s;
    assign imm_s = {{20{imm_1_s[6]}}, imm_1_s, imm_2_s};

    logic [31:0] imm_b;
    assign imm_b = {{19{instr_i[31]}}, instr_i[31], instr_i[7], instr_i[30:25], instr_i[11:8], 1'b0};

    always_comb begin
        imm_o          = 32'd0;
        alu_op_o       = 2'd0;
        rd_write_en_o  = 1'b0;
        mem_en_o       = 1'b0;
        mem_write_en_o = 1'b0;
        branch_vld_o   = 1'b0;
        halt_o         = 1'b0;
        imm_format_o   = 1'b0;

        case (opcode)
            7'b0110011: begin // R-type
                rd_write_en_o = 1'b1;
                case (funct3)
                    3'b000: begin
                        if (funct7 == 7'b0000000)
                            alu_op_o = 2'd0; // add
                        else if (funct7 == 7'b0100000)
                            alu_op_o = 2'd1; // sub
                    end
                    3'b001: alu_op_o = 2'd2; // sll
                    3'b101: alu_op_o = 2'd3; // srl
                    default: ;
                endcase
            end
            7'b0010011: begin // addi
                imm_o         = imm_i;
                rd_write_en_o = 1'b1;
                imm_format_o  = 1'b1;
            end
            7'b0000011: begin // lw
                imm_o         = imm_i;
                rd_write_en_o = 1'b1;
                mem_en_o      = 1'b1;
                imm_format_o  = 1'b1;
            end
            7'b0100011: begin // sw
                imm_o          = imm_s;
                mem_en_o       = 1'b1;
                mem_write_en_o = 1'b1;
                imm_format_o   = 1'b1;
            end
            7'b1100011: begin // beq
                imm_o        = imm_b;
                branch_vld_o = 1'b1;
                imm_format_o = 1'b0;
            end
            7'b1110011: begin // ebreak
                halt_o       = 1'b1;
                imm_format_o = 1'b0;
            end
            default: ;
        endcase
    end

endmodule</code></pre>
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
