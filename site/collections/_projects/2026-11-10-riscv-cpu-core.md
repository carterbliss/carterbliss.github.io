---
date: 2026-11-10
title: RV32I RISC-V CPU Core
subtitle: Silicon Jackets – RTL-to-GDS Design
image: '/images/riscv-virtuoso-layout.png'
featured: 1
---
{% raw %}

## Overview

To earn my role as a Physical Design Engineer with Silicon Jackets, I was required to take an RV32I RISC-V CPU core through the full RTL-to-GDS flow. I wrote the core RTL in SystemVerilog and designed a UVM-style testbench and test plan to verify its functionality. I then synthesized the design, closed timing, and completed place-and-route sign-off. The goal was to build a core that could realistically tape out, so every stage of this project was held to the same standard the team uses for our actual tapeout pipeline. In this project, I didn't just learn how to build a VLSI architecture and run a design flow. I learned how to truly engineer a design, from writing clean, working RTL to optimizing it for power, timing, and area all the way through to layout.


## Technical Details

This core implements an RV32I-style ISA, with a subset of RV32I passing all 13 functional tests: R-type (add, sub, sll, srl), I-type (addi, lw, ebreak), S-type (sw), and B-type (beq) instructions. All work was done over SSH on the Georgia Tech ECE servers, with the respective repositories cloned from GitHub. The RTL was designed in SystemVerilog and initially verified against a provided set of 12 functional tests. The UVM-style testbench was designed in Verilog, with compilation and simulation in Cadence Xcelium, debugging in Cadence SimVision, and code coverage analysis in Cadence IMC. Lastly, the design was synthesized with Synopsys Design Compiler, then placed and routed through to GDS in Cadence Innovus with EDA interfacing through Tcl. DRC and LVS checks were run in Cadence Pegasus, and the violations were identified and debugged in Cadence Virtuoso and Innovus.

<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/styles/atom-one-dark.min.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/highlight.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/verilog.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/tcl.min.js"></script>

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
  <strong>Approach:</strong> For the RTL, I wanted a clean yet effective approach. To do this, I organized the steps and stages of the datapath flow into separate files, which are then interconnected through a top-level file called cpu_top, described below.
</div>

<details>
<summary>ALU</summary>
<div class="code-description">
  <strong>Approach:</strong> This section covers the arithmetic logic unit (ALU), which performs ADD, SUB, SLL, and SRL. Although the full RISC-V ALU instruction set has more functions, the goal was to create a working model with this set.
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
  <strong>Approach:</strong> The Branch EQ instruction is used to check if the data from two registers are equivalent, which then would trigger a jump to the target value specified in the operand. To make this section, I included 3 inputs: both 32 bit data operands and a single bit branch valid input (signal from decode only high if instruction was BEQ). The output is a single signal whether to take the branch. The actual branching would be done in cpu_top in the execute stage. 
  <br><br>
  Like ALU, this uses always_comb since it's purely combinational and asynchronous from a clock. 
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
  <strong>Approach:</strong> The decode stage of the datapath is essentially once the processor has received its 32 bit instruction, it deciphers which signals to switch high/low and which functionality will be used in the execute stage. To achieve this I inputted clock, reset, enable (which were all actually unused since timing is settled in cpu_top). For logic, I inputted the 32 bit instruction and outputted both 5 bit source registers, the destination register, the immediate (expanded to 32 bits), the 2 bit alu operation, and a variety of signals opening/closing certain datapaths.
  <br><br>
  All the work done in this module is combinational as the timing of the stage is settled in cpu_top. Then I simply broke the instruction vector into the risc-v instruction set formats (attached below). The instruction set was broken into R, I, S, and B format signals. Then through using always_comb, all logic was asynchronous of any clock, and essentially decoded the signal vectors into its functional operation, which then enabled signals along the datapath for usage in the execute stage.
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
    output logic [1:0]  alu_op_o,    //Made this 2 bits bc 4 possible ALU options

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

    logic [6:0] imm_1_s;
    logic [4:0] imm_2_s;
    assign imm_1_s = instr_i[31:25];
    assign imm_2_s = instr_i[11:7];

    //imm needs to be 32 bits i think bc might be operand b for alu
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
            7'b0110011: begin // R format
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
            7'b0010011: begin // I format addi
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
  <strong>Approach:</strong> The fetch stage is essentially where the processor reads from the instruction memory (ISRAM), which basically stores all the compiled machine code for the operations of the processor. The code for this module was provided to the designers so I'm going to abstract away from the design details and focus more on key functionality.
  <br><br>
  Essentially, the module samples clock, and through using always_ff @(posedge clk_i), it essentially now works as a synchronous flip flop sampled with clk_i. In the synchronous block, if there's a reset, it sets the program counter to 0, else if there's no stall core flag and enable is high, it swaps to the next program counter and progresses through the rest of the program.
  <br><br>
  In the combinational block which functions asynchronously, it handles logic for the stall core flag (keeping it at the same pc), branch jumping (sets to branch target input which is determined from cpu_top), or basic incrementing (add 4). Lastly it assigns the instruction ram address for the next pc.
</div>
<pre><code class="language-verilog">module fetch (
    input  logic        clk_i,
    input  logic        rst_i,
    input  logic        en_i,

    input  logic        stall_core_i,

    // === Instruction RAM Interface === //
    output logic        isram_en_o,
    output logic [9:0]  isram_addr_o,
    input  logic [31:0] isram_rdata_i,
    input  logic        isram_rready_i,

    // === Fetched Instruction === //
    output logic [31:0] instr_o,
    output logic [31:0] pc_o, //current instruction
    output logic        instr_vld_o,

    input  logic        branch_vld_i,
    input  logic [9:0]  branch_trgt_i,
    input  logic        branch_taken_i
);

    logic [31:0] next_pc; //instruction to be run at the next cycle

    always_ff @(posedge clk_i) begin
        if(rst_i) begin
            pc_o &lt;= '0;
        end else if(en_i &amp; !stall_core_i) begin
            pc_o &lt;= next_pc;
        end
    end

    always_comb begin
        next_pc      = '0;
        isram_en_o   = '0;
        isram_addr_o = '0;
        instr_o      = '0;
        instr_vld_o  = '0;
        if(en_i) begin
            if (stall_core_i) begin
                next_pc = pc_o; //when we stall we stay at the same instruction at the next cycle
            end else if (branch_vld_i &amp;&amp; branch_taken_i) begin
                next_pc = {20'b0, branch_trgt_i, 2'b00};
            end else begin
                next_pc = pc_o + 4;
            end

            isram_en_o   = 1'b1;
            isram_addr_o = next_pc[11:2];
            instr_o      = isram_rdata_i;
            instr_vld_o  = isram_rready_i;
        end
    end

endmodule</code></pre>
</details>


<details>
<summary>Memory</summary>
<div class="code-description">
  <strong>Approach:</strong> In this memory module, it just enables the data memory enable pins if cpu_top assigns those memory signals active. The actual memory controller was not a design focus for this project, therefore it was provided.
</div>
<pre><code class="language-verilog">//this will link to the memory commands: sw and lw
module memory(
    input  logic        clk_i,
    input  logic        rst_i,
    input  logic        en_i,

    input  logic        mem_en_i,
    input  logic        mem_write_en_i,
    input  logic [31:0] alu_result_i,
    input  logic [31:0] rs2_data_i,
    input  logic [31:0] dsram_rdata_i,

    output logic [31:0] mem_data_o,

    output logic        dsram_en_o,
    output logic        dsram_write_en_o,
    output logic [9:0]  dsram_addr_o,
    output logic [31:0] dsram_wdata_o
);

    assign dsram_addr_o     = alu_result_i[11:02]; //address is 10 bits, shifted right two bc memory is word addressed, debugged with sim
    assign dsram_en_o       = mem_en_i;
    assign dsram_write_en_o = mem_write_en_i;
    assign dsram_wdata_o    = rs2_data_i;
    assign mem_data_o       = dsram_rdata_i;

endmodule</code></pre>
</details>


<details>
<summary>Register File</summary>
<div class="code-description">
  <strong>Approach:</strong> This CPU uses 32x32 bit working registers, and this register file allows the cpu to manage the data upon that vector array of registers. This module, like fetch, was provided, so for this description I'm going to focus more on functionality towards the end goal.
  <br><br>
  First, this submodule works by actively providing rs1 and rs2 data asynchronously by constantly updating the data with an always_comb function. If the register address is all 0s, this means it's register x0, which always stays at a 32 bit vector of 0s.
  <br><br>
  Next, the generate header essentially means we are generating a variable to write as parameters in a for loop, which in this case cycles through registers 1-31 and assigns each register's value to the register values output (x0 is set to 0 separately).
  <br><br>
  Lastly, we have a section that samples on the clock edge of the processor, which checks for a reset (reset all working registers to 0), or writing new data to the destination register when the rd write enable is high (like an R-type, addi, or lw), as long as it isn't x0.
</div>
<pre><code class="language-verilog">// 32 x 32-bit RISC-V integer register file.
// Register x0 always reads as zero and ignores writes.
module reg_file (
    input  logic        clk_i,
    input  logic        rst_i,

    input  logic [4:0]  rs1_addr_i, //Register Source 1 Address Input
    input  logic [4:0]  rs2_addr_i,
    output logic [31:0] rs1_data_o,
    output logic [31:0] rs2_data_o, //Register Source 2 Data Output

    input  logic        rd_write_en_i, //Register Destination Write Enable Input
    input  logic [4:0]  rd_addr_i,
    input  logic [31:0] rd_data_i,

    // Read-only architectural state exposed to the debug crossbar.
    output logic [31:0] reg_values_o [0:31] //Register Values Output
);

    logic [31:0] registers [0:31];
    integer i; //used for the reset loop below

    always_comb begin
        rs1_data_o = (rs1_addr_i == 5'd0) ? 32'd0 : registers[rs1_addr_i];
        rs2_data_o = (rs2_addr_i == 5'd0) ? 32'd0 : registers[rs2_addr_i];
    end

    assign reg_values_o[0] = 32'd0;
    generate
        for (genvar register_index = 1;
             register_index &lt; 32;
             register_index++) begin : gen_debug_register_values
            assign reg_values_o[register_index] = registers[register_index];
        end
    endgenerate

    always_ff @(posedge clk_i) begin
        if (rst_i) begin
            for (i = 0; i &lt; 32; i = i + 1)
                registers[i] &lt;= 32'd0;
        end else if (rd_write_en_i &amp;&amp; (rd_addr_i != 5'd0)) begin
            registers[rd_addr_i] &lt;= rd_data_i;
        end
    end

endmodule</code></pre>
</details>


<details>
<summary>CPU Top</summary>
<div class="code-description">
  <strong>Approach:</strong> This module essentially connects all the submodules highlighted in this RTL section. It consists of the I/O declarations in the module section, signal declarations for all various submodules, reset logic awareness, and all various submodule instantiations with signals assigned respectively. A big motive for this design was the efficiency and clarity of understanding. <strong>Alternatively, making all the submodules included in a stage called execute could also work, but the work would have been more ambiguous to clearly state each section, and more prone to errors and debugging difficulty.</strong>
  <br><br>
  For the inputs, I inserted clock, reset, and enable to work as the status of the processor. Inputs consist of both instruction and data memory, and outputs flags, the 32x32 register array, memory address and flags. This is all required in the I/O module since the majority of RTL works inside the scope of cpu top, meaning we can instantiate our own signals based on those inputs.
  <br><br>
  Next, there is a large variety of signal declarations to aid the parameter matching to each submodule declaration. These are basically the ports that we use inside our submodules defined earlier, just declared in the scope of the cpu RTL.
  <br><br>
  There are also synchronous checks for reset that modify signals such as the previous data memory address or halted_o.
  <br><br>
  The big part of this section is the submodule interfacing. For example, in instruction fetch, I connect all the signals required to their necessary port, and also assign signals combinationally to connect signal outputs to current signals. ex: <code>assign branch_vld = branch_vld_o;</code> Most of this section is just following that pattern of aligning the signals with their ports, and the main challenge was deciphering when signals needed to be assigned. However, because of the submodule division, it was much easier to define.
</div>
<pre><code class="language-verilog">module cpu_top (
    input  logic        clk_i,
    input  logic        rst_i,
    input  logic        en_i,

    output logic        halted_o,

    output logic [31:0] reg_crossbar_o [0:31],

    output logic        isram_en_o,
    output logic [9:0]  isram_addr_o,
    input  logic [31:0] isram_rdata_i,
    input  logic        isram_rready_i,

    output logic        dsram_en_o,
    output logic        dsram_write_en_o,
    output logic [9:0]  dsram_addr_o,
    output logic [31:0] dsram_wdata_o,
    input  logic [31:0] dsram_rdata_i,
    input  logic        dsram_rready_i
);

    import cpu_pkg::*;

    // === Signal Declarations === //
    logic stall_core;

    // Fetch
    logic [31:0] instr;
    logic [31:0] current_pc;
    logic        instr_vld;
    logic        branch_vld;
    logic [9:0]  branch_trgt;
    logic        branch_taken;

    // Register file signals
    logic [4:0]  rs1_addr_i;
    logic [4:0]  rs2_addr_i;
    logic [4:0]  rs1_addr_o;
    logic [4:0]  rs2_addr_o;
    logic [31:0] rs1_data_o;
    logic [31:0] rs2_data_o;
    logic        rd_write_en_i;
    logic [4:0]  rd_addr_i;
    logic [31:0] rd_data_i;
    logic [31:0] reg_values_o [0:31];

    //Decode signals
    logic [4:0]  rd_addr_o;
    logic [31:0] imm_o;
    logic [1:0]  alu_op_o;
    logic        rd_write_en_o;
    logic        mem_en_o;
    logic        mem_write_en_o;
    logic        branch_vld_o;
    logic        halt_o;
    logic        imm_format_o;
    logic [31:0] alu_operand_b; //we need this bc sometime this is the imm or sometime it can be reg 2 data, depending on imm_format_o i think.

    //ALU signals
    logic [31:0] alu_result_o;

    //Memory signals
    logic [31:0] mem_data_o;

    //Beq signals
    logic [31:0] branch_trgt_full;

    logic [9:0] dsram_addr_prev_q;

    always_ff @(posedge clk_i) begin
        if (rst_i) begin
            dsram_addr_prev_q &lt;= '0;
        end else begin
            dsram_addr_prev_q &lt;= dsram_addr_o;
        end
    end

    logic addr_stable;
    assign addr_stable = (dsram_addr_o == dsram_addr_prev_q);

    // === Instruction Fetch === //
    fetch u_fetch (
        .clk_i(clk_i),
        .rst_i(rst_i),
        .en_i(en_i),
        .stall_core_i(stall_core),
        .isram_en_o(isram_en_o),
        .isram_addr_o(isram_addr_o),
        .isram_rdata_i(isram_rdata_i),
        .isram_rready_i(isram_rready_i),
        .instr_o(instr),
        .pc_o(current_pc),
        .instr_vld_o(instr_vld),
        .branch_vld_i(branch_vld),
        .branch_trgt_i(branch_trgt),
        .branch_taken_i(branch_taken)
    );

    assign branch_vld       = branch_vld_o;
    assign branch_trgt_full = current_pc + imm_o;
    assign branch_trgt      = branch_trgt_full[11:2];

    // === Register File === //
    reg_file u_reg_file (
        .clk_i(clk_i),
        .rst_i(rst_i),
        .rs1_addr_i(rs1_addr_i),
        .rs2_addr_i(rs2_addr_i),
        .rs1_data_o(rs1_data_o),
        .rs2_data_o(rs2_data_o),
        .rd_write_en_i(rd_write_en_i),
        .rd_addr_i(rd_addr_i),
        .rd_data_i(rd_data_i),
        .reg_values_o(reg_values_o)
    );

    assign rs1_addr_i    = rs1_addr_o;
    assign rs2_addr_i    = rs2_addr_o;
    assign rd_addr_i     = rd_addr_o;
    assign rd_data_i     = mem_en_o ? mem_data_o : alu_result_o; //if mem en is high, then we are doing a load, so we want to write the data from memory to the reg file
    assign rd_write_en_i = rd_write_en_o &amp;&amp; ~stall_core; //untied :D

    assign reg_crossbar_o = reg_values_o;

    // === Decode === //
    decode u_decode(
        .clk_i(clk_i),
        .rst_i(rst_i),
        .en_i(en_i),
        .instr_i(instr),
        .rs1_addr_o(rs1_addr_o),
        .rs2_addr_o(rs2_addr_o),
        .rd_addr_o(rd_addr_o),
        .imm_o(imm_o),
        .alu_op_o(alu_op_o),
        .rd_write_en_o(rd_write_en_o),
        .mem_en_o(mem_en_o),
        .mem_write_en_o(mem_write_en_o),
        .branch_vld_o(branch_vld_o),
        .halt_o(halt_o),
        .imm_format_o(imm_format_o)
    );

    assign alu_operand_b = imm_format_o ? imm_o : rs2_data_o;

    // === ALU === //
    alu u_alu(
        .operand_a_i(rs1_data_o),
        .operand_b_i(alu_operand_b),
        .alu_op_i(alu_op_o),
        .alu_result_o(alu_result_o)
    );

    assign stall_core = halted_o | ~en_i | (mem_en_o &amp; (~dsram_rready_i | ~addr_stable)); //you would also stall if you need to do a memory operation and it wasnt ready yet

    // === Memory === //
    memory u_memory(
        .clk_i(clk_i),
        .rst_i(rst_i),
        .en_i(en_i),
        .mem_en_i(mem_en_o),
        .mem_write_en_i(mem_write_en_o),
        .alu_result_i(alu_result_o),
        .rs2_data_i(rs2_data_o),
        .dsram_rdata_i(dsram_rdata_i),
        .mem_data_o(mem_data_o),
        .dsram_en_o(dsram_en_o),
        .dsram_write_en_o(dsram_write_en_o),
        .dsram_addr_o(dsram_addr_o),
        .dsram_wdata_o(dsram_wdata_o)
    );

    always_ff @(posedge clk_i) begin //for when theres a positive clock edge and reset is high, we reset halted to low, else stay halt
        if (rst_i) begin
            halted_o &lt;= 1'b0;
        end else if (halt_o) begin
            halted_o &lt;= 1'b1;
        end
    end

    // === Branch EQ === //
    branch_eq u_branch_eq(
        .rs1_data_i(rs1_data_o),
        .rs2_data_i(rs2_data_o),
        .branch_vld_i(branch_vld_o),
        .branch_taken_o(branch_taken)
    );

endmodule</code></pre>
</details>

</div>
</details>


<details class="accordion-group">
<summary>UVM Design + Testbench</summary>
<div class="accordion-group-body">

<div class="code-description">
  <strong>Approach:</strong> To verify the cpu's complete reliability and complete code coverage, I built a UVM-style testbench with 30+ constrained-random, directed-functional, and assertion-based tests, run in Cadence Xcelium. Constrained-random tests exercised the datapath with randomized instruction sequences and operands to deliver edge cases, directed-functional tests targeted specific instruction behaviors, and assertions caught control-logic violations as soon as they occurred. The core currently passes all 13 functional tests, covering R-type (add, sub, sll, srl), I-type (addi, lw, ebreak), S-type (sw), and B-type (beq) instructions.
  <br><br>
  <img src="/images/riscv-uvm-tb-structure.png" alt="UVM-style testbench structure: sequencer, driver, monitor, scoreboard, and DUT connected through cpu_if inside cpu_tb_top" style="width:100%; display:block; margin:6px 0 0; border-radius:6px; border:1px solid #30363d;">
</div>

<details>
<summary>Sequencer</summary>
<div class="code-description">
  <strong>Approach:</strong> The sequencer is what generates programs and tracks the reachable generation state, sending requests through a mailbox. The system verilog header file for this was provided therefore I'm going to focus on functionality instead of design decisions.
  <br><br>
  First, we parameterize the sequencer with 32 bit data size and 14 bit address size, and establish a mailbox which allows us to send transactions to the driver. Notice how data memory is shadowed, this creates a private temporary copy of memory which our sequencer uses. Additionally, we have a default constructor to instantiate the mailbox and set the shadow memory to 0.
  <br><br>
  Next, we go through a series of tasks including generate program, send write transactions, send read transactions, load program, generate xbar, and wait for empty.
  <br><br>
  Generate program is where we build a random program and enqueue its instructions as writes to instruction memory. This leads to instantiating the instruction and creating a shadow copy of the reference model. Essentially, my code cycles through all the instructions, randomizes each one off a snapshot of the current registers, and checks which instruction it's dealing with. If memory related, it determines which address is being accessed (rs1 + imm), and throws an error if the low 2 bits of the address aren't 00 (not word aligned) or the address is past the last word of data memory (DSRAM_WORDS*4-4). After each instruction, the shadow model only steps if that instruction is actually reachable, since a taken branch can skip some, so later instructions get randomized off the real register state. Then the ebreak gets appended so the program always ends with a halt. If the shadow model still hasn't halted after the ebreak, it throws an error since that means a branch jumped past the end of the program. Finally, every program word gets sent to instruction memory as a write transaction.
  <br><br>
  For sending write transactions, its header takes in an address and data. The instance variables of the transaction are assigned, and if the address is in the data memory window (window_of just returns which memory region an address maps to) and word aligned, it writes the data into the shadow memory at addr 11-2. Then it puts the transaction in the mailbox.
  <br><br>
  Sending read transactions is pretty similar, the main difference lies in is_write being set low, the kind enum being XBAR_READ, and no shadow memory update. The mailbox input code is pretty similar.
  <br><br>
  The load program task utilizes sending write transactions by cycling through the program and sending those transactions through the mailbox.
  <br><br>
  For generating xbar, it cycles through, instantiates a new random transaction, and puts it in the mailbox (it throws an error if randomization fails).
  <br><br>
  Lastly, the wait for empty task just loops while the mailbox still has transactions in it, waiting #10 (10 time units of sim time) between each check, until the driver has pulled everything out.
</div>
<pre><code class="language-verilog">/*
 * Builds programs and external-port transactions, then sends them to the
 * driver through xbar_box. The sequencer describes intent but never drives or
 * observes the DUT directly.
 */
class cpu_sequencer #(int DataSize=32, int AddrSize=14);

    mailbox #(cpu_xbar_item #(DataSize, AddrSize)) xbar_box;

    // Mirror data-memory initialization writes. gen_program starts a private
    // reference model from this image and advances it only along the generated
    // program's reachable path. This is generation context, not DUT checking.
    logic [31:0] shadow_dmem [DSRAM_WORDS];

    // Constructor
    function new();
        xbar_box = new();
        foreach (shadow_dmem[i]) begin
            shadow_dmem[i] = '0;
        end
    endfunction: new

    // Build a random program and enqueue frontdoor instruction writes.
    // idx and prog_len are assigned before randomization because branch
    // constraints depend on the instruction's position.
    task gen_program(input int num, input bit verbose=1'b1);
        cpu_seq_item #(DataSize, AddrSize) instr;
        cpu_ref_model shadow;
        logic [31:0] program_words [$];
        logic [31:0] effective_addr;
        bit reachable;
        int prog_len;

        if ((num &lt; 0) || (num &gt;= ISRAM_WORDS)) begin
            $fatal(1,
                    "%0t Seq: program needs 0..%0d random instructions, got %0d",
                    $time, ISRAM_WORDS - 1, num);
        end

        prog_len = num + 1; // +1 for the ebreak
        shadow = new();
        shadow.load_dmem(shadow_dmem);

        for (int i = 0; i &lt; num; i++) begin
            instr = new();
            instr.idx = i;
            instr.prog_len = prog_len;
            foreach (shadow.regs[r]) begin
                instr.reg_snapshot[r] = shadow.regs[r];
            end
            if (!instr.randomize()) begin
                $fatal(1, "%0t Seq: state-aware randomization failed for instruction %0d",
                        $time, i);
            end

            // Keep this independent diagnostic while c_mem_align is a member
            // TODO. If it fires, the generated instruction violated the
            // effective-address contract described on that constraint.
            if (instr.op inside {OP_LW, OP_SW}) begin
                effective_addr = instr.reg_snapshot[instr.rs1] + instr.imm;
                if ((effective_addr[1:0] != 2'b00) ||
                        (effective_addr &gt; ((DSRAM_WORDS * 4) - 4))) begin
                    $fatal(1,
                            "%0t Seq: illegal effective byte address 0x%08x for %s; complete c_mem_align",
                            $time, effective_addr, instr.asm());
                end
            end
            if (verbose) begin
                instr.display();
            end
            program_words.push_back(instr.encode());

            // Taken forward branches may skip generated slots. They still
            // belong in instruction memory, but skipped instructions must not
            // change the state supplied to a later reachable instruction.
            reachable = !shadow.halted &amp;&amp; (shadow.pc[11:2] == i);
            shadow.imem[i] = instr.encode();
            if (reachable) begin
                shadow.step();
            end
        end

        // Append ebreak explicitly so a random program cannot halt early
        instr = new();
        instr.idx = num;
        instr.prog_len = prog_len;
        instr.op = OP_EBREAK;
        instr.rs1 = '0;
        instr.rs2 = '0;
        instr.rd = '0;
        instr.imm = 0;
        if (verbose) begin
            instr.display();
        end
        program_words.push_back(instr.encode());
        shadow.imem[num] = instr.encode();

        if (!shadow.halted &amp;&amp; (shadow.pc[11:2] == num)) begin
            shadow.step();
        end
        if (!shadow.halted) begin
            $fatal(1,
                    "%0t Seq: generated control flow missed the final ebreak (pc=0x%08x); complete c_branch_target",
                    $time, shadow.pc);
        end

        foreach (program_words[i]) begin
            send_write_trans(word_addr(ISRAM_BASE, i), program_words[i]);
        end
    endtask: gen_program

    // Stage one external write transaction
    task send_write_trans(input logic [AddrSize-1:0] addr, input logic [DataSize-1:0] data);
        cpu_xbar_item #(DataSize, AddrSize) trans;

        trans = new();
        trans.kind = XBAR_WRITE;
        trans.addr = addr;
        trans.data = data;
        trans.is_write = 1'b1;
        if ((window_of(addr) == WIN_DSRAM) &amp;&amp; (addr[1:0] == 2'b00)) begin
            shadow_dmem[addr[11:2]] = data;
        end
        xbar_box.put(trans);
    endtask: send_write_trans

    // Stage one external read transaction
    task send_read_trans(input logic [AddrSize-1:0] addr);
        cpu_xbar_item #(DataSize, AddrSize) trans;

        trans = new();
        trans.kind = XBAR_READ;
        trans.addr = addr;
        trans.is_write = 1'b0;
        xbar_box.put(trans);
    endtask: send_read_trans

    // Stage a program as instruction-memory writes starting at word zero
    task load_program(const ref logic [31:0] prog [$]);
        foreach (prog[i]) begin
            send_write_trans(word_addr(ISRAM_BASE, i), prog[i]);
        end
    endtask: load_program

    // Generate external-port traffic. cpu_xbar_item constraints define the
    // useful behavior; the mailbox mechanics are supplied.
    task gen_xbar(input int num, input bit verbose=1'b0);
        cpu_xbar_item #(DataSize, AddrSize) trans;

        for (int i = 0; i &lt; num; i++) begin
            trans = new();
            if (!trans.randomize()) begin
                $error($stime, " Seq: randomization failed for xbar item %0d\n", i);
            end
            if (verbose) begin
                trans.display();
            end
            xbar_box.put(trans);
        end
    endtask: gen_xbar

    // Wait until the driver has pulled every staged mailbox transaction
    task wait_for_empty();
        while (xbar_box.num() != 0) begin
            #10;
        end
    endtask: wait_for_empty

endclass: cpu_sequencer</code></pre>
</details>

<details>
<summary>Driver</summary>
<div class="code-description">
  <strong>Approach:</strong> The next part of the UVM-style testbench is the driver, which converts the high-level requests into cycle-accurate pin activity. Like the sequencer, only a portion of this was written by me so I'm going to focus on the functionality of code versus design decisions.
  <br><br>
  I'd like to point out how there is an instance variable of a cpu interface, whose low level details will be covered later on. However, this is how system verilog can bundle signals together for functionality. Additionally, there is also a mailbox variable instantiated, and a few more helper variables as well as constants.
  <br><br>
  The driver has a constructor which assigns the modifiable instance variables to their defaults (whether that's passed in or a constant). Next, the driver has a variety of tasks that follows the class, including reset, xbar writing, xbar reading, starting the cpu, waiting for a halt, running a program, halting the cpu, and a main driver loop.
  <br><br>
  In reset, you can intuitively guess that each signal gets put into its default position, which is used as 0 for most. The reset is then held for 5 cycles instead of 1 to make sure everything in the DUT actually sees reset on a clock edge and settles, and then asserts reset low, waiting 2 more cycles before anything else runs.
  <br><br>
  Xbar write is how we send a write through the DUT's external memory port. First it throws an error if the address isn't word aligned. Then on the next clock it puts the address and data on the port and sets write enable high, and one cycle later it drops write enable and clears the address and data back to 0.
  <br><br>
  Xbar read is pretty similar, it checks alignment, then puts the address on the port and sets read enable high. Then it waits for rready while counting cycles, and if it hits the xbar timeout it increments the timeouts and throws an error, else it saves the read data into last_rdata. Lastly it drops read enable and clears the address.
  <br><br>
  Starting the cpu first asserts enable cpu high, then waits one clock cycle, then asserts enable cpu low.
  <br><br>
  Waiting for the cpu to halt counts clock cycles until the cpu reports halted, and times out if the count hits the limit. If it gets timed out, it increments the timeouts and throws an error, else the last run completed is set high.
  <br><br>
  Running a program essentially starts the cpu and then waits for it to halt.
  <br><br>
  Halting the cpu sets halt cpu high, then waits each clock cycle while the cpu is still active, and times out if the count hits the run timeout. Then it sets halt cpu back low, and if timed out, it throws an error.
  <br><br>
  Lastly, the run task essentially keeps taking transactions from the mailbox and drives them through the DUT, doing a write or read depending on is_write.
</div>
<pre><code class="language-verilog">/*
 * Converts sequences from the sequencer into signals that drive the external
 * port of the DUT. This is the only class that drives the DUT. It uses the
 * clocking block to avoid races with the monitor.
 *
 * Check memory_controller to see how it arbitrates memory ownership between
 * the CPU and the external port, and acts as a crossbar (xbar) to route external
 * access to ISRAM, DSRAM, and registers.
 */
class cpu_driver #(int DataSize=32, int AddrSize=14);

    virtual interface cpu_if #(.DataSize(DataSize), .AddrSize(AddrSize)) cpuVif;

    mailbox #(cpu_xbar_item #(DataSize, AddrSize)) xbar_box;

    // Maximum cycles to wait for an external read to finish
    int xbar_timeout = 32;

    // Maximum cycles to wait for the CPU to halt
    int run_timeout = 20000;

    int timeouts;                // Counts timeout failures
    bit last_run_completed;      // High when the CPU reports a clean halt

    logic [DataSize-1:0] last_rdata;  // Captured value from the most recent xbar_read

    // Constructor
    function new(virtual interface cpu_if #(DataSize, AddrSize) cpuVif,
                 mailbox #(cpu_xbar_item #(DataSize, AddrSize)) xbar_box);
        this.cpuVif   = cpuVif;
        this.xbar_box = xbar_box;
        this.timeouts = 0;
        this.last_run_completed = 1'b0;
    endfunction: new

    // Put the DUT into a known reset state
    task reset_task();
        cpuVif.cb.en_cpu   &lt;= 1'b0;
        cpuVif.cb.reset    &lt;= 1'b1;
        cpuVif.cb.halt_cpu &lt;= 1'b0;
        cpuVif.cb.addr     &lt;= '0;
        cpuVif.cb.wdata    &lt;= '0;
        cpuVif.cb.w_en     &lt;= 1'b0;
        cpuVif.cb.r_en     &lt;= 1'b0;

        repeat (5) @(cpuVif.cb);  // reset is held for 5 cycles instead of 1

        cpuVif.cb.reset &lt;= 1'b0;
        repeat (2) @(cpuVif.cb);
    endtask: reset_task

    // Send one write through the DUT's external memory port
    task xbar_write(input logic [AddrSize-1:0] addr, input logic [DataSize-1:0] data);
        if (addr[1:0] != 2'b00) begin
            $error($stime, " Drv: external write address 0x%0x is not word aligned\n", addr);
        end

        @(cpuVif.cb);
        cpuVif.cb.addr  &lt;= addr;
        cpuVif.cb.wdata &lt;= data;
        cpuVif.cb.w_en  &lt;= 1'b1;

        @(cpuVif.cb);
        cpuVif.cb.w_en  &lt;= 1'b0;
        cpuVif.cb.addr  &lt;= '0;
        cpuVif.cb.wdata &lt;= '0;
    endtask: xbar_write

    // Send one read through the external memory port and wait for its data
    task xbar_read(input logic [AddrSize-1:0] addr);
        bit timed_out;
        int count;

        if (addr[1:0] != 2'b00) begin
            $error($stime, " Drv: external read address 0x%0x is not word aligned\n", addr);
        end

        timed_out = 1'b0;
        count     = 0;

        @(cpuVif.cb);
        cpuVif.cb.addr &lt;= addr;
        cpuVif.cb.r_en &lt;= 1'b1;
        @(cpuVif.cb);

        while (!cpuVif.cb.rready &amp;&amp; !timed_out) begin
            count++;
            if (count &gt;= xbar_timeout) timed_out = 1'b1;
            @(cpuVif.cb);
        end

        if (timed_out) begin
            timeouts++;
            $error($stime, " Drv: external read at 0x%0x timed out after %0d cycles\n", addr, xbar_timeout);
        end else begin
            last_rdata = cpuVif.cb.rdata;
        end

        cpuVif.cb.r_en &lt;= 1'b0;
        cpuVif.cb.addr &lt;= '0;
    endtask: xbar_read

    // Drive a start request for one CPU run
    task start_cpu();
        cpuVif.cb.en_cpu &lt;= 1'b1;
        @(cpuVif.cb);
        cpuVif.cb.en_cpu &lt;= 1'b0;
    endtask: start_cpu

    // Wait for the CPU to halt, or fail after the allowed number of cycles
    task wait_for_halt(output int cycles, input int max_cycles=0);
        int limit;
        bit timed_out;

        limit     = (max_cycles == 0) ? run_timeout : max_cycles;
        cycles    = 0;
        timed_out = 1'b0;
        last_run_completed = 1'b0;

        while (!cpuVif.cb.cpu_halted &amp;&amp; !timed_out) begin
            @(cpuVif.cb);
            cycles++;
            if (cycles &gt;= limit) timed_out = 1'b1;
        end

        if (timed_out) begin
            timeouts++;
            $error($stime, " Drv: CPU did not halt within %0d cycles\n", limit);
        end else begin
            last_run_completed = 1'b1;
        end
    endtask: wait_for_halt

    // Start CPU and wait for it to halt
    task run_program(input int max_cycles=0);
        int cycles;

        last_run_completed = 1'b0;
        start_cpu();
        wait_for_halt(cycles, max_cycles);
    endtask: run_program

    // Stop a program through an external halt and wait for memory ownership
    // to return to the external port
    task halt_cpu_now();
        int count;
        bit timed_out;

        count     = 0;
        timed_out = 1'b0;

        @(cpuVif.cb);
        cpuVif.cb.halt_cpu &lt;= 1'b1;

        while (cpuVif.cb.cpu_active &amp;&amp; !timed_out) begin
            @(cpuVif.cb);
            count++;
            if (count &gt;= run_timeout) timed_out = 1'b1;
        end

        cpuVif.cb.halt_cpu &lt;= 1'b0;

        if (timed_out) begin
            timeouts++;
            $error($stime, " Drv: halt_cpu_now timed out waiting for external ownership\n");
        end
    endtask: halt_cpu_now

    // Main driver loop. Keeps taking transactions from the mailbox and
    // driving them through the DUT
    task run();
        cpu_xbar_item #(DataSize, AddrSize) trans;

        forever begin
            xbar_box.get(trans);
            if (trans.is_write) begin
                xbar_write(trans.addr, trans.data);
            end else begin
                xbar_read(trans.addr);
            end
        end
    endtask: run

endclass: cpu_driver</code></pre>
</details>


<details>
<summary>DUT</summary>
<div class="code-description">
  <strong>Approach:</strong> The DUT (design under test) is our actual functional cpu created in the RTL phase now being integrated into the UVM testbench. Again, for this section it was provided as its main function is to be a structural interconnecting file between the UVM and the cpu_top designed in RTL.
</div>
<pre><code class="language-verilog">`define functional
module chip_top(
    input  logic        clk_i,
    input  logic        rst_i,
    input  logic        en_cpu_i,
    input  logic        halt_cpu_i,
    output logic        cpu_halted_o,

    // Crossbar Interface to memory + regfile
    input  logic [13:0] addr_i,
    input  logic [31:0] wdata_i,
    input  logic        w_en_i,
    input  logic        r_en_i,
    output logic [31:0] rdata_o,
    output logic        rready_o
);

    // Signal Declarations
    logic        isram_en;
    logic        isram_write_en;
    logic [9:0]  isram_addr;
    logic [31:0] isram_wdata;
    logic [31:0] isram_rdata;
    logic        isram_rready;

    logic        dsram_en;
    logic        dsram_write_en;
    logic [9:0]  dsram_addr;
    logic [31:0] dsram_wdata;
    logic [31:0] dsram_rdata;
    logic        dsram_rready;

    logic        core_isram_en;
    logic [9:0]  core_isram_addr;
    logic [31:0] core_isram_rdata;

    logic        core_dsram_en;
    logic        core_dsram_write_en;
    logic [9:0]  core_dsram_addr;
    logic [31:0] core_dsram_wdata;
    logic [31:0] core_dsram_rdata;

    logic [31:0] register_crossbar [0:31];
    logic        cpu_enable;
    logic        cpu_enable_q;
    logic        next_cpu_enable;

    always_comb begin
        if(cpu_enable) begin
            next_cpu_enable = (cpu_halted_o || halt_cpu_i) ? 1'b0 : 1'b1;
        end else begin
            next_cpu_enable = en_cpu_i &amp; ~cpu_halted_o; // if CPU initiates a halt, the chip must be reset before another program can be read.
        end
    end

    always_ff @(posedge clk_i) begin
        cpu_enable &lt;= (rst_i) ? 1'b0 : next_cpu_enable;
    end

    always_ff @(posedge clk_i) begin
        cpu_enable_q &lt;= (rst_i) ? 1'b0 : cpu_enable;
    end

    cpu_top cpu (
        .clk_i(clk_i),
        .rst_i(rst_i),
        .en_i(cpu_enable_q),
        .halted_o(cpu_halted_o),
        .reg_crossbar_o(register_crossbar),
        .isram_en_o(core_isram_en),
        .isram_addr_o(core_isram_addr),
        .isram_rdata_i(core_isram_rdata),
        .isram_rready_i(core_isram_rready),
        .dsram_en_o(core_dsram_en),
        .dsram_write_en_o(core_dsram_write_en),
        .dsram_addr_o(core_dsram_addr),
        .dsram_wdata_o(core_dsram_wdata),
        .dsram_rdata_i(core_dsram_rdata),
        .dsram_rready_i(core_dsram_rready)
    );

    sram_wrapper data_memory (
        .clk_i(clk_i),
        .rst_i(rst_i),
        .en_i(dsram_en),
        .write_en_i(dsram_write_en),
        .addr_i(dsram_addr),
        .wdata_i(dsram_wdata),
        .rdata_o(dsram_rdata),
        .rready_o(dsram_rready)
    );

    sram_wrapper instruction_memory (
        .clk_i(clk_i),
        .rst_i(rst_i),
        .en_i(isram_en),
        .write_en_i(isram_write_en),
        .addr_i(isram_addr),
        .wdata_i(isram_wdata),
        .rdata_o(isram_rdata),
        .rready_o(isram_rready)
    );

    memory_controller mem_ctrl (
        .cpu_enabled_d_i(cpu_enable), // fix started fetch bubble
        .cpu_enabled_q_i(cpu_enable_q),
        .core_isram_en_i(core_isram_en),
        .core_isram_addr_i(core_isram_addr),
        .core_isram_rdata_o(core_isram_rdata),
        .core_isram_rready_o(core_isram_rready),
        .core_dsram_en_i(core_dsram_en),
        .core_dsram_write_en_i(core_dsram_write_en),
        .core_dsram_addr_i(core_dsram_addr),
        .core_dsram_wdata_i(core_dsram_wdata),
        .core_dsram_rdata_o(core_dsram_rdata),
        .core_dsram_rready_o(core_dsram_rready),
        .addr_i(addr_i),
        .wdata_i(wdata_i),
        .w_en_i(w_en_i),
        .r_en_i(r_en_i),
        .rdata_o(rdata_o),
        .rready_o(rready_o),
        .isram_en_o(isram_en),
        .isram_write_en_o(isram_write_en),
        .isram_addr_o(isram_addr),
        .isram_wdata_o(isram_wdata),
        .isram_rdata_i(isram_rdata),
        .isram_rready_i(isram_rready),
        .dsram_en_o(dsram_en),
        .dsram_write_en_o(dsram_write_en),
        .dsram_addr_o(dsram_addr),
        .dsram_wdata_o(dsram_wdata),
        .dsram_rdata_i(dsram_rdata),
        .dsram_rready_i(dsram_rready),
        .register_crossbar_i(register_crossbar)
    );

endmodule</code></pre>
</details>


<details>
<summary>Monitor</summary>
<div class="code-description">
  <strong>Approach:</strong> Monitor is the portion of the UVM that literally monitors the interface's signals and turns the observed behavior into transactions. Again, most of this code was provided so functionality will be emphasized instead.
  <br><br>
  First, the interface of the CPU is instantiated, as well as a mailbox for the transactions. There are also a bunch of state variables for keeping track of pending external reads, cpu loads and stores that are still in flight, and the previous reset, active, and halted states so the monitor can tell when something changes. The constructor just sets all of these to 0, creates the mailbox, and turns logging on.
  <br><br>
  Next, there are a few tasks including send, observe external read, observe cpu memory, and the main run loop.
  <br><br>
  Send essentially creates a new transaction with whatever kind, address, data, and write flag was observed, and puts it in the mailbox for the scoreboard.
  <br><br>
  Observe external read matches each external read request with its response. If there's no read pending, it saves the address and marks a read as pending, then once rready goes high it logs the read and sends it to the scoreboard with the data that came back.
  <br><br>
  Observe cpu memory is how the monitor reports each cpu data memory access only once. For stores, it saves the address and data while the store is active, and once the store isn't active anymore it sends it. If a different store starts right after with no idle cycle in between, it sends the old one first so it doesn't get overwritten. Loads work the same way, except it also tracks that a load is in flight and captures the read data.
  <br><br>
  Lastly, the run task checks the interface every clock cycle. By comparing against the previous cycle, it sends an event when reset goes high (and clears all the pending state), when the cpu starts, and when the cpu halts. It also sends external writes when the cpu isn't active, and calls the read and memory tasks whenever there's something for them to handle. At the end of each cycle it saves the current active and halted states for the next comparison.
</div>
<pre><code class="language-verilog">/*
 * Watches the DUT interface and sends observed events to the scoreboard. It
 * keeps enough state to match requests with responses, including responses
 * that take more than one cycle.
 */
class cpu_monitor #(int DataSize=32, int AddrSize=14);

    virtual interface cpu_if #(.DataSize(DataSize), .AddrSize(AddrSize)) cpuVif;

    mailbox #(cpu_xbar_item #(DataSize, AddrSize)) mon_box;

    // State for external reads
    bit                  pending_read;                 // A read is waiting for rready
    logic [AddrSize-1:0] pending_read_addr;            // Address of that read

    // State for CPU data-memory requests
    bit                  load_in_flight;    // A CPU load is waiting for data
    logic [9:0]          load_addr;         // Address of that load
    bit                  prev_store_valid;  // A store was still active last cycle
    logic [9:0]          prev_store_addr;   // Address of that store
    logic [DataSize-1:0] prev_load_data;    // Data captured on the last active cycle of that load
    logic [DataSize-1:0] prev_store_data;   // Data for that store
    bit                  prev_load_valid;   // A load was still active last cycle
    logic [9:0]          prev_load_addr;    // Address of that load

    // Detecting state changes
    bit prev_cpu_active;          // Previous CPU memory-ownership state
    bit prev_cpu_halted;          // Previous CPU halt state
    bit prev_reset;               // Previous reset state
    int errors;                   // Number of interface errors found

    bit log_transactions;         // Optional transaction logging flag

    // Constructor
    function new(virtual interface cpu_if #(DataSize, AddrSize) cpuVif);
        this.cpuVif = cpuVif;
        this.mon_box = new();
        this.pending_read     = 1'b0;
        this.load_in_flight   = 1'b0;
        this.prev_store_valid = 1'b0;
        this.prev_load_valid  = 1'b0;
        this.prev_cpu_active  = 1'b0;
        this.prev_cpu_halted  = 1'b0;
        this.prev_reset       = 1'b0;
        this.log_transactions = 1'b1;
        this.errors           = 0;
    endfunction: new

    // Create a transaction for an observed event and send it to the scoreboard
    task send(input trans_kind_e kind,
              input logic [AddrSize-1:0] addr, input logic [DataSize-1:0] data,
              input logic is_write=1'b0);

        cpu_xbar_item #(DataSize, AddrSize) trans;

        trans = new();
        trans.kind     = kind;
        trans.addr     = addr;
        trans.data     = data;
        trans.is_write = is_write;

        mon_box.put(trans);
    endtask: send

    // Match each external read request with its response
    task observe_external_read();
        if (!pending_read) begin
            // A new external read request just started this cycle
            pending_read      = 1'b1;
            pending_read_addr = cpuVif.cb.addr;
        end

        if (cpuVif.cb.rready) begin
            if (log_transactions) begin
                $display($stime, " Mon: External read Addr: 0x%04x, Data: 0x%08x\n",
                         pending_read_addr, cpuVif.cb.rdata);
            end
            send(XBAR_READ, pending_read_addr, cpuVif.cb.rdata, 1'b0);
            pending_read = 1'b0;
        end
    endtask: observe_external_read

    // Report each CPU data-memory request once
    task observe_cpu_memory();
        bit active;

        active = cpuVif.cb.cpu_active &amp;&amp; cpuVif.cb.dsram_en;

        // Stores
        if (active &amp;&amp; cpuVif.cb.dsram_write_en) begin
            if (prev_store_valid &amp;&amp; (cpuVif.cb.dsram_addr != prev_store_addr)) begin
                // A different store started before the previous one was
                // reported (no idle cycle between them) - flush it now so
                // it isn't silently overwritten.
                send(CPU_STORE, {4'b0, prev_store_addr}, prev_store_data, 1'b1);
            end
            prev_store_valid = 1'b1;
            prev_store_addr  = cpuVif.cb.dsram_addr;
            prev_store_data  = cpuVif.cb.dsram_wdata;
        end else if (prev_store_valid &amp;&amp; !active) begin
            send(CPU_STORE, {4'b0, prev_store_addr}, prev_store_data, 1'b1);
            prev_store_valid = 1'b0;
        end

        // Loads
        if (active &amp;&amp; !cpuVif.cb.dsram_write_en) begin
            if (prev_load_valid &amp;&amp; (cpuVif.cb.dsram_addr != prev_load_addr)) begin
                // Same reasoning as stores: a different load started before
                // the previous one was reported.
                send(CPU_LOAD, {4'b0, prev_load_addr}, prev_load_data, 1'b0);
            end
            load_in_flight  = 1'b1;
            load_addr       = cpuVif.cb.dsram_addr;
            prev_load_valid = 1'b1;
            prev_load_addr  = cpuVif.cb.dsram_addr;
            prev_load_data  = cpuVif.cb.dsram_rdata;
        end else if (prev_load_valid &amp;&amp; !active) begin
            send(CPU_LOAD, {4'b0, prev_load_addr}, prev_load_data, 1'b0);
            load_in_flight  = 1'b0;
            prev_load_valid = 1'b0;
        end
    endtask: observe_cpu_memory

    // Monitor the DUT once per clock and pass new events to the scoreboard
    task run();
        forever begin
            @(cpuVif.cb);

            if (cpuVif.cb.reset &amp;&amp; !prev_reset) begin
                send(DUT_RESET, '0, '0);
                pending_read = 1'b0;
                load_in_flight = 1'b0;
                prev_store_valid = 1'b0;
                prev_load_valid = 1'b0;
                $display($stime, " Mon: Reset asserted\n");
            end
            prev_reset = cpuVif.cb.reset;

            if (cpuVif.cb.cpu_active &amp;&amp; !prev_cpu_active) begin
                send(CPU_START, '0, '0);
                $display($stime, " Mon: CPU started executing\n");
            end

            if (cpuVif.cb.cpu_halted &amp;&amp; !prev_cpu_halted) begin
                send(CPU_HALT, '0, '0);
                $display($stime, " Mon: cpu_halted_o asserted\n");
            end

            if (cpuVif.cb.w_en &amp;&amp; !cpuVif.cb.cpu_active) begin
                if (log_transactions) begin
                    $display($stime, " Mon: External write Addr: 0x%04x, Data: 0x%08x\n",
                             cpuVif.cb.addr, cpuVif.cb.wdata);
                end

                send(XBAR_WRITE, cpuVif.cb.addr, cpuVif.cb.wdata, 1'b1);
            end

            if ((cpuVif.cb.r_en &amp;&amp; !cpuVif.cb.cpu_active) || pending_read) begin
                observe_external_read();
            end

            if (load_in_flight || (cpuVif.cb.cpu_active &amp;&amp; cpuVif.cb.dsram_en) ||
                prev_store_valid || prev_load_valid) begin
                observe_cpu_memory();
            end

            prev_cpu_active = cpuVif.cb.cpu_active;
            prev_cpu_halted = cpuVif.cb.cpu_halted;
        end
    endtask: run

endclass: cpu_monitor</code></pre>
</details>


<details>
<summary>Scoreboard</summary>
<div class="code-description">
  <strong>Approach:</strong> The scoreboard essentially monitors the results that the monitor gives it, and compares it with the expected results of a correct CPU.
  <br><br>
  First, there's a mailbox for the transactions coming from the monitor and an instance of the reference model, which is the golden model that predicts what a correct cpu should do. The scoreboard also keeps its own expected instruction memory, data memory, registers, and a queue of expected stores, along with some counters for checks and errors. The constructor sets all of these to defaults, with instruction memory filled with ebreaks and everything else at 0.
  <br><br>
  Next, set test just sets the test name that shows up when something fails, and fail increments the errors, prints the error, and ends the sim unless NO_STOP_ON_ERROR is passed in, so it can keep going and record every mismatch during bug hunting.
  <br><br>
  The run task is the main part, where it keeps taking transactions from the mailbox and handles each kind with a case statement. On a reset, it clears the expected registers and stores but leaves memory alone. On an external write, it updates the expected instruction or data memory, and fails if something tries to write to the register window since that's read only. On an external read, it compares the data that came back with the expected memory or register value.
  <br><br>
  When the cpu starts, it loads the expected memories into the reference model and runs it, saving the predicted registers and stores. Then each cpu store gets compared with the next predicted store (and the expected memory gets updated either way since the write really happened), and each cpu load gets compared with the expected data memory. Lastly, when the cpu halts, it checks that there are no predicted stores left that never showed up, and that the expected data memory matches the reference model.
</div>
<pre><code class="language-verilog">/*
 * Checks monitor transactions against independent predictions of what the DUT
 * should do, with the help of a golden model (ref_model). It keeps its own
 * memory and register values to check against the actual DUT.
 */
class cpu_sb #(int DataSize=32, int AddrSize=14);

    mailbox #(cpu_xbar_item #(DataSize, AddrSize)) sb_box;

    cpu_ref_model ref_model;

    // DUT state as tracked by the scoreboard
    logic [31:0] expected_imem [ISRAM_WORDS];
    logic [31:0] expected_dmem [DSRAM_WORDS];
    logic [31:0] expected_regs [REG_COUNT];
    ref_store_t  expected_stores [$];

    // Test and comparison states
    string test_name;          // Name shown with a scoreboard failure
    bit program_running;       // A CPU program has an active reference prediction
    bit log_transactions;      // Optional external-write logging switch

    // Register reads are checked only after the CPU finishes normally
    bit checking_regs;            // Compare register reads only after a clean halt
    int checks;                   // Number of completed comparisons
    int errors;                   // Number of scoreboard mismatches
    int observed_stores;          // CPU stores seen in the current program

    // Constructor
    function new(mailbox #(cpu_xbar_item #(DataSize, AddrSize)) sb_box);
        this.sb_box = sb_box;
        this.ref_model = new();
        this.test_name = "startup";
        this.program_running = 1'b0;
        this.log_transactions = 1'b1;
        this.checking_regs = 1'b1;
        this.checks = 0;
        this.errors = 0;
        foreach (expected_imem[i]) begin
            expected_imem[i] = EBREAK_WORD;
        end
        foreach (expected_dmem[i]) begin
            expected_dmem[i] = '0;
        end
        foreach (expected_regs[i]) begin
            expected_regs[i] = '0;
        end
    endfunction: new

    function void set_test(input string name);
        this.test_name = name;
    endfunction: set_test

    // Record every mismatch during bug hunt, while retaining fail-fast behavior
    // for normal member regressions.
    function void fail(input string message);
        errors++;
        $error($stime, " SB: [%s] %s\n", test_name, message);
        if (!$test$plusargs("NO_STOP_ON_ERROR"))
            $finish;
    endfunction: fail

    // Check monitor transactions against predictions
    task run();
        cpu_xbar_item #(DataSize, AddrSize) trans;

        forever begin
            sb_box.get(trans);

            case (trans.kind)

                // Reset clears CPU state but does not erase the memories
                DUT_RESET: begin
                    foreach (expected_regs[i]) begin
                        expected_regs[i] = '0;
                    end
                    expected_stores.delete();
                    program_running = 1'b0;
                end

                // Track writes made through the DUT's external memory port
                XBAR_WRITE: begin
                    case (trans.get_window())
                        WIN_ISRAM: begin
                            expected_imem[trans.word_index()] = trans.data;
                            if (log_transactions) begin
                                $display($stime, " SB: External write imem[0x%03x] &lt;- 0x%08x\n",
                                         trans.word_index(), trans.data);
                            end
                        end
                        WIN_DSRAM: begin
                            expected_dmem[trans.word_index()] = trans.data;
                            if (log_transactions) begin
                                $display($stime, " SB: External write dmem[0x%03x] &lt;- 0x%08x\n",
                                         trans.word_index(), trans.data);
                            end
                        end
                        WIN_REG: begin
                            fail($sformatf(
                                "external write to the register file window at 0x%04x - that window is read only",
                                trans.addr));
                        end
                    endcase
                end

                // Compare external read data with the scoreboard's expected memory
                XBAR_READ: begin
                    logic [31:0] expected;
                    string what;

                    case (trans.get_window())
                        WIN_ISRAM: begin
                            expected = expected_imem[trans.word_index()];
                            what     = $sformatf("imem[0x%03x]", trans.word_index());
                        end
                        WIN_DSRAM: begin
                            expected = expected_dmem[trans.word_index()];
                            what     = $sformatf("dmem[0x%03x]", trans.word_index());
                        end
                        WIN_REG: begin
                            expected = expected_regs[trans.addr[6:2]];
                            what     = $sformatf("register x%0d", trans.addr[6:2]);
                        end
                        default: begin
                            expected = 'x;
                            what     = $sformatf("unmapped address 0x%04x", trans.addr);
                        end
                    endcase

                    if ((trans.get_window() == WIN_REG) &amp;&amp; !checking_regs) begin
                        $display($stime, " SB: External read %s returned 0x%08x (not checked)\n",
                                 what, trans.data);
                    end else begin
                        checks++;
                        if (trans.data === expected) begin
                            $display($stime,
                                     " SB: External read %s, Expected 0x%08x, Matches Actual 0x%08x\n",
                                     what, expected, trans.data);
                        end else begin
                            fail($sformatf("read of %s returned 0x%08x, expected 0x%08x",
                                           what, trans.data, expected));
                        end
                    end
                end

                // Run the reference model when CPU execution begins
                CPU_START: begin
                    ref_model.load_imem(expected_imem);
                    ref_model.load_dmem(expected_dmem);
                    ref_model.run(MAX_REF_INSTR);

                    foreach (ref_model.regs[i]) begin
                        expected_regs[i] = ref_model.regs[i];
                    end

                    expected_stores.delete();
                    foreach (ref_model.store_queue[i]) begin
                        expected_stores.push_back(ref_model.store_queue[i]);
                    end

                    observed_stores = 0;
                    program_running = 1'b1;

                    $display($stime, " SB: CPU_START - ref model predicts halt=%0d after %0d instr (timed_out=%0d)\n",
                             ref_model.halted, ref_model.instr_retired, ref_model.timed_out);
                end

                // Each CPU store must match the next expected store
                CPU_STORE: begin
                    int index;
                    ref_store_t expected_store;

                    index = trans.addr[9:0];
                    observed_stores++;

                    // The write genuinely happened on the DUT, so the model of
                    // memory must reflect it even if the comparison below fails.
                    expected_dmem[index] = trans.data;

                    if (expected_stores.size() == 0) begin
                        fail($sformatf(
                            "unexpected CPU store to dmem[0x%03x] = 0x%08x with no outstanding predicted store",
                            index, trans.data));
                    end else begin
                        expected_store = expected_stores.pop_front();
                        checks++;
                        if ((index == expected_store.addr) &amp;&amp; (trans.data === expected_store.data)) begin
                            $display($stime, " SB: CPU store dmem[0x%03x] &lt;= 0x%08x matches prediction\n",
                                     index, trans.data);
                        end else begin
                            fail($sformatf(
                                "CPU store #%0d dmem[0x%03x] = 0x%08x, expected dmem[0x%03x] = 0x%08x",
                                observed_stores, index, trans.data, expected_store.addr, expected_store.data));
                        end
                    end
                end

                // Each CPU load must return the current expected memory value
                CPU_LOAD: begin
                    logic [31:0] expected;
                    int index;

                    index    = trans.addr[9:0];
                    expected = expected_dmem[index];
                    checks++;

                    if (trans.data === expected) begin
                        $display($stime, " SB: CPU load dmem[0x%03x] = 0x%08x matches prediction\n",
                                 index, trans.data);
                    end else begin
                        fail($sformatf("CPU load dmem[0x%03x] returned 0x%08x, expected 0x%08x",
                                        index, trans.data, expected));
                    end
                end

                // A normal halt must finish all expected CPU activity
                CPU_HALT: begin
                    if (expected_stores.size() != 0) begin
                        fail($sformatf("CPU halted with %0d predicted store(s) never observed",
                                        expected_stores.size()));
                    end

                    foreach (expected_dmem[i]) begin
                        if (expected_dmem[i] !== ref_model.dmem[i]) begin
                            fail($sformatf("dmem[0x%03x] = 0x%08x at halt, reference model predicts 0x%08x",
                                            i, expected_dmem[i], ref_model.dmem[i]));
                        end
                    end

                    program_running = 1'b0;

                    $display($stime, " SB: CPU halted cleanly, %0d store(s) observed, %0d check(s) passed so far\n",
                             observed_stores, checks);
                end

                default: ;
            endcase
        end
    endtask: run

endclass: cpu_sb</code></pre>
</details>


<details>
<summary>Interface</summary>
<div class="code-description">
  <strong>Approach:</strong> The UVM needs a testbench view of the chip interface that supplies a clocking block that prevents testbench/RTL races. This allows the testbench to independently work with the chip interface without interference from the design running.
  <br><br>
  The system verilog for this was provided, so again functionality will be emphasized. The interface uses similar parameterization with address and data size, however it inputs a clk signal as well. There are a number of logic variables created in this interface as well, which help describe the status of the CPU, chip top ports, and observations from chip top.
  <br><br>
  Lastly, the interface has a clocking block on the rising edge of clk, which samples inputs one precision step before the rising edge and drives outputs two time units after, so the testbench never races the RTL. The reset, enable, halt, and crossbar signals are declared inout so the driver can drive them and the monitor can still sample them. Then there's a modport for the signals connected to the DUT from the DUT's point of view, so the DUT takes in reset, enable, halt, and the crossbar signals, and outputs halted, read data, and read ready.
</div>
<pre><code class="language-verilog">/*
 * Testbench view of the chip interface. It contains chip_top ports and
 * observation taps in provided wrapper/memory logic, but no signals from a
 * member-specific CPU microarchitecture. The clocking block defines when the
 * driver writes signals and when the monitor samples them.
 */
interface cpu_if #(int DataSize = 32, int AddrSize = 14) (input wire clk);

  // Chip-level control (chip_top ports)

  // Active-high reset
  logic reset = 1;

  // Pulsed high to release the CPU and let it start executing
  logic en_cpu = 1'b0;

  // Pulsed high to freeze the CPU part way through a program
  logic halt_cpu = 1'b0;

  // Asserted by the CPU when it retires an ebreak
  logic cpu_halted;

  /*
   * External "crossbar" port (chip_top ports). This is the only external path
   * to memory and architectural state, and it is serviced only while the CPU
   * is disabled:
   *   addr[13:12] == 2'b00 -&gt; instruction SRAM
   *   addr[13:12] == 2'b01 -&gt; data SRAM
   *   addr[13:12] == 2'b10 -&gt; register file (read only)
   */
  logic [AddrSize-1:0] addr = '0;
  logic [DataSize-1:0] wdata = '0;
  logic                w_en = 1'b0;
  logic                r_en = 1'b0;
  logic [DataSize-1:0] rdata;
  logic                rready;

  /*
   * Observation taps driven from chip_top. They expose CPU data-memory
   * activity without depending on the CPU's internal microarchitecture.
   */

  // chip_top.cpu_enable_q - high while the CPU owns the memories
  logic                cpu_active;

  // memory_controller -&gt; data SRAM port
  logic                dsram_en;
  logic                dsram_write_en;
  logic [9:0]          dsram_addr;
  logic [DataSize-1:0] dsram_wdata;
  logic [DataSize-1:0] dsram_rdata;

  /*
   * Clocking block sampling inputs one precision step before the rising edge
   * and driving outputs two time units afterward to avoid RTL races.
   */
  clocking cb @(posedge clk);
    default input #1step output #2;
    input  cpu_halted, rdata, rready, cpu_active,
           dsram_en, dsram_write_en, dsram_addr, dsram_wdata, dsram_rdata;
    // Declared inout so the monitor can sample
    inout  reset, en_cpu, halt_cpu,
           addr, wdata, w_en, r_en;
  endclocking

  // Signals connected to the DUT from the DUT's point of view
  modport cpu(
    input  reset, en_cpu, halt_cpu, addr, wdata, w_en, r_en,
    output cpu_halted, rdata, rready
  );

endinterface</code></pre>
</details>


<details>
<summary>Sequence Item</summary>
<div class="code-description">
  <strong>Approach:</strong> The sequence item helps by representing one randomized instruction encoded into a program word, packaged to the driver.
  <br><br>
  This class helps by constraining the opcodes to what the CPU was designed for according to the RTL. Next we prioritize weighted randomization for certain parts we want to vary in random testing, such as prioritizing the x0 register.
  <br><br>
  To complete the immediate constraint, I ensured to keep the value within the 2's complement signed bounds, which is -2048 to 2047 for the 12-bit I and S type, and -4096 to 4095 for the 13-bit B type.
  <br><br>
  For keeping the byte address within data SRAM limits, I couldn't just check imm by itself since the actual address is rs1 + imm, so I used reg_snapshot to get the value sitting in rs1 and added imm to it. That sum has to be a multiple of 4 so it's word aligned, and it has to be between 0 and (DSRAM_WORDS*4) - 4. The -4 is there because the address points to the first byte of a word, so the last legal word starts 4 bytes before the end of the SRAM, anything past that would read off the end. This way rs1 still follows the same distribution as everything else, the solver just picks an imm that works with whatever value is in it.
  <br><br>
  For the register only instructions (add, sub, sll, srl) the immediate isn't used, so it just gets set to 0. For the branch target, the offset has to be a multiple of 4 and at least 4 so it always jumps forward and can never loop back on itself, and idx + imm/4 has to stay less than prog_len so it never jumps past the end of the program and skips the ebreak. There's also a constraint so a branch can't show up in the last generated slot, since there'd be nowhere forward for it to go.
  <br><br>
  Lastly, randomly picked registers almost never hold the same value, so beq would basically never be taken. To fix that I put a dist on whether reg_snapshot[rs1] equals reg_snapshot[rs2], so it's taken about 50% of the time and not taken the other 50%, which gets both outcomes covered. After that, encode() packs the fields into the actual 32-bit instruction word based on the format for each op, and asm() turns it into readable assembly like add x1, x2, x3 for the logs and scoreboard failures.
</div>
<pre><code class="language-verilog">/*
 * One randomized instruction used to build a program. Constraints must turn
 * random fields into useful, legal stimulus and keep generated control flow
 * able to reach the ebreak appended by the sequencer.
 *
 * All cpu_seq_item transactions get converted into cpu_xbar_item transactions by
 * the sequencer.
 */
class cpu_seq_item #(int DataSize=32, int AddrSize=14);

    // Randomizable instruction fields
    rand instr_e     op;
    rand logic [4:0] rs1;
    rand logic [4:0] rs2;
    rand logic [4:0] rd;
    rand int         imm;

    // Set by the sequencer before randomize()
    int idx;        // Position of this instruction in the program
    int prog_len;   // Length used by branch constraints

    // Architectural register values when this instruction would execute.
    // The sequencer supplies this context before randomize(). rs1 is still
    // randomized; this array tells a constraint the value of the selected
    // base register without reserving or forcing an address register.
    logic [REG_COUNT-1:0][31:0] reg_snapshot;

    // Keep generated instructions within the supported instruction set
    constraint c_opcode {
        op inside {OP_ADD, OP_ADDI, OP_SUB, OP_SLL, OP_SRL, OP_LW, OP_SW, OP_BEQ};
    }

    // Weighted distributions for registers to increase likelihood of register x0 in testing
    constraint c_reg_bias {
        rd  dist { 0 :/ 5,  [1:7] :/ 70, [8:31] :/ 25 };
        rs1 dist { 0 :/ 10, [1:7] :/ 70, [8:31] :/ 20 };
        rs2 dist { 0 :/ 10, [1:7] :/ 70, [8:31] :/ 20 };
    }

    // TODO: Complete the immediate constraint
    constraint c_imm_range {
        if (op inside {OP_ADDI, OP_LW, OP_SW}){
            imm inside {[-2048:2047]}; // keeps it inside a 12-bit signed for I/S type
        }
        if (op == OP_BEQ){
            imm inside {[-4096:4095]}; // keeps it inside a 13-bit signed for B type
        }
    }

    // TODO: Keep each load/store effective byte address word-aligned and
    // inside data SRAM. Checking imm by itself is not sufficient because the
    // address also depends on the runtime value of the randomized rs1.
    // Use reg_snapshot to describe the legal relationship while preserving
    // the existing rs1 distribution; do not solve this by forcing rs1 to x0
    // or to a dedicated address register.
    constraint c_mem_align {
        if (op inside {OP_LW, OP_SW}){
            (signed'(reg_snapshot[rs1]) + imm) % 4 == 0;
            (signed'(reg_snapshot[rs1]) + imm) inside {[0:(DSRAM_WORDS*4) - 4]};
        }
    }

    // Immediate values are constrained to 0 during these register-only instructions
    constraint c_imm_unused {
        (op inside {OP_ADD, OP_SUB, OP_SLL, OP_SRL}) -&gt; imm == 0;
    }

    // TODO: Complete the branch constraint to avoid loops
    constraint c_branch_target {
        (op == OP_BEQ) -&gt; (imm % 4 == 0) &amp;&amp; (imm &gt;= 4) &amp;&amp; ((idx + imm/4 &lt; prog_len));
    }

    // Prevent a branch in the final generated slot
    constraint c_no_branch_at_end {
        (prog_len - idx &lt; 2) -&gt; op != OP_BEQ;
    }

    // TODO: Randomly-generated registers rarely compare equal. Bias the operands
    // so both branch outcomes occur often enough to close coverage.
    constraint c_branch_taken_bias {
        if (op == OP_BEQ){
            (reg_snapshot[rs1] == reg_snapshot[rs2]) dist {1 :/ 50, 0 :/ 50}; //assigns relative weights to ranges, this makes true happen 50% time, and false happen tother 50%
        }
    }

    // Constructor
    function new();
        idx = 0;
        prog_len = 1;
        reg_snapshot = '0;
    endfunction: new

    // Encode the instruction fields into an instruction-memory word
    function logic [31:0] encode();
        logic [31:0] word;
        logic [11:0] i_imm;
        logic [11:0] s_imm;
        logic [12:0] b_imm;

        i_imm = imm[11:0];
        s_imm = imm[11:0];
        b_imm = imm[12:0];
        word = '0;

        case (op)
            OP_ADD: word = {7'b0000000, rs2, rs1, 3'b000, rd, 7'b0110011};
            OP_SUB: word = {7'b0100000, rs2, rs1, 3'b000, rd, 7'b0110011};
            OP_SLL: word = {7'b0000000, rs2, rs1, 3'b001, rd, 7'b0110011};
            OP_SRL: word = {7'b0000000, rs2, rs1, 3'b101, rd, 7'b0110011};
            OP_ADDI: word = {i_imm, rs1, 3'b000, rd, 7'b0010011};
            OP_LW: word = {i_imm, rs1, 3'b010, rd, 7'b0000011};
            OP_SW: word = {s_imm[11:5], rs2, rs1, 3'b010, s_imm[4:0], 7'b0100011};
            OP_BEQ: word = {b_imm[12], b_imm[10:5], rs2, rs1, 3'b000, b_imm[4:1], b_imm[11], 7'b1100011};
            OP_EBREAK: word = EBREAK_WORD;
            default: word = '0;   // Decodes to a NOP
        endcase

        return word;
    endfunction: encode

    // Format the instruction for logs and scoreboard failures
    function string asm();
        case (op)
            OP_ADD: return $sformatf("add x%0d, x%0d, x%0d", rd, rs1, rs2);
            OP_SUB: return $sformatf("sub x%0d, x%0d, x%0d", rd, rs1, rs2);
            OP_SLL: return $sformatf("sll x%0d, x%0d, x%0d", rd, rs1, rs2);
            OP_SRL: return $sformatf("srl x%0d, x%0d, x%0d", rd, rs1, rs2);
            OP_ADDI: return $sformatf("addi x%0d, x%0d, %0d",  rd, rs1, imm);
            OP_LW: return $sformatf("lw x%0d, %0d(x%0d)",  rd, imm, rs1);
            OP_SW: return $sformatf("sw x%0d, %0d(x%0d)",  rs2, imm, rs1);
            OP_BEQ: return $sformatf("beq x%0d, x%0d, %0d",  rs1, rs2, imm);
            OP_EBREAK: return "ebreak";
            default: return "nop";
        endcase
    endfunction: asm

    function void display();
        $display($stime, " Seq: [%0d] 0x%08x  %s\n", idx, encode(), asm());
    endfunction: display

endclass: cpu_seq_item</code></pre>
</details>


<details>
<summary>Xbar Item</summary>
<div class="code-description">
  <strong>Approach:</strong> The xbar item is the transaction for the DUT's external memory port, so it's what the driver and monitor use to talk to the DUT through the crossbar. Each item has a kind, an address, data, and an is_write bit, so it can be a read or a write to the instruction SRAM, data SRAM, or register file depending on the address window.
  <br><br>
  For the constraints, the address has to be word aligned so the bottom two bits are always 0. The top two bits of the address pick the window, 00 is instruction SRAM, 01 is data SRAM, and 10 is the register file, so I limited it to those three and made sure the word index stays under ISRAM_WORDS or DSRAM_WORDS so it never points at memory that doesn't exist. The register file can only be read through this port, so if the window is 10 then is_write has to be 0.
  <br><br>
  For the data, I used a dist to give the corner case values a better chance of showing up while still leaving 70% for normal random 32-bit values. All zeros clears the data path, all ones checks for bits stuck at 0, 0xAAAAAAAA and 0x55555555 flip every bit back and forth for toggle coverage, 0x80000000 is the most negative int with only the sign bit set which is the signed overflow edge, and 0x7FFFFFFF is the largest positive value. After randomizing, post_randomize sets the kind to XBAR_WRITE or XBAR_READ based on is_write, and there's a couple helper functions to get the word index and window for the logs.
</div>
<pre><code class="language-verilog">/*
 * Transaction for the DUT's external memory port.
 * The driver and monitor use to interact with the DUT.
 */
class cpu_xbar_item #(int DataSize=32, int AddrSize=14);

    // The monitor creates CPU events while the sequencer creates external requests
    trans_kind_e kind;                 // Type of observed or requested transaction

    // Fields randomized for external memory access
    rand logic [AddrSize-1:0] addr;          // External memory address
    rand logic [DataSize-1:0] data;          // Write data or captured read data
    rand logic                is_write;      // Selects a write instead of a read

    // Keep requests aligned to whole words
    constraint c_align {
        addr[1:0] == 2'b00;
    }

    // TODO: Limit the selected address window to the memory range that actually
    // exists in that window
    constraint c_valid_window {
        addr[13:12] inside {2'b00, 2'b01, 2'b10};
        (addr[13:12] == 2'b00) -&gt; addr[11:2] &lt; ISRAM_WORDS; //instruction SRAM
        (addr[13:12] == 2'b01) -&gt; addr[11:2] &lt; DSRAM_WORDS; // DATA SRAM
    }

    // The register file can be read but not written through this port
    constraint c_reg_read_only {
        (addr[13:12] == 2'b10) -&gt; is_write == 1'b0;
    }

    // TODO: Give planned data classes useful probability without
    // eliminating ordinary 32-bit values. Explain each special class.
    constraint c_data_corners {
        data dist{
            32'h0000_0000 :/ 5, // assigning all zeros to data, resetting/clearing the data path
            32'hFFFFFFFF :/ 5, // all 1s, exercises stuck at 0 and all bits set paths
            32'hAAAA_AAAA :/ 5, // alternating 1010 to toggle coverage
            32'h5555_5555 :/ 5, // alternating 0101 to complement toggle pattern
            32'h8000_0000 :/ 5, // int32_min, sign bit alone, and signed overflow edge
            32'h7FFF_FFFF :/ 5, // int32_max, largest positive, sign bit is a 0
            [32'h0000_0001:32'hFFFF_FFFE] :/70 // random ordinary data
        };
    }

    // Constructor
    function new();
        kind = XBAR_WRITE;
        addr = '0;
        data = '0;
        is_write = 1'b0;
    endfunction: new

    function void post_randomize();
        kind = is_write ? XBAR_WRITE : XBAR_READ;
    endfunction: post_randomize

    // Word index inside the selected memory window
    function logic [9:0] word_index();
        return addr[11:2];
    endfunction: word_index

    function xbar_win_e get_window();
        return window_of(addr);
    endfunction: get_window

    function void display();
        $display($stime, " Xbar: %s %s Addr: 0x%0x, Data: 0x%08x\n",
            kind.name(), get_window().name(), addr, data);
    endfunction: display

endclass: cpu_xbar_item</code></pre>
</details>


<details>
<summary>Reference Model</summary>
<div class="code-description">
  <strong>Approach:</strong> The reference model is the golden model, basically a small instruction set simulator for the RV32I subset the DUT implements. The system verilog for this was provided as well, so again functionality will be emphasized. It runs the program one instruction at a time without taking up any simulation time, and predicts what the registers, data memory, and order of stores should look like by the end.
  <br><br>
  The model keeps its own copy of the registers, instruction memory, and data memory, and the scoreboard keeps those in step with everything it sees written into the DUT using write_imem and write_dmem. When the CPU starts, run() clears the state and keeps calling step() until it hits an ebreak, or until it goes past max_instr, which means the program is stuck in a loop so it gets flagged as timed out.
  <br><br>
  Each step() fetches the instruction at the pc, splits it into the opcode, funct3, funct7, and register fields, and builds the sign extended I, S, and B immediates. rs1 and rs2 always read as 0 if they're x0, and nothing ever gets written back to x0. Then a case on the opcode does the actual work for add, sub, sll, srl, addi, lw, sw, beq, and ebreak, and anything else just acts as a nop. The beq target also gets truncated to the 4 KB instruction memory the same way the DUT does it.
  <br><br>
  Every sw gets pushed into store_queue, so the scoreboard can pop one each time it sees the CPU write data memory and check that it happened in the right order. Since the model only cares about the final architectural state and not timing, it works no matter how many cycles the CPU takes or how it's pipelined.
</div>
<pre><code class="language-verilog">/*
 * File `cpu_ref_model.svh`
 *
 * The golden model: a small instruction set simulator for the
 * RV32I that the DUT implements. It executes a program one
 * instruction at a time without taking up simulation time
 *
 * Predicts:
 *   The architectural register state the CPU should end up with,
 *   The data memory contents the CPU should end up with, and
 *   The exact sequence of stores the CPU should perform.
 *
 * The scoreboard instantiates a ref_model and compares the DUT against it.
 * Because the model is architectural, it works no matter how many
 * cycles a member's CPU takes or how it is pipelined - the only thing
 * it assumes is that stores reach memory in program order.
 *
 * This file is PROVIDED. You do not need to modify it.
 */
class cpu_ref_model;

    logic [31:0] regs [REG_COUNT];
    logic [31:0] imem [ISRAM_WORDS];
    logic [31:0] dmem [DSRAM_WORDS];

    logic [31:0] pc;
    bit halted;                   // The model reached ebreak
    bit timed_out;                // The instruction bound ended before ebreak
    int instr_retired;            // Number of instructions executed so far

    // Every store the program performs, in order. The scoreboard pops
    // one of these each time it sees the CPU write data memory.
    ref_store_t store_queue [$];

    // Set to 1 to print every retired instruction (+REF_TRACE plusarg)
    bit trace;    // Optional per-instruction logging switch

    // Constructor
    function new();
        trace = 1'b0;
        clear_state();
        foreach (imem[i]) begin
            imem[i] = EBREAK_WORD;
        end
        foreach (dmem[i]) begin
            dmem[i] = '0;
        end
    endfunction: new

    // Memory image maintenance: the scoreboard keeps these in step
    // with everything it sees written into the DUT
    function void write_imem(input logic [9:0] index, input logic [31:0] value);
        imem[index] = value;
    endfunction: write_imem

    function void write_dmem(input logic [9:0] index, input logic [31:0] value);
        dmem[index] = value;
    endfunction: write_dmem

    function void load_dmem(const ref logic [31:0] image [DSRAM_WORDS]);
        foreach (dmem[i]) begin
            dmem[i] = image[i];
        end
    endfunction: load_dmem

    function void load_imem(const ref logic [31:0] image [ISRAM_WORDS]);
        foreach (imem[i]) begin
            imem[i] = image[i];
        end
    endfunction: load_imem

    // Reset architectural registers, program counter, and trace queues
    function void clear_state();
        foreach (regs[i]) begin
            regs[i] = '0;
        end
        pc            = '0;
        halted        = 1'b0;
        timed_out     = 1'b0;
        instr_retired = 0;
        store_queue.delete();
    endfunction: clear_state

    // Execute from reset until the program halts on ebreak, or until
    // max_instr instructions have retired (indicating an infinite loop)
    function void run(input int max_instr);
        clear_state();
        while (!halted &amp;&amp; instr_retired &lt; max_instr) begin
            step();
        end
        if (!halted) begin
            timed_out = 1'b1;
            $error($stime, " Ref: reference model did not halt after %0d instructions\n", max_instr);
        end
    endfunction: run

    // Execute exactly one instruction from instruction memory
    function void step();
        logic [31:0] instr;
        logic [31:0] next_pc;
        logic [6:0]  opcode;
        logic [2:0]  funct3;
        logic [6:0]  funct7;
        logic [4:0]  rs1;
        logic [4:0]  rs2;
        logic [4:0]  rd;
        logic [31:0] rs1_val;
        logic [31:0] rs2_val;
        logic [31:0] imm_i;
        logic [31:0] imm_s;
        logic [31:0] imm_b;
        logic [31:0] byte_addr;
        logic [9:0]  word_addr;
        logic [31:0] result;
        bit          write_rd;
        bit          branch_taken;
        string       text;

        instr   = imem[pc[11:2]];
        next_pc = pc + 32'd4;

        opcode  = instr[6:0];
        funct3  = instr[14:12];
        funct7  = instr[31:25];
        rs1     = instr[19:15];
        rs2     = instr[24:20];
        rd      = instr[11:7];

        rs1_val = (rs1 == 5'd0) ? 32'd0 : regs[rs1];
        rs2_val = (rs2 == 5'd0) ? 32'd0 : regs[rs2];

        imm_i   = {{20{instr[31]}}, instr[31:20]};
        imm_s   = {{20{instr[31]}}, instr[31:25], instr[11:7]};
        imm_b   = {{20{instr[31]}}, instr[7], instr[30:25], instr[11:8], 1'b0};

        result       = '0;
        write_rd     = 1'b0;
        branch_taken = 1'b0;
        text         = "nop";

        case (opcode)
            // R-type: add / sub / sll / srl
            7'b0110011: begin
                case ({funct7, funct3})
                    {7'b0000000, 3'b000}: begin
                        result   = rs1_val + rs2_val;
                        write_rd = 1'b1;
                        text     = $sformatf("add  x%0d, x%0d, x%0d", rd, rs1, rs2);
                    end
                    {7'b0100000, 3'b000}: begin
                        result   = rs1_val - rs2_val;
                        write_rd = 1'b1;
                        text     = $sformatf("sub  x%0d, x%0d, x%0d", rd, rs1, rs2);
                    end
                    // The shift amount is the low 5 bits of rs2, per the ISA:
                    // "SLL, SRL and SRA perform shifts on the value in register
                    // rs1 by the shift amount held in the lower 5 bits of rs2"
                    {7'b0000000, 3'b001}: begin
                        result   = rs1_val &lt;&lt; rs2_val[4:0];
                        write_rd = 1'b1;
                        text     = $sformatf("sll  x%0d, x%0d, x%0d", rd, rs1, rs2);
                    end
                    {7'b0000000, 3'b101}: begin
                        result   = rs1_val &gt;&gt; rs2_val[4:0];
                        write_rd = 1'b1;
                        text     = $sformatf("srl  x%0d, x%0d, x%0d", rd, rs1, rs2);
                    end
                    default: ; // not implemented by this DUT: behaves as a nop
                endcase
            end

            // I-type: addi
            7'b0010011: begin
                if (funct3 == 3'b000) begin
                    result   = rs1_val + imm_i;
                    write_rd = 1'b1;
                    text     = $sformatf("addi x%0d, x%0d, %0d", rd, rs1, $signed(imm_i));
                end
            end

            // Load word
            7'b0000011: begin
                if (funct3 == 3'b010) begin
                    byte_addr = rs1_val + imm_i;
                    word_addr = byte_addr[11:2];
                    result    = dmem[word_addr];
                    write_rd  = 1'b1;
                    text      = $sformatf("lw   x%0d, %0d(x%0d)  [dmem[0x%0x] = 0x%08x]",
                                          rd, $signed(imm_i), rs1, word_addr, result);
                end
            end

            // Store word
            7'b0100011: begin
                if (funct3 == 3'b010) begin
                    ref_store_t st;

                    byte_addr        = rs1_val + imm_s;
                    word_addr        = byte_addr[11:2];
                    dmem[word_addr]  = rs2_val;
                    st.addr          = word_addr;
                    st.data          = rs2_val;
                    store_queue.push_back(st);
                    text = $sformatf("sw   x%0d, %0d(x%0d)  [dmem[0x%0x] &lt;= 0x%08x]",
                                     rs2, $signed(imm_s), rs1, word_addr, rs2_val);
                end
            end

            // Branch if equal:
            // The DUT truncates the branch target to the 4 KB instruction
            // memory (branch_trgt is alu_out[11:2]), so the model does the
            // same thing
            7'b1100011: begin
                if (funct3 == 3'b000) begin
                    branch_taken = (rs1_val == rs2_val);
                    if (branch_taken) begin
                        next_pc = (pc + imm_b) &amp; 32'h0000_0FFC;
                    end
                    text = $sformatf("beq  x%0d, x%0d, %0d  [%s]",
                                     rs1, rs2, $signed(imm_b),
                                     (rs1_val == rs2_val) ? "taken" : "not taken");
                end
            end

            // ebreak - stop the CPU
            7'b1110011: begin
                if (funct3 == 3'b000) begin
                    halted = 1'b1;
                    if (trace) begin
                        $display($stime, " Ref: pc 0x%03x  ebreak (halt after %0d instructions)\n",
                                 pc[11:0], instr_retired);
                    end
                    return;
                end
            end

            default: ; // anything else decodes to a nop
        endcase

        if (write_rd &amp;&amp; (rd != 5'd0)) begin
            regs[rd] = result;
        end

        if (trace) begin
            $display($stime, " Ref: pc 0x%03x  %-44s %s\n", pc[11:0], text,
                     (write_rd &amp;&amp; rd != 5'd0) ? $sformatf("x%0d &lt;= 0x%08x", rd, result) : "");
        end

        pc            = next_pc;
        instr_retired = instr_retired + 1;
    endfunction: step

endclass: cpu_ref_model</code></pre>
</details>


<details>
<summary>Testbench Package</summary>
<div class="code-description">
  <strong>Approach:</strong> The testbench package is the shared file everything in the testbench pulls from. It holds the memory map constants, the transaction and reference model types, a couple helper functions, and the includes for all the testbench classes. It purposely doesn't import cpu_pkg, so the testbench stays independent from how the CPU is built on the inside.
  <br><br>
  The parameters set the data width to 32, the crossbar address to 14 bits, 1024 words for both SRAMs, and 32 registers. The external port uses addr[13:12] to pick a 4 KiB window, so the instruction SRAM starts at 0x0000, data SRAM at 0x1000, and the register file at 0x2000, which is read only. It also has the ebreak encoding used to end every test program, and MAX_REF_INSTR, which is the bound the reference model uses to catch programs that never finish.
  <br><br>
  For the types, instr_e lists the supported instructions with OP_NOP covering anything unsupported, xbar_win_e lists the memory windows, and trans_kind_e lists everything the monitor can observe, like crossbar reads and writes, CPU loads and stores, start, halt, and reset. ref_store_t is the struct the reference model uses for each store it expects.
  <br><br>
  Lastly, word_addr converts a word index into a byte address, window_of tells which window an address falls in, and asm_instr builds one instruction word through cpu_seq_item. That way the directed and random tests share the same encoder, and the directed tests read pretty much like assembly.
</div>
<pre><code class="language-verilog">/*
 * Shared testbench package: memory-map constants, transaction/reference
 * types, instruction helpers, and class includes. It deliberately does not
 * import cpu_pkg, keeping the testbench independent of a member's internal CPU
 * implementation.
 */
package cpu_tb_pkg;

    // Chip parameters and memory map. The byte-addressed external port uses
    // addr[13:12] to select 4 KiB windows
    parameter int DATA_W      = 32;
    parameter int XBAR_AW     = 14;
    parameter int ISRAM_WORDS = 1024;
    parameter int DSRAM_WORDS = 1024;
    parameter int REG_COUNT   = 32;

    parameter logic [XBAR_AW-1:0] ISRAM_BASE = 14'h0000; // instruction SRAM
    parameter logic [XBAR_AW-1:0] DSRAM_BASE = 14'h1000; // data SRAM
    parameter logic [XBAR_AW-1:0] REG_BASE   = 14'h2000; // register file, read only

    // ebreak encoding used to terminate test programs
    parameter logic [31:0] EBREAK_WORD = 32'h0010_0073;

    // Reference-model bound for detecting nonterminating programs
    parameter int MAX_REF_INSTR = 100000;

    // Transaction and reference-model types

    // Supported instructions. OP_NOP represents unsupported encodings, which
    // both the DUT specification and reference model treat as no-ops
    typedef enum {
        OP_NOP,
        OP_ADD,
        OP_ADDI,
        OP_SUB,
        OP_SLL,
        OP_SRL,
        OP_LW,
        OP_SW,
        OP_BEQ,
        OP_EBREAK
    } instr_e;

    // External-port windows; WIN_NONE represents addr[13:12] == 2'b11
    typedef enum {
        WIN_ISRAM,
        WIN_DSRAM,
        WIN_REG,
        WIN_NONE
    } xbar_win_e;

    // What the monitor observed
    typedef enum {
        XBAR_WRITE,   // the testbench wrote through the external port
        XBAR_READ,    // the testbench read through the external port
        CPU_LOAD,     // the CPU read data memory
        CPU_STORE,    // the CPU wrote data memory
        CPU_START,    // the CPU was released
        CPU_HALT,     // cpu_halted_o went high
        DUT_RESET     // reset was asserted
    } trans_kind_e;

    // One store the reference model expects the CPU to perform
    typedef struct {
        logic [9:0]  addr;
        logic [31:0] data;
    } ref_store_t;

    // Shared address, decode, immediate, and assembly helpers

    // Convert a word index into a byte-addressed, word-aligned port address
    function automatic logic [XBAR_AW-1:0] word_addr(
            input logic [XBAR_AW-1:0] base, input int index);
        return base + (index &lt;&lt; 2);
    endfunction: word_addr

    // Which window an external address falls in
    function automatic xbar_win_e window_of(input logic [XBAR_AW-1:0] addr);
        case (addr[13:12])
            2'b00: return WIN_ISRAM;
            2'b01: return WIN_DSRAM;
            2'b10: return WIN_REG;
            default: return WIN_NONE;
        endcase
    endfunction: window_of

    // Testbench components
    `include "cpu_seq_item.svh"
    `include "cpu_xbar_item.svh"
    `include "cpu_ref_model.svh"
    `include "cpu_sequencer.svh"
    `include "cpu_driver.svh"
    `include "cpu_monitor.svh"
    `include "cpu_sb.svh"

    // Build one instruction word through cpu_seq_item so directed
    // and random tests share one encoder. Named arguments read like assembly:
    //   asm_instr(.op(OP_ADDI), .rd(1), .rs1(0), .imm(-5))
    function automatic logic [31:0] asm_instr(input instr_e op, input int rd=0,
            input int rs1=0, input int rs2=0, input int imm=0);
        cpu_seq_item #(DATA_W, XBAR_AW) item;

        item = new();
        item.op = op;
        item.rd = rd[4:0];
        item.rs1 = rs1[4:0];
        item.rs2 = rs2[4:0];
        item.imm = imm;
        return item.encode();
    endfunction: asm_instr

endpackage: cpu_tb_pkg</code></pre>
</details>


<details>
<summary>Testbench Top</summary>
<div class="code-description">
  <strong>Approach:</strong> The testbench top is where everything comes together. It makes the clock, instantiates the interface and chip_top as the DUT, and connects the DUT ports through the interface's cpu modport. Since the UVM classes can't directly access signals inside the DUT, the data SRAM signals and the cpu enable get assigned onto the interface so the monitor can watch them.
  <br><br>
  There are a few helper tasks to keep the tests short. init_memories fills the whole instruction SRAM with ebreak and the data SRAM with random values through the external port, readback queues reads of the register file or memory so the scoreboard can check them, and preload_dmem writes known values into data memory before a test. run_directed resets the CPU, loads the program, runs it, and then reads back the registers and data memory, or skips the readback if the CPU timed out.
  <br><br>
  In the initial block, the monitor, scoreboard, sequencer, and driver get built, and the monitor, scoreboard, and driver all run in parallel with a fork. Then it runs two smoke tests, one for a program that just halts and one for halting the CPU from outside, then all the directed tests from the test plan plus the reproducers from the bug hunt. After that is the constrained random part, where each iteration resets the CPU, reinitializes memory, generates a random program from 1 to 30 instructions, runs it, and reads back the registers and the first 32 words of data memory.
  <br><br>
  At the end it adds up the scoreboard mismatches, driver timeouts, monitor errors, and assertion failures, and prints TEST PASSED or TEST FAILED. There's also a global timeout so a broken DUT or testbench can't run forever, and the waveform dump for SimVision. The two assertions from the test plan, NO_WRITEBACK_DURING_STALL and X0_NEVER_WRITTEN, are at the bottom, and they're commented out right now since they were taken out for the bug hunt.
</div>
<pre><code class="language-verilog">/*
 * Top-level testbench
 */
module cpu_tb_top;

    import cpu_tb_pkg::*;

    parameter int DataSize = DATA_W;
    parameter int AddrSize = XBAR_AW;

    string requested_seed = "default";

    int assertion_errors = 0;

    logic clk = 0;
    always #5 clk = ~clk;

    // IF instantiation
    cpu_if #(.DataSize(DataSize), .AddrSize(AddrSize)) cpu_if(.clk(clk));

    // DUT instantiation
    chip_top dut (
        .clk_i(clk),
        .rst_i(cpu_if.cpu.reset),
        .en_cpu_i(cpu_if.cpu.en_cpu),
        .halt_cpu_i(cpu_if.cpu.halt_cpu),
        .cpu_halted_o(cpu_if.cpu.cpu_halted),
        .addr_i(cpu_if.cpu.addr),
        .wdata_i(cpu_if.cpu.wdata),
        .w_en_i(cpu_if.cpu.w_en),
        .r_en_i(cpu_if.cpu.r_en),
        .rdata_o(cpu_if.cpu.rdata),
        .rready_o(cpu_if.cpu.rready)
    );

    // Observation signals from the DUT memory path
    assign cpu_if.cpu_active     = dut.cpu_enable_q; //dut signals themselves can't directly be accessed with the UVM modules
    assign cpu_if.dsram_en       = dut.dsram_en;
    assign cpu_if.dsram_write_en = dut.dsram_write_en;
    assign cpu_if.dsram_addr     = dut.dsram_addr;
    assign cpu_if.dsram_wdata    = dut.dsram_wdata;
    assign cpu_if.dsram_rdata    = dut.dsram_rdata;

    cpu_tb_pkg::cpu_sequencer #(.DataSize(DataSize), .AddrSize(AddrSize)) seqr;
    cpu_tb_pkg::cpu_driver #(.DataSize(DataSize), .AddrSize(AddrSize))    drv;
    cpu_tb_pkg::cpu_monitor #(.DataSize(DataSize), .AddrSize(AddrSize))   mon;
    cpu_tb_pkg::cpu_sb #(.DataSize(DataSize), .AddrSize(AddrSize))        sb;

    // Record failed assertion
    function void assertion_fail(input string message);
        assertion_errors++;
        $error($stime, " ASSERT: %s\n", message);
    endfunction: assertion_fail

    // Initialize both memories through the DUT's external memory port
    task automatic init_memories();
        $display($stime, " TB: Initializing instruction and data memories\n");
        mon.log_transactions = 1'b0;
        sb.log_transactions = 1'b0;
        for (int i = 0; i &lt; ISRAM_WORDS; i++) begin
            seqr.send_write_trans(word_addr(ISRAM_BASE, i), EBREAK_WORD);
        end
        for (int i = 0; i &lt; DSRAM_WORDS; i++) begin
            seqr.send_write_trans(word_addr(DSRAM_BASE, i), $urandom());
        end
        seqr.wait_for_empty();
        repeat (2) @(cpu_if.cb);
        mon.log_transactions = 1'b1;
        sb.log_transactions = 1'b1;
        $display($stime, " TB: Memory initialization complete\n");
    endtask: init_memories

    // Queue external reads on a memory window
    task automatic readback(input int window, input int num_words, input int start_word=0);
        logic [AddrSize-1:0] base;

        case (window)
            0: base = ISRAM_BASE;
            1: base = DSRAM_BASE;
            2: base = REG_BASE;
            default: base = REG_BASE;
        endcase

        for (int i = 0; i &lt; num_words; i++) begin
            seqr.send_read_trans(word_addr(base, start_word + i));
        end
        seqr.wait_for_empty();
        repeat (4) @(cpu_if.cb);
    endtask: readback

    task automatic preload_dmem(input logic [31:0] values [$], input int start_word=0);
        foreach (values[i]) begin
            seqr.send_write_trans(word_addr(DSRAM_BASE, start_word + i), values[i]);
        end
        seqr.wait_for_empty();
        repeat (2) @(cpu_if.cb);
    endtask: preload_dmem

    // Run a directed test
    task automatic run_directed(input string name, const ref logic [31:0] program_words [$],
            input int max_cycles=2000, input int dmem_words=16);
        $display("");
        $display("=================================================================");
        $display(" TEST: %s", name);
        $display("=================================================================");
        sb.set_test(name);

        drv.reset_task();
        seqr.load_program(program_words);
        seqr.wait_for_empty();
        repeat (2) @(cpu_if.cb);
        drv.run_program(max_cycles);

        if (drv.last_run_completed) begin
            readback(2, REG_COUNT);
            readback(1, dmem_words);
        end else begin
            $display($stime, " TB: Skipping %s readback after CPU timeout\n", name);
            drv.reset_task();
        end
    endtask: run_directed

    // Basic smoke test for loading, running, and observing a program that halts
    task automatic run_smoke_test();
        logic [31:0] smoke_prog [$];
        smoke_prog = '{ EBREAK_WORD };
        run_directed("smoke_ebreak", smoke_prog, 100, 1);
    endtask: run_smoke_test

    // Smoke test for stopping the CPU from outside the program
    // Readback is skipped because the CPU stops before the program completes
    task automatic run_external_halt_smoke();
        logic [31:0] long_prog [$];

        for (int i = 0; i &lt; 32; i++) begin
            long_prog.push_back(asm_instr(.op(OP_ADDI), .rd(1), .rs1(1), .imm(1)));
        end
        long_prog.push_back(EBREAK_WORD);

        $display("");
        $display("=================================================================");
        $display(" TEST: smoke_external_halt");
        $display("=================================================================");
        sb.set_test("smoke_external_halt");

        drv.reset_task();
        seqr.load_program(long_prog);
        seqr.wait_for_empty();
        repeat (2) @(cpu_if.cb);
        drv.start_cpu();
        repeat (12) @(cpu_if.cb);
        drv.halt_cpu_now();
        drv.reset_task();
    endtask: run_external_halt_smoke



    // TEST PROGRAM
    logic [31:0] prog [$];
    logic [31:0] data [$];

    int NUM_RANDOM_PROGRAMS = 20;
    int NUM_RANDOM_XBAR = 300;

    initial begin
        int total_errors;

        mon = new(cpu_if);
        sb = new(mon.mon_box);
        seqr = new();
        drv = new(cpu_if, seqr.xbar_box);

        void'($value$plusargs("NUM_RANDOM_PROGRAMS=%d", NUM_RANDOM_PROGRAMS));
        void'($value$plusargs("NUM_RANDOM_XBAR=%d", NUM_RANDOM_XBAR));
        if ($test$plusargs("REF_TRACE")) begin
            sb.ref_model.trace = 1'b1;
        end

        fork //this runs everything in parallel
            mon.run();
            sb.run();
            drv.run();
        join_none

        drv.reset_task();
        init_memories();

        run_smoke_test();
        run_external_halt_smoke();


        // DIRECTED TESTS
        drv.reset_task();
        init_memories();

        // TODO: Add directed test cases from the test plan
        // Use the existing helpers

        // Example Test: addi with a positive immediate
        prog = '{
            asm_instr(.op(OP_ADDI), .rd(1), .rs1(0), .imm(5)),
            asm_instr(.op(OP_ADDI), .rd(2), .rs1(1), .imm(100)),
            EBREAK_WORD
        };
        run_directed("addi_positive", prog);

                // 1.1 - addi_basic
        prog = '{
            asm_instr(.op(OP_ADDI), .rd(1), .rs1(0), .imm(5)),
            asm_instr(.op(OP_ADDI), .rd(2), .rs1(1), .imm(-2)),
            EBREAK_WORD
        };
        run_directed("addi_basic", prog);

        // 1.2 - add_sub_basic
        prog = '{
            asm_instr(.op(OP_ADDI), .rd(1), .rs1(0), .imm(5)),
            asm_instr(.op(OP_ADDI), .rd(2), .rs1(0), .imm(3)),
            asm_instr(.op(OP_ADD),  .rd(3), .rs1(1), .rs2(2)),
            asm_instr(.op(OP_SUB),  .rd(4), .rs1(1), .rs2(2)),
            EBREAK_WORD
        };
        run_directed("add_sub_basic", prog);

        // 1.3 - sll_srl_full
        prog = '{
            asm_instr(.op(OP_ADDI), .rd(1),  .rs1(0),  .imm(1)),     // x1  = 1
            asm_instr(.op(OP_ADDI), .rd(2),  .rs1(0),  .imm(4)),     // x2  = 4
            asm_instr(.op(OP_ADDI), .rd(3),  .rs1(0),  .imm(256)),   // x3  = 0x100
            asm_instr(.op(OP_SLL),  .rd(4),  .rs1(1),  .rs2(2)),     // x4  = 1 &lt;&lt; 4       = 0x10
            asm_instr(.op(OP_SRL),  .rd(5),  .rs1(3),  .rs2(2)),     // x5  = 0x100 &gt;&gt; 4   = 0x10
            // shift by 0
            asm_instr(.op(OP_SLL),  .rd(6),  .rs1(1),  .rs2(0)),     // x6  = 1 &lt;&lt; 0       = 1
            // shift by 31 (max legal amount)
            asm_instr(.op(OP_ADDI), .rd(7),  .rs1(0),  .imm(31)),    // x7  = 31
            asm_instr(.op(OP_SLL),  .rd(8),  .rs1(1),  .rs2(7)),     // x8  = 1 &lt;&lt; 31      = 0x80000000
            asm_instr(.op(OP_SRL),  .rd(9),  .rs1(8),  .rs2(7)),     // x9  = 0x80000000 &gt;&gt; 31 = 1 (MSB set, zero fill)
            // shift by 32 -&gt; only rs2[4:0] used -&gt; amount 0
            asm_instr(.op(OP_ADDI), .rd(10), .rs1(0),  .imm(32)),    // x10 = 32
            asm_instr(.op(OP_SLL),  .rd(11), .rs1(1),  .rs2(10)),    // x11 = 1 &lt;&lt; (32&amp;31=0)  = 1
            asm_instr(.op(OP_SRL),  .rd(12), .rs1(8),  .rs2(10)),    // x12 = 0x80000000 &gt;&gt; 0 = 0x80000000
            // shift by 33 -&gt; amount 1
            asm_instr(.op(OP_ADDI), .rd(13), .rs1(0),  .imm(33)),    // x13 = 33
            asm_instr(.op(OP_SLL),  .rd(14), .rs1(1),  .rs2(13)),    // x14 = 1 &lt;&lt; (33&amp;31=1)  = 2
            asm_instr(.op(OP_SRL),  .rd(15), .rs1(8),  .rs2(13)),    // x15 = 0x80000000 &gt;&gt; 1 = 0x40000000
            // srl with MSB set: must be logical (zero fill), not arithmetic
            asm_instr(.op(OP_SRL),  .rd(16), .rs1(8),  .rs2(2)),     // x16 = 0x80000000 &gt;&gt; 4 = 0x08000000
            asm_instr(.op(OP_ADDI), .rd(17), .rs1(0),  .imm(-1)),    // x17 = 0xFFFFFFFF
            asm_instr(.op(OP_SRL),  .rd(18), .rs1(17), .rs2(2)),     // x18 = 0xFFFFFFFF &gt;&gt; 4 = 0x0FFFFFFF
            asm_instr(.op(OP_SRL),  .rd(19), .rs1(17), .rs2(0)),     // x19 = 0xFFFFFFFF &gt;&gt; 0 = 0xFFFFFFFF
            asm_instr(.op(OP_SLL),  .rd(20), .rs1(17), .rs2(7)),     // x20 = 0xFFFFFFFF &lt;&lt; 31 = 0x80000000
            EBREAK_WORD
        };

        run_directed("sll_srl_full", prog);

        // 1.4 - lw_sw_roundtrip
        prog = '{
            asm_instr(.op(OP_ADDI), .rd(1), .rs1(0), .imm(100)),
            asm_instr(.op(OP_SW),   .rs1(0), .rs2(1), .imm(0)),
            asm_instr(.op(OP_LW),   .rd(2), .rs1(0), .imm(0)),
            EBREAK_WORD
        };
        run_directed("lw_sw_both", prog);

        // 1.5 - back_to_back_loads
        data = '{ 32'hCAFEF00D, 32'h000000AA };
        drv.reset_task();
        init_memories();
        preload_dmem(data, 0);
        prog = '{
            asm_instr(.op(OP_LW), .rd(1), .rs1(0), .imm(0)),
            asm_instr(.op(OP_LW), .rd(2), .rs1(0), .imm(4)),
            EBREAK_WORD
        };
        run_directed("back_to_back_loads", prog);

        // 1.6 - beq_taken
        prog = '{
            asm_instr(.op(OP_ADDI), .rd(1), .rs1(0), .imm(7)),
            asm_instr(.op(OP_BEQ),  .rs1(1), .rs2(0), .imm(8)),
            asm_instr(.op(OP_ADDI), .rd(2), .rs1(0), .imm(99)),
            asm_instr(.op(OP_ADDI), .rd(5), .rs1(0), .imm(1)),
            asm_instr(.op(OP_BEQ),  .rs1(5), .rs2(5), .imm(8)),
            asm_instr(.op(OP_ADDI), .rd(3), .rs1(0), .imm(55)),
            asm_instr(.op(OP_ADDI), .rd(4), .rs1(0), .imm(1)),
            EBREAK_WORD
        };
        run_directed("beq_taken", prog);

        // 1.7 - beq_not_taken
        prog = '{
            asm_instr(.op(OP_ADDI), .rd(1), .rs1(0), .imm(5)),
            asm_instr(.op(OP_ADDI), .rd(2), .rs1(0), .imm(9)),
            asm_instr(.op(OP_BEQ),  .rs1(1), .rs2(2), .imm(8)),
            asm_instr(.op(OP_ADDI), .rd(3), .rs1(0), .imm(42)),
            EBREAK_WORD
        };
        run_directed("beq_not_taken", prog);

        // 1.8 - rs0_write_protect
        prog = '{
            asm_instr(.op(OP_ADDI), .rd(0), .rs1(0), .imm(123)),
            asm_instr(.op(OP_ADDI), .rd(1), .rs1(0), .imm(5)),
            asm_instr(.op(OP_ADD),  .rd(0), .rs1(1), .rs2(1)),
            EBREAK_WORD
        };
        run_directed("x0_write_protect", prog);

        // 1.9 - ebreak_halt
        prog = '{
            asm_instr(.op(OP_ADDI), .rd(1), .rs1(0), .imm(1)),
            EBREAK_WORD
        };
        run_directed("ebreak_halt", prog);

        // 1.10 - store_then_immediate_load
        prog = '{
            asm_instr(.op(OP_ADDI), .rd(1), .rs1(0), .imm(32)),   // x1 = base address
            asm_instr(.op(OP_ADDI), .rd(2), .rs1(0), .imm(777)),  // x2 = value to store
            asm_instr(.op(OP_SW),   .rs1(1), .rs2(2), .imm(12)),  // dmem[(32+12)/4] = dmem[0x00b] &lt;- 777
            asm_instr(.op(OP_ADDI), .rd(3), .rs1(0), .imm(55)),   // filler, unrelated register
            asm_instr(.op(OP_LW),   .rd(4), .rs1(1), .imm(12)),   // x4 &lt;- dmem[0x00b], same base+offset
            EBREAK_WORD
        };
        run_directed("indexed_store_load", prog);

        //1.11 - beq_backwards
        prog = '{
            asm_instr(.op(OP_ADDI), .rd(1), .rs1(0), .imm(3)),    // idx0: x1 = 3 (counter)
            asm_instr(.op(OP_ADDI), .rd(2), .rs1(0), .imm(1)),    // idx1: x2 = 1 (decrement step)
            asm_instr(.op(OP_SUB),  .rd(1), .rs1(1), .rs2(2)),    // idx2: loop top: x1 -= x2
            asm_instr(.op(OP_BEQ),  .rs1(1), .rs2(0), .imm(8)),   // idx3: if x1==0, forward to idx5 (exit)
            asm_instr(.op(OP_BEQ),  .rs1(0), .rs2(0), .imm(-8)),  // idx4: unconditional, backward to idx2
            asm_instr(.op(OP_ADDI), .rd(3), .rs1(0), .imm(99)),   // idx5: only reached after the loop exits
            EBREAK_WORD
        };
        run_directed("beq_backward_loop", prog);

        //         // TEMPORARY: prove NO_WRITEBACK_DURING_STALL can fire
        // $display(" TEST: assert_check_stall");
        // drv.reset_task();
        // repeat (2) @(posedge clk);
        // force dut.cpu.stall_core    = 1'b1;
        // force dut.cpu.rd_write_en_i = 1'b1;
        // repeat (2) @(posedge clk);
        // release dut.cpu.stall_core;
        // release dut.cpu.rd_write_en_i;

        // // TEMPORARY: prove X0_NEVER_WRITTEN can fire
        // $display(" TEST: assert_check_x0");
        // drv.reset_task();
        // repeat (2) @(posedge clk);
        // force dut.cpu.reg_crossbar_o[0] = 32'hDEADBEEF;
        // repeat (2) @(posedge clk);
        // release dut.cpu.reg_crossbar_o[0];









        prog = '{
            asm_instr(.op(OP_ADDI), .rd(1), .rs1(0), .imm(5)),    // idx0: x1 = 5
            asm_instr(.op(OP_SW),   .rs1(0), .rs2(1), .imm(0)),   // idx1: dmem[0x000] &lt;- 5
            asm_instr(.op(OP_ADDI), .rd(0), .rs1(0), .imm(0)),    // idx2: nop (keep sw away from lw)
            asm_instr(.op(OP_LW),   .rd(3), .rs1(0), .imm(0)),    // idx3: x3 &lt;- 5  (stale x3 = 0)
            asm_instr(.op(OP_BEQ),  .rs1(3), .rs2(0), .imm(8)),   // idx4: 5 != 0 -&gt; NOT taken
            asm_instr(.op(OP_ADDI), .rd(10), .rs1(0), .imm(1)),   // idx5: fall-through marker
            asm_instr(.op(OP_ADDI), .rd(11), .rs1(0), .imm(1)),   // idx6: branch target
            EBREAK_WORD
        };
        run_directed("bug_hunt_fail_1_rs1", prog);

        //2.2 - bug_hunt_fal_2: load reg with negative imm, then load with value, causing clipping to not correctly overlap.

        prog = '{
        asm_instr(.op(OP_ADDI), .rd(5), .rs1(0), .imm(-41)),   // x5 = 0xFFFFFFD7
        asm_instr(.op(OP_LW),   .rd(7), .rs1(5), .imm(1853)),  // should read dmem[0x1c5]
        EBREAK_WORD
        };
        run_directed("bug_hunt_fail_2", prog);


        prog = '{
            asm_instr(.op(OP_SLL),  .rd(4),  .rs1(8),  .rs2(4)),
            asm_instr(.op(OP_ADDI), .rd(1),  .rs1(3),  .imm(-663)),
            asm_instr(.op(OP_SW),   .rs1(25), .rs2(1), .imm(880)),
            asm_instr(.op(OP_LW),   .rd(2),  .rs1(29), .imm(432)),
            asm_instr(.op(OP_ADDI), .rd(1),  .rs1(2),  .imm(1795)),
            EBREAK_WORD
        };
        run_directed("bug3_hunt_fail_3", prog);








        // CONSTRAINED-RANDOM TESTS
        // TODO: Add constrained-randomized testing for cpu_seq_item and cpu_xbar_item
        // For every random CPU program:
        //   1. print an iteration label so the seed and failure are reproducible,
        //   2. reset the CPU and call init_memories() before gen_program(),
        //   3. wait for program writes, run with the supplied bounded helper,
        //   4. queue the register and relevant memory reads needed by the scoreboard.
        // Keep randomized external-port traffic in a phase where the CPU is stopped.
        // The README explains why memory must be reinitialized every iteration.
        for (int iter = 0; iter &lt; NUM_RANDOM_PROGRAMS; iter++) begin
            int prog_len;

            $display("");
            $display("=================================================================");
            $display(" RANDOM TEST: iteration %0d, SVSEED controlled by -svseed", iter);
            $display("=================================================================");
            sb.set_test($sformatf("random_prog_%0d", iter));

            drv.reset_task();
            init_memories();

            prog_len = $urandom_range(1, 30);
            seqr.gen_program(prog_len);
            seqr.wait_for_empty();
            repeat (2) @(cpu_if.cb);

            drv.run_program();

            if (drv.last_run_completed) begin
                readback(2, REG_COUNT);
                readback(1, 32);
            end else begin
                $display($stime, " TB: Skipping random iteration %0d readback after CPU timeout\n", iter);
                drv.reset_task();
            end
        end


        // TEST FINISH
        repeat (20) @(cpu_if.cb);
        total_errors = sb.errors + drv.timeouts + mon.errors + assertion_errors;
        if (sb.checks == 0) begin
            $error("Testbench performed zero checks; no results were verified");
        end

        $display("=================================================================");
        $display("  Scoreboard mismatches : %0d", sb.errors);
        $display("  Driver timeouts       : %0d", drv.timeouts);
        $display("  Monitor protocol errs : %0d", mon.errors);
        $display("  Assertion failures    : %0d", assertion_errors);
        $display("=================================================================");
        $display();

        if (total_errors == 0) begin
            $display("=================================================================");
            $display(" TEST PASSED!");
            $display("=================================================================");
        end else begin
            $display("=================================================================");
            $display(" TEST FAILED: %0d error(s)", total_errors);
            $display("=================================================================");
        end
        $finish;
    end

    // Stop a broken DUT or testbench instead of letting the simulation run forever
    initial begin
        #10ms;
        $display(" TEST FAILED - global timeout");
        $fatal(1, "global timeout");
    end

    initial begin
        void'($value$plusargs("SEED_LABEL=%s", requested_seed));
        if ($test$plusargs("BUG_HUNT_WAVES")) begin
            $shm_open("bug_hunt_waves.shm");
        end else begin
            $shm_open("waves.shm");
        end
        $shm_probe("AC");
    end

    wire rst = cpu_if.reset;
    // TODO: Add the required protocol or control assertions from the testplan

    // NO_WRITEBACK_DURING_STALL:
    //     assert property (@(posedge clk) disable iff (rst)
    //         dut.cpu.stall_core |-&gt; !dut.cpu.rd_write_en_i)
    //     else assertion_fail("rd_write_en_i asserted while core is stalled");

    // X0_NEVER_WRITTEN:
    //     assert property (@(posedge clk) disable iff (rst)
    //         dut.cpu.reg_crossbar_o[0] == 32'h0)
    //     else assertion_fail("x0 was seen as non-zero D:"); //taken out for bug hunt

    // Example assertion
    // It checks one interface rule and sends failures through the testbench counter
    // NO_SIMULTANEOUS_READ_WRITE:
    //     assert property (@(posedge clk) disable iff (rst)
    //         !(cpu_if.w_en &amp;&amp; cpu_if.r_en))
    //     else assertion_fail("w_en_i and r_en_i were asserted together");

endmodule: cpu_tb_top</code></pre>
</details>


<details>
<summary>Test Plan</summary>
<div class="code-description">
  <strong>Approach:</strong> The purpose of the test plan was to highlight the key functionality of the CPU and prove that each part of it actually works, not just that a program finished. I wrote the whole test plan myself, and it's split into four parts, the functional tests, the constrained random tests, the assertions, and the encrypted CPU bug hunt. It was way too long to fit here, so it has its own page: <a href="/riscv-test-plan" style="color:#58a6ff;">RISC-V CPU Test Plan</a>.
  <br><br>
  The functional tests are directed tests, where each one targets one small piece of the CPU so if it fails I know exactly where to look. There's 11 of them, covering addi with positive and negative immediates, add and sub, sll and srl including edge cases like shifting by 0, 31, and 32, lw and sw to the same and different addresses, beq both taken and not taken plus a backwards loop, writes to x0 getting ignored, and ebreak halting the core. Each test lists the starting state, the program, the expected registers and memory, the pass criteria, and the scoreboard log showing it passed.
  <br><br>
  The random tests are there to catch the stuff I wouldn't think to write a directed test for. The constraints from the sequence item and xbar item keep every random program legal, so the opcodes are supported, addresses stay aligned and inside memory, and branches only go forward so the program always reaches the ebreak, while still biasing toward things like x0, taken branches, and corner case data values. Every seed runs 20 random programs of 1 to 30 instructions, and the scoreboard checks each one against the reference model.
  <br><br>
  The assertions check timing rules every cycle instead of only at the end of a test. NO_WRITEBACK_DURING_STALL makes sure the register file never gets written while the core is stalled waiting on memory, and X0_NEVER_WRITTEN makes sure x0 always reads as 0. To prove they actually work, I temporarily forced each violation in the testbench and showed the assertion fire, then removed it and showed the test passing again.
  <br><br>
  Lastly, the bug hunt is where all of this paid off. Running random seeds on an encrypted CPU found three bugs, a beq right after a lw using the register's old value, the load/store address dropping the carry out of bit 7, and a lw right after a sw returning the store data. For each one I recorded the seed, compared expected vs actual to find the first wrong instruction, then minimized it down to a few instructions that still caused the failure.
</div>
</details>


</div>
</details>


<details class="accordion-group">
<summary>Physical Design</summary>
<div class="accordion-group-body">

<div class="code-description">
  <strong>Approach:</strong> Following functional verification of the CPU, I then transitioned to the final stage of the design process, which was the physical design stage. To achieve this, I interfaced with EDA tools including Synopsys Design Compiler, Cadence Innovus (legacy UI), Pegasus, and Tcl to glue all the EDAs together in one coherent flow.  
  <br><br>
  
  The flow was treated to align with the process as if it were a real chip tapeout. Synthesis was completed in Synopsys Design Compiler and PnR in Cadence Innovus, with custom modifications such as macro placing, power rings, clock gating for lower power, and cell swapping for improved slack. Once the GDS file was outputted, I ran final signoff checks in Cadence Pegasus, which flagged 99 DRC errors that I debugged down to 0 (with the density checks waived), and 74 LVS errors that I debugged down to the 2 expected SRAM exclusion mismatches, using Virtuoso and Innovus.
</div>

<details>
<summary>Synthesis</summary>
<div class="code-description">
  <strong>Approach:</strong> Synthesis is essentially where our RTL is synthesized and generated into a netlist (typically a ...gate.v file). The netlist is then a list of all the logic gates used in a design and how they are connected, nothing about their actual physical implementation (how far apart they are, floorplanning, etc), just that they exist. Netlists are then used to generate the chip layout which then is used to perform static timing analysis (STA).
  <br><br>
  In the synthesis, the majority of it was automated through Design Compiler's algorithms. The cells were mapped from the SkyWater Sky130 library (the custom one at Silicon Jackets), and the majority of the Tcl was already configured completely to synthesize.
  <br><br>
  Because all the files to run the flow are extensive, and I only modified a few steps to assist synthesis, I'm instead going to focus on the most meaningful files. First, the flow interacts with a get_rtl.py, which gathers the RTL source files for the design so the flow knows what to read in, then uses the script synthesis.tcl to glue together all the steps of the tcl script. synthesis.tcl sources config.tcl and then runs each of the step files below in order, from initialization and reading the library and RTL, to constraints, compile, reports, and writing out the netlist, with each step only running if it's turned on in the config.
  <br><br>
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/riscv-syn-steps.png" alt="Step Tcl files called by synthesis.tcl" style="width:100%; max-width:280px; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">The step files that synthesis.tcl runs</figcaption>
  </figure>
  Then there's the config.tcl, which is used to configure all the relative design and environment setups. It also holds the on/off switches for each step in synthesis.tcl, like LIBRARY, READ, CONSTRAINTS, COMPILE, DFT, and REPORT, so steps can be turned on or off without touching the script itself. DFT was turned off for this run, which is why it doesn't show up in the flow summary.
  <br><br>
  I then ran SJapr syn to run the synthesis and confirmed its output in flow_summary.log, which shows every step finishing OK, with compile taking the longest at 253s.
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/riscv-syn-flow-summary.png" alt="flow_summary.log showing every synthesis step OK" style="width:100%; max-width:600px; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">flow_summary.log after running synthesis</figcaption>
  </figure>
</div>
<pre><code class="language-tcl">#=============================================================================#
#                              Load Flow Config                               #
#=============================================================================#
source "$::env(SCRIPTS)/config.tcl"

#=============================================================================#
#                               Initialization                                #
#=============================================================================#
sj_run_step step_init_synthesis

#=============================================================================#
#                         Read technology library                             #
#=============================================================================#
if {$::config::LIBRARY} {
    sj_run_step step_define_library
}

#=============================================================================#
#                            Read design RTL                                  #
#=============================================================================#
if {$::config::READ} {
    sj_run_step step_read_rtl
}

#=============================================================================#
#                           Set design environment                            #
#=============================================================================#
if {$::config::ENVIRONMENT} {
    sj_run_step step_environment
}

#=============================================================================#
#                           Set design constraints                            #
#=============================================================================#
if {$::config::CONSTRAINTS} {
    sj_run_step step_constraints
}

#=============================================================================#
#                                  Compile                                    #
#=============================================================================#
if {$::config::COMPILE} {
    sj_run_step step_compile
}

#=============================================================================#
#                                DFT Insertion                                #
#=============================================================================#
if {$::config::DFT} {
    sj_run_step step_dft
}

#=============================================================================#
#                       Analyze and resolve design problems                   #
#=============================================================================#
if {$::config::REPORT} {
    sj_run_step step_report
}

#=============================================================================#
#          Dump gate level netlist, final DDC file and Test protocol          #
#=============================================================================#
if {$::config::DUMP} {
    sj_run_step step_write_outputs
}

#=============================================================================#
#                                    Exit                                     #
#=============================================================================#
if {$::config::INTERACTIVE} {
    sj_end_collection
} else {
    exit
}</code></pre>
</details>

<details>
<summary>Floorplanning</summary>
<div class="code-description">
  <strong>Approach:</strong> Once we've synthesized and have a fully generated netlist, we move onto the place-and-route portion of the flow. The first part is floorplanning: establishing the shape and size of the die and determining where the macros will be placed on it.
  <br><br>
  Before placing cells, I needed to figure out how much silicon area the macros would take on the die. Luckily this was reported from synthesis in the area report from Design Compiler, which breaks down the combinational, noncombinational, and macro area of chip_top.
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/riscv-syn-area.png" alt="Design Compiler area report for chip_top" style="width:100%; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Area report for chip_top from synthesis</figcaption>
  </figure>
  The requirement wanted core utilization of 50% of the floorplan, meaning I'll have to custom assign the dimensions in the floorplan Tcl script. By reading online, the SRAM dimensions are 387.870 by 306.775 microns. There is also a halo of 21 microns that extends on each side of the SRAM, so placing two of these macros means setting the dimensions big enough to fit both SRAMs with their halos, plus double the standard cell area to hit 50% utilization. I also made the core twice as wide as it is tall so both SRAMs could sit side by side.
  <br><br>
  Calculations:
<pre style="margin:10px 0; padding:12px 14px; background:#0d1117; border:1px solid #30363d; border-radius:6px; color:#c9d1d9; font-size:13px; white-space:pre-wrap;">Total cell area = combinational + noncombinational + macro
Std_cell_area = Total cell area - Macro/Black Box area
  = 337,930.28 - 235,293.58 = 102,636.70 micrometers^2
SRAM with halo = (387.87 + 42) * (306.775 + 42) = 149,927.71 micrometers^2
SRAM total = 149,927.71 * 2 = 299,855.42 micrometers^2
Non-macro core area = std_cell_area / 0.5 = 205,273.41 micrometers^2
Core area = sum = 505,128.83 micrometers^2
w = 2h, so 2h^2 = 505,128.83; h = 502.56, w = 1005.12 micrometers
Core ~= 505,129 micrometers^2</pre>
  For the placement, I put both SRAMs side by side at the same height, with the data memory at (20, 80) and the instruction memory at (467.87, 80). Keeping them lined up at the same y pushes all the macro area to one side of the die, which leaves one big open region on the right and across the top for the standard cells instead of splitting them up into small pockets. The 20 and 80 micron offsets keep the SRAMs and their halos clear of the core offsets and the core power ring on the edges, and the gap between the two SRAMs leaves room for their halos and the block ring to fit between them.
  <br><br>
  Lastly, the floorplan script spreads the input pins along the left side and the output pins along the right.
</div>
<pre><code class="language-tcl"># ===== Floorplan ===== #

## Chip Dimension
### TODO adjust to more appropriate values
### heads up: these variables aren't magic!
### make sure you pass them to the appropriate command.
set x_dim 1005.12
set y_dim 502.56

## Core Offsets
### Sets an offset on where standard cells can be placed.
### This prevents the tools from placing cells under
### the design's power rings on the edges of the floorplan
set left_offset     9.6
set right_offset    9.6
set top_offset      9.6
set bottom_offset   9.6

# FloorPlan Cmd.
#floorPlan -site CoreSite \
# -s $x_dim $y_dim \
# $left_offset $right_offset $bottom_offset $top_offset
## TODO is this using the right variables?
floorPlan -site CoreSite -adjustToSite \
    -s $x_dim $y_dim \
    $left_offset $bottom_offset $right_offset $top_offset

# Set Design Mode
setDesignMode -process 130 -topRoutingLayer 5

### ===== Place Blocks ===== #
# Edit halo around every block
## TODO are the values for these macro names right?
## reference chip_top.sv
set macro_name_1 data_memory/u_sram
set macro_name_2 instruction_memory/u_sram

## TODO place blocks in an appropriate location (not 0,0!)
placeInstance $macro_name_1 20.0 80.0 -fixed
placeInstance $macro_name_2 467.87 80.0 -fixed

# add block halos
addHaloToBlock {21 21 21 21} $macro_name_1
addHaloToBlock {21 21 21 21} $macro_name_2

# ===== Spread Pins ===== #
# moved to the end of the file to avoid conflicting with power stripes
set pins_to_spread_in [dbget [dbget top.terms.isOutput 0 -p].name]
set pins_to_spread_out [dbget [dbget top.terms.isOutput 1 -p].name]

#input pins

editPin -spreadType SIDE -side RIGHT \
    -layerH met4 -layerV met3 \
    -pin $pins_to_spread_out -fixOverlap 1

editPin -spreadType SIDE -side LEFT \
    -layerH met4 -layerV met3 \
    -pin $pins_to_spread_in -fixOverlap 1</code></pre>
</details>

<details>
<summary>Power Rings</summary>
<div class="code-description">
  <strong>Approach:</strong> After the macros are placed, the next step is the power plan. First, globalNetConnect ties every power and ground pin in the design to the global VDD and VSS nets, including the tie cells and the SRAM's own power pins (vpwrm, vpwrp, vpwra, and vpb go to VDD, and vgnd and vnb go to VSS). Then the core power ring goes around the edge of the core on met4 and met5, with VSS on the outside and VDD on the inside, and a block ring goes around both SRAMs as one group. These rings are conductive metal that carry VDD and VSS around the core and the macros, so power can get to everything without a big voltage drop.
  <br><br>
  Then sroute connects the rings to the SRAM power pins and standard cell rows, and power stripes are added every 40 microns, vertical on met4 and horizontal on met5, to make a grid across the whole core.
</div>
<pre><code class="language-tcl"># ===== Power Plan ===== #
# ===== Define Global Nets ===== #
globalNetConnect VDD \
    -type pgpin \
    -pin VDD \
    -inst *
globalNetConnect VSS \
    -type pgpin \
    -pin VSS \
    -inst *
globalNetConnect VDD \
    -type tiehi \
    -all \
  -override \
  -verbose
globalNetConnect VSS \
    -type tielo \
    -all \
  -override \
  -verbose

# SRAM GNC Rules
  globalNetConnect VSS \
    -type pgpin \
    -pin vgnd \
    -inst *
  globalNetConnect VSS \
    -type pgpin \
    -pin vnb \
    -inst *

  globalNetConnect VDD \
    -type pgpin \
    -pin vpwrm \
    -inst *
  globalNetConnect VDD \
    -type pgpin \
    -pin vpwrp \
    -inst *
  globalNetConnect VDD \
    -type pgpin \
    -pin vpwra \
    -inst *
  globalNetConnect VDD \
    -type pgpin \
    -pin vpb \
    -inst *

# ===== Pre Process ===== #
set sprCreateIeRingNets {}
set sprCreateIeRingLayers {}
set sprCreateIeRingWidth 1.0
set sprCreateIeRingSpacing 1.0
set sprCreateIeRingOffset 1.0
set sprCreateIeRingThreshold 1.0
set sprCreateIeRingJogDistance 1.0

# ===== Core Power Ring=====  #
setAddRingMode -stacked_via_top_layer met5
setAddRingMode -stacked_via_bottom_layer met1

#copy example. vssd1 on outside, vccd1 on inside
addRing \
    -center 1 \
    -type core_rings -follow io \
    -jog_distance 0.4 \
    -threshold 0.4 \
    -nets {VSS VDD} \
    -layer {bottom met5 top met5 right met4 left met4} \
    -width 6.4 \
    -spacing 3.2 \
    -offset 0

# ===== Block Power Ring=====  #

## TODO refer to part 2.3b
createInstGroup group_SRAMs
addInstToInstGroup group_SRAMs data_memory/u_sram
addInstToInstGroup group_SRAMs instruction_memory/u_sram
selectObjByProp Instance {group==group_SRAMs}

## TODO part 2.3c
addRing \
    -around cluster \
    -type block_rings \
    -jog_distance 0.4 \
    -nets {VDD VSS} \
    -layer {bottom met5 top met5 right met4 left met4} \
    -width 6.2 \
    -spacing 3.2 \
    -offset 5
## ^^ more flags here


## deselect macro groups
deselectAll

# ===== Route Power Wires =====  #
sroute \
  -connect { floatingStripe padPin padRing corePin  } \
    -layerChangeRange { met1 met5 } \
    -padPinPortConnect { allPort oneGeom } \
    -stripeSCpinTarget { stripe blockring padring ring ringpin blockpin } \
    -blockPin useLef \
    -allowJogging 1 \
    -crossoverViaLayerRange { met1 met5 } \
    -allowLayerChange 1 \
    -targetViaLayerRange { met1 met5 } \
    -nets { VDD VSS }

sroute -connect { blockPin } \
       -layerChangeRange { met3 met5 } \
       -nets { VDD VSS } \
       -blockPinTarget { nearestRingStripe nearestTarget } \
       -allowLayerChange 1 \
       -blockPinLayer { met3 }


# ===== Power Grid =====  #
setAddStripeMode \
 -stacked_via_top_layer met5 \
 -stacked_via_bottom_layer met1 \
 -allow_jog {padcore_ring block_ring}
 #-break_at {block_ring}

set minDis 16

set M2_Width 2
set M2_Offset [expr {$M2_Width/-2}]
set M2_Dis [expr {4*$minDis}]
set M2_Spacing [expr {$M2_Dis/2-$M2_Width}]
set M3_Width 2
set M3_Offset [expr {$M3_Width/-2}]
set M3_Dis [expr {4*$minDis}]
set M3_Spacing [expr {$M3_Dis/2-$M3_Width}]
#
### Many of these numbers are pulled directly
### From the openframe example project
set M4_Width 6.4
set M4_Offset [expr {$M4_Width/-2}]
set M4_Dis 40
set M4_Spacing 3.2

set M5_Width 6.4
set M5_Offset [expr {$M5_Width/-2}]
set M5_Dis 40
set M5_Spacing 3.2


addStripe \
    -nets {VDD VSS} \
    -layer met4 \
    -direction vertical \
    -width 6.4 \
    -spacing 3.2 \
    -set_to_set_distance 40 \
    -xleft_offset $M4_Offset \
    -switch_layer_over_obs false \
    -max_same_layer_jog_length 2 \
    -padcore_ring_top_layer_limit met5 \
    -padcore_ring_bottom_layer_limit met1 \
    -block_ring_top_layer_limit met5 \
    -block_ring_bottom_layer_limit met1 \
    -use_wire_group 0 \
    -snap_wire_center_to_grid None

# Layer M5
setAddStripeMode \
 -stacked_via_top_layer met5 \
 -stacked_via_bottom_layer met1 \
 -allow_jog none
 #-break_at {block_ring}
addStripe \
    -nets {VDD VSS} \
    -layer met5 \
    -direction horizontal \
    -width 6.4 \
    -spacing 3.2 \
    -set_to_set_distance 40 \
    -ybottom_offset $M5_Offset \
    -merge_stripes_value $M5_Width \
    -max_same_layer_jog_length 6 \
    -padcore_ring_top_layer_limit met5 \
    -padcore_ring_bottom_layer_limit met4 \
    -block_ring_top_layer_limit met5 \
    -block_ring_bottom_layer_limit met4
    #-extend_to design_boundary \
# Remove routing blockage
##deleteRouteBlk -all</code></pre>
</details>

<details>
<summary>Utilization Reporting</summary>
<div class="code-description">
  <strong>Approach:</strong> Before running the flow to completion (which takes a few hours), it's smart to check for utilization beforehand to ensure we've effectively set up the floorplan correctly. To do this, I first enter the Innovus Legacy UI, with the current design that was synthesized loaded. Then I run the command: <code>summaryReport -noHtml</code>
  <br><br>
  The important result was the placement density. All 7142 instances got placed with 0 unplaced, including the 2 fixed SRAMs, and the placement density came out to 51.27%, which is 103,050 um^2 of standard cells in 200,996 um^2 of available core area. That's right around the 50% target from the floorplan, and the 103,050 um^2 of standard cells lines up with the 102,636.70 um^2 from the synthesis area report, so the floorplan math held up. The available area came out a little under the 205,273 um^2 I planned for, which is why it ended up just over 50% instead of exactly 50%.
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/riscv-placement-density.png" alt="Innovus checkPlace output showing 51.27% placement density" style="width:100%; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Placement density of 51.27% after placing the standard cells</figcaption>
  </figure>
</div>
</details>

<details>
<summary>Flow Completion</summary>
<div class="code-description">
  <strong>Approach:</strong> Flow completion just means completely running the place-and-route Tcl scripts following the netlist generation from synthesis. To do this, there is a set of PnR helper scripts that are interconnected to help the entire design get routed, brought together in apr.tcl. So far, I've mentioned step_floorplan.tcl, however there are a set of given Tcl helper scripts that get the design fully placed and routed via the electronic design automation tools.
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/riscv-apr-steps.png" alt="Step Tcl files called by apr.tcl" style="width:100%; max-width:300px; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">The place-and-route step files that apr.tcl runs</figcaption>
  </figure>
  Just like synthesis.tcl, apr.tcl sources config.tcl and then runs each step in order if it's turned on, going from initialization and floorplanning, to placing the standard cells and tie cells, clock tree synthesis with optimization before and after, routing and fill, and lastly physical verification and extraction for signoff.
  <br><br>
  After running the full flow, every step in flow_summary.log finished OK, with routing taking the longest at 3052s, which is almost an hour by itself.
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/riscv-apr-flow-summary.png" alt="flow_summary.log showing every place-and-route step OK" style="width:100%; max-width:540px; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">flow_summary.log after running the full place-and-route flow</figcaption>
  </figure>
</div>
<pre><code class="language-tcl">#=============================================================================#
#                              Load Flow Config                               #
#=============================================================================#
source "$::env(SCRIPTS)/config.tcl"

#=============================================================================#
#                           Innovus Initialization                            #
#=============================================================================#
if {$::config::INIT} {
    sj_run_step step_init_apr
}

#=============================================================================#
#                                  Floorplan                                  #
#=============================================================================#
if {$::config::FLOORPLAN} {
    sj_run_step step_floorplan
}

#=============================================================================#
#                                  Placement                                  #
#=============================================================================#
if {$::config::PLACE} {
    sj_run_step step_place_std_cells
    sj_run_step step_place_ties
}

#=============================================================================#
#                            Clock Tree Synthesis                             #
#=============================================================================#
if {$::config::CTS} {
    sj_run_step step_pre_cts_opt
    sj_run_step step_cts
    sj_run_step step_post_cts_opt
}

#=============================================================================#
#                                   Routing                                   #
#=============================================================================#
if {$::config::ROUTE} {
    sj_run_step step_route
    sj_run_step step_fill
}

#=============================================================================#
#                                   Signoff                                   #
#=============================================================================#
if {$::config::SIGNOFF} {
    sj_run_step step_physical_verify
    sj_run_step step_extract
}

# This just tells interactive mode that we've pushed all steps onto the stack
if {$::config::INTERACTIVE} {
    sj_end_collection
} else {
    exit
}</code></pre>
</details>

<details>
<summary>Timing Analysis</summary>
<div class="code-description">
  <strong>Approach:</strong> Completing the physical design flow does not necessarily mean that the design meets its timing requirements. After placement, clock tree synthesis, and routing, we use Static Timing Analysis (STA) to determine whether signals can propagate through the implemented design within the required clock period.
  <br><br>
  The two useful timing metrics I used were WNS (worst negative slack) and TNS (total negative slack). WNS is the slack of the single worst path, and TNS is the sum of the slack of every failing path, so it shows how much of the design is failing and not just the worst case. To get these values, I enter the Innovus legacy UI again, with my design loaded up. Through using the command report_timing, I was then given a number of values from the report.
  <br><br>
  The worst path started at instruction_memory/u_sram/D0[20], the instruction SRAM's data output, and ended at instruction_memory/u_sram/AD[0], the instruction SRAM's address input, with a path delay of 7.755 ns and a slack of -0.675 ns. This is basically the fetch loop, where the instruction comes out of the SRAM, goes through the logic that figures out the next pc, and goes back into the SRAM address for the next fetch, all in one cycle.
  <br><br>
  A reason why this path does poorly is because the cell CF_SRAM_1024x32 has a delay of 2.315 ns by itself, which takes up a big chunk of the clock period and could be the reason for not meeting the positive slack requirement. This could be solved with pipelining, breaking the single-cycle path into shorter paths, or decreasing the clock frequency.
  <br><br>
  Since this isn't the only path that fails timing, I wrote a Tcl proc to calculate the TNS, which grabs every path with negative slack and adds up all of their slacks. This gave a WNS of -0.675 ns and a TNS of -633.869 ns, which I saved to compare against later after clock gating and cell swapping.
</div>
<pre><code class="language-tcl">proc get_tns {} {
    set tns 0.0
    set paths [get_timing_paths -delay_type max -slack_lesser_than 0 -nworst 1 -max_paths 100000]
    foreach_in_collection p $paths {
        set tns [expr {$tns + [get_property $p slack]}]
    }
    return $tns
}</code></pre>
</details>

<details>
<summary>Clock Gating</summary>
<div class="code-description">
  <strong>Approach:</strong> Clock gating is a way to save dynamic power by shutting off the clock to registers when they aren't being written. Normally every flip-flop gets clocked every single cycle even if its value isn't changing, and all that switching burns power. A clock gate sits in front of a group of registers and only lets the clock through when their enable is on. The catch is that it doesn't help slack, it adds a new timing check, since the enable signal has to arrive at the clock gate before the clock edge does.
  <br><br>
  There's just one simple command in Design Compiler to enable clock gating: <code>compile_ultra -no_autoungroup -no_boundary_optimization -gate_clock</code>
  <br><br>
  To figure out the actual clock gate instantiations, I investigated the netlist and the PDK. Part of the PDK includes our liberty file, which defines timing information for the cells that we use in our design. One such library is located at the sky130 typical typical .lib files, for 9T, etc. Looking through it, the clock gating cells are ICGX1, ICGX2, ICGX4, ICGPRECX1, ICGPRECX2, and ICGPRECX4, all prefixed by ICG (integrated clock gating).
  <br><br>
  Once I verified these clock gates, I ran the flow to completion with clock gating enabled. I also found one instance of a clock gate in the design and checked how many times it's used, which was ICGPRECX1, used 32 times. To look at the timing of one of them, I added a -to flag to report_timing pointing at the enable pin of the latch in one of the clock gate instances, cpu/u_fetch/clk_gate_pc_o_reg/latch.
  <br><br>
  After clock gating, the WNS went from -0.675 ns to -6.355 ns and the TNS went from -633.869 ns to -3888.732 ns, so timing got a lot worse. The report below shows why. The enable for the pc register's clock gate comes all the way from the instruction SRAM, through decode, the ALU, and fetch, arriving at 10.185 ns, but since it has to be ready before the clock reaches the gate, it's required by 4.368 ns, so that one path misses by 5.817 ns. Every gated register group adds another one of these tight enable paths, which is why the TNS went up so much. So clock gating saves power, but on a design with long single-cycle paths like this one, it costs a lot of timing.
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/riscv-clock-gate-timing.png" alt="Innovus timing report to the enable pin of the pc register clock gate" style="width:100%; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Timing report to the enable of the pc register's clock gate, missing by 5.817 ns</figcaption>
  </figure>
</div>
</details>

<details>
<summary>Cell Swapping</summary>
<div class="code-description">
  <strong>Approach:</strong> Still, the timing isn't at its best it can be. This leads to the usage of cell swapping: swapping slower cells with faster ones, with tradeoffs of power and area. For this, I swapped the standard cells to the high speed (HS) version of the library at each of the timing corners, SS (slow slow), TT (typical typical), and FF (fast fast).
  <br><br>
  A corner is a combination of conditions that change how fast a chip behaves. SS has slow NMOS and PMOS at low voltage and high temperature, TT is the nominal, expected average behavior, and FF has fast NMOS and PMOS at high voltage and low temperature. Checking all three makes sure the design works across the worst case, typical, and best case silicon.
  <br><br>
  I first modified the code in step_define_library.tcl, which sets up the libraries for each corner. I added "HS_" prefixes to all the name instances of ff, tt, and ss, and for target_library and link_library I added the prefixes there too and linked the path to all the high speed dbs. Then I reran synthesis to generate the new netlist with the faster cells and ran the flow to completion again.
  <br><br>
  After cell swapping, the WNS went from -6.355 ns to -5.19 ns (improved by 1.165 ns) and the TNS went from -3888.732 ns to -3810.696 ns (improved by 78.036 ns). It helped, but the worst paths still fail since the SRAM delay and the long single-cycle paths are still there, and faster cells only shave off part of that.
</div>
<pre><code class="language-tcl"># Initialize PDK locations
set ::PDK_PATH "$::config::RESOURCES/cadence_sky130"
set ::LIB_PATH "$::PDK_PATH/sky130_scl_9T_0.1.2/sky130_scl_9T/lib"
set ::LIB_DBS_PATH "$::config::RESOURCES/synopsys_libs"

# point synopsys to our pre-compiled timing libraries
set ::alib_library_analysis_path $::LIB_DBS_PATH

    # best case library (high speed)
    set ::LIB_FF_NAME   "HS_sky130_ff_1.98_0"
    set ::LIB_FF_DB         "$::LIB_DBS_PATH/$::LIB_FF_NAME.db"

    # typical case library (high speed)
    set ::LIB_TT_NAME   "HS_sky130_tt_1.8_25";
    set ::LIB_TT_DB         "$::LIB_DBS_PATH/$::LIB_TT_NAME.db"

    # worst case library (high speed)
    set ::LIB_SS_NAME   "HS_sky130_ss_1.62_125"
    set ::LIB_SS_DB         "$::LIB_DBS_PATH/$::LIB_SS_NAME.db"


    # Operating Conditions (used in step_environment.tcl)
  set ::LIB_FF_OPCON  "ff_1.98_0"
  set ::LIB_TT_OPCON  "tt_1.8_25";
  set ::LIB_SS_OPCON  "ss_1.62_125"

  set ::LIB_WIRE_LOAD "ZeroWireload"
  set ::NAND2_NAME    "NAND2X1"

#=======#
# MACRO #
#=======#
  #==============#
  # LIBRARY PATH #
  #==============#
#  set MACRO_LIB_PATH "$::config::RESOURCES/memory"

  #================#
  # TIMING LIBRARY #
  #================#
  # 1024w, 140b
#  set sram_1024w_140b_NAME "sram_1024w_140b"
#  set sram_1024w_140b_LIB_BC_DB "${MACRO_LIB_PATH}/${sram_1024w_140b_NAME}/${sram_1024w_140b_NAME}_nldm_ff_1p10v_1p10v_0c_syn.db"
#  set sram_1024w_140b_LIB_BC_NAME "${MACRO_LIB_PATH}/${sram_1024w_140b_NAME}/${sram_1024w_140b_NAME}_nldm_ff_1p10v_1p10v_0c_syn"
#  set sram_1024w_140b_LIB_WC_DB "${MACRO_LIB_PATH}/${sram_1024w_140b_NAME}/${sram_1024w_140b_NAME}_nldm_ss_0p90v_0p90v_125c_syn.db"
#  set sram_1024w_140b_LIB_WC_NAME "${MACRO_LIB_PATH}/${sram_1024w_140b_NAME}/${sram_1024w_140b_NAME}_nldm_ss_0p90v_0p90v_125c_syn"
#  set sram_1024w_140b_LIB_NC_DB "${MACRO_LIB_PATH}/${sram_1024w_140b_NAME}/${sram_1024w_140b_NAME}_nldm_tt_1p00v_1p00v_25c_syn.db" #  set sram_1024w_140b_LIB_NC_NAME "${MACRO_LIB_PATH}/${sram_1024w_140b_NAME}/${sram_1024w_140b_NAME}_nldm_tt_1p00v_1p00v_25c_syn"

# ============ #
# OUR STUFF :) #
# ============ #
#set CF_SRAM_1024x32_tt_180V_25C_NAME "CF_SRAM"
set CF_SRAM_1024x32_tt_180V_25C_DB "${::config::DESIGN_ROOT}/inputs/CF_SRAM_1024x32/db/CF_SRAM_1024x32_tt_180V_25C.db"
set CF_SRAM_8192x32__min_tt_025C_1v80_DB "${::config::DESIGN_ROOT}/inputs/CF_SRAM_8192x32/CF_SRAM_8192x32__min_tt_025C_1v80.db"

# TODO ^^^^^ COPY IF USING NEW MACROS

  #======================#
  # OPERATING CONDITIONS #
  #======================#

  #===========#
  # WIRE LOAD #
  #===========#

  #================#
  # SYMBOL LIBRARY #
  #================#

# Search Path
set search_path ""
set search_path "${::LIB_PATH}/symbols/synopsys $search_path" ; ## mysterious and confusing
set search_path "${::LIB_PATH}/synopsys $search_path" ; ## as above

set ::target_library $::LIB_TT_DB
set ::link_library   "$::LIB_TT_DB $::LIB_SS_DB $::LIB_FF_DB"

# silence clock gating warnings by avoiding these cells
# TODO: revist if DFT is enabled
set_dont_use [get_lib_cells */SDFF*]

# confusing syntax.
# here,         this
# is the lib     |     for max delay (setup timing)
# and                        |                                              this
# is the lib     |     for min delay       |
#                            v       (hold timing)       v
set_min_library $::LIB_SS_DB -min_version $::LIB_FF_DB

## left as example
#=======#
# MACRO #
#=======#
  # 1024w, 140b
#  set ::link_library "$link_library $sram_1024w_140b_LIB_NC_DB"

set ::link_library "$::link_library $CF_SRAM_1024x32_tt_180V_25C_DB"
set ::link_library "$::link_library $CF_SRAM_8192x32__min_tt_025C_1v80_DB"</code></pre>
</details>

<details>
<summary>Signoff</summary>
<div class="code-description">
  <strong>Approach:</strong> Now that my design has been optimized for timing and the resulting GDS has been outputted, it's time for signoff, where I perform DRC and LVS in Cadence Pegasus. DRC (design rules check) is where the metal layers get checked that they are able to be etched by the lithography machines without issues. These include metal density, minimum wire spacing, and size of elements checks. LVS (layout vs schematic) is where the tool checks that the metal connections in the GDS actually implement the functionality of the APR netlist.
  <br><br>
  To achieve this, I first enter Virtuoso to stream in my outputted GDS file. I then create my own custom library of this GDS, attaching sky130_fd_pr_main as the tech library, and choose noCollateral.reflib as the ref lib file name. Then in Virtuoso, I access the library I just made and open the chip_top layout. This then opens my layout (provided in outcomes).
  <br><br>
  To run DRC, I open Pegasus. The most notable changes I did here were setting the rules to the provided Sky130 DRC rules. I also include PVL and exclude *CF_SRAM*, as this DRC check is for the overall CPU and not the specific memory macros. I then run the DRC and get 99 errors across 14 checks, which break down into 86 x.5.m3 pin errors, 1 met3 minimum width error (m3.1), and 12 density errors.
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/riscv-drc-results.png" alt="Pegasus DRC results for chip_top" style="width:100%; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">DRC results in Pegasus, 99 errors across 14 checks</figcaption>
  </figure>
  Most violations were the same rule, x.5.m3, where every pin must sit inside drawing-layer metal. Zooming to a marker showed met3 I/O pins like clk_i with a pin shape (layer 70/16) but no met3 drawing (70/20) underneath. I traced the GDS export to streamOut in step_extract.tcl and found the root cause in the stream map file (grep -n met3 sky130_stream.mapFile), which sent met3 pins only to the pin datatype, so they never got written to 70/20.
<pre style="margin:10px 0; padding:12px 14px; background:#0d1117; border:1px solid #30363d; border-radius:6px; color:#c9d1d9; font-size:13px; white-space:pre-wrap;">streamOut $::config::DBS_DIR/${::config::DESIGN}.merged.gds \
  -mapFile .../sky130_scl_9T/gds/sky130_stream.mapFile \
  -libName $::config::DESIGN -units 1000 -mode ALL -merge [list .../CF_SRAM_1024x32.gds]

met3    net        70     20    # drawing
met3    pin        70     16    # pin only, never written to 70/20</pre>
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/riscv-drc-debug-1-pins.png" alt="Pegasus results showing the 86 x.5.m3 pin errors" style="width:100%; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">The 86 x.5.m3 errors, where pin polygons aren't inside the met3 drawing</figcaption>
  </figure>
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/riscv-drc-debug-2-clk-pin.png" alt="Virtuoso view of the clk_i pin on met3" style="width:100%; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">One of the flagged pins, clk_i, in Virtuoso</figcaption>
  </figure>
  My first attempt was copying the map file to scripts/apr/sky130_stream_fixed.mapFile, adding a second mapping of met3 pin to 70 20, restoring chip_top.enc.dat in Innovus, and rerunning streamOut. The error count didn't change, because Innovus ignores a second mapping for the same object type. So I fixed it in Virtuoso instead, with a short SKILL script in the CIW that copied every met3 pin shape onto met3 drawing, with chip_top open in edit mode. Rerunning DRC cleared all 86, leaving 13.
<pre style="margin:10px 0; padding:12px 14px; background:#0d1117; border:1px solid #30363d; border-radius:6px; color:#c9d1d9; font-size:13px; white-space:pre-wrap;">cv = geGetEditCellView()
foreach(s cv~&gt;shapes
  when(s~&gt;layerName=="met3" &amp;&amp; s~&gt;purpose=="pin"
    dbCreateRect(cv list("met3" "drawing") s~&gt;bBox)))
dbSave(cv)</pre>
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/riscv-drc-debug-3-13-left.png" alt="Pegasus results with 13 errors left" style="width:100%; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">13 errors left after fixing the met3 pins</figcaption>
  </figure>
  Next was the met3 minimum width error (m3.1), since met3 has to be at least 0.30 um wide. The marker was at a via stack (chip_top_VIA65, around x 856.8, y 386.0) where an M3M4/M2M3 via pad and a met3 wire overlapped slightly offset, leaving a wedge-shaped neck under 0.30 um. To fix it, I set met3 drw as the active layer in the layer palette, drew a rectangle (r) over the hatched marker snapped to the existing met3 edges, trimmed its overhang with stretch (s) so it didn't extend past the existing metal, and confirmed with q that it was on layer met3 / purpose drawing.
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/riscv-drc-debug-4-notch.png" alt="Wedge-shaped met3 neck at a via stack" style="width:100%;max-width:460px; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">The wedge-shaped neck at the chip_top_VIA65 via stack</figcaption>
  </figure>
  That fix introduced a new met3 spacing/notch error (CDR.m3.2), where the new rectangle left a gap of about 0.2 um between the via pad and the met3 below it, under the 0.30 um minimum. Before filling it, I used Connectivity &gt; Nets &gt; Mark on one shape to confirm both shapes were on the same net, so filling wouldn't create a short. Then I drew a met3 drawing rectangle covering the marker, snapped to both shapes, merging them into one continuous piece.
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/riscv-drc-debug-5-via.png" alt="Notch marker between the via pad and met3" style="width:100%; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">The 0.2 um notch left between the via pad and the met3 below it</figcaption>
  </figure>
  The last 12 errors were minimum density checks (CDR.*.local.low) for diffusion, poly, and metal, like "CDR: Min diff local density (700 square um window, 7 um step): 28%". These are normally handled by a fill generation step (the Sky130_FILLGEN flow adds dummy diffusion, poly, and metal), not manual edits, so they were waived for this flow. With the density checks excluded, the run covered 577 checks instead of 597.
  <br><br>
  Rerunning DRC after all of that gave 0 results in 0 of 577 checks, so the design is DRC clean with the density checks waived.
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/riscv-drc-clean.png" alt="Pegasus DRC results with 0 errors" style="width:100%; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">DRC clean, 0 results with the density checks waived</figcaption>
  </figure>
  To run LVS, I open Pegasus again, except this time for LVS. Then in the rules I choose the default Sky130 LVS rules provided. Again, I exclude *CF_SRAM*, and input a number of files to compare from. outputs/apr/DBS/&lt;design_name&gt;.phy.v is the APR netlist (LVS is Layout vs Schematic, the GDS is our layout, and this file is our schematic!), and the rest are the CDL netlists for the SRAM and the standard cell libraries.
<pre style="margin:10px 0; padding:12px 14px; background:#0d1117; border:1px solid #30363d; border-radius:6px; color:#c9d1d9; font-size:13px; white-space:pre-wrap;">outputs/apr/DBS/&lt;design_name&gt;.phy.v
signoff/CF_SRAM_1024x32.cdl
resources/cadence_sky130/sky130_scl_9T_0.1.2/sky130_scl_9T/cdl/sky130_scl_9T.cdl
resources/cadence_sky130/sky130_scl_9T_0.1.2/sky130_scl_9T_tech/cdl/sky130_scl_9T_phyCells.cdl
resources/cadence_sky130/sky130_scl_9T_0.1.2/sky130_scl_9T_LP/cdl/sky130_scl_9T_LP.cdl
resources/cadence_sky130/sky130_scl_9T_0.1.2/sky130_scl_9T_HS/cdl/sky130_scl_9T_HS.cdl</pre>
  For debugging LVS, the first run gave 74 errors, with 10 shorts/opens, 11 mismatched nets, 50 mismatched instances, and 3 mismatched instance parameters. I started with the shorts and opens, since one short merges two nets and causes knock-on mismatches elsewhere. The parameter errors (like a layout W of 2.92 um vs 1.46 um in the schematic on PFETs) came from LVS pairing the wrong transistors, not from real sizing problems. The shorts, like rdata_o[2] shorting to cpu/u_reg_file/CTS_98 and layout net 2885 shorting cpu/u_reg_file/n2412 to mem_ctrl/FE_OFN25_n851, were between internal nets in different blocks and not near the I/O pins, which ruled out my DRC patches (the pin drawing script and the met3 fills) as the cause.
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/riscv-lvs-debug-1-first-run.png" alt="First LVS run with 74 errors" style="width:100%; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">First LVS run, 74 errors, with the mismatched PFET widths from LVS pairing the wrong transistors</figcaption>
  </figure>
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/riscv-lvs-debug-2-shorts.png" alt="The 10 shorts and opens from the first LVS run" style="width:100%; max-width:340px; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">The 10 shorts and opens from the first run</figcaption>
  </figure>
  To trace the shorts back to the routing, I restored the design in Innovus with restoreDesign outputs/apr/DBS/chip_top.enc.dat chip_top, and the restore log already reported 53 geometry DRC markers. verify_drc found 27 violations, 25 shorts (5 on met2, 10 on met3, and 10 on met4), 1 MetSpc, and 1 NSMet. Pegasus DRC doesn't flag these, since touching wires just look like one shape, but LVS does. ecoRoute -fix_drc brought it from 32 to 20 and then stalled, and verify_drc -report shorts.rpt showed two kinds of shorts, wires shorting into the blockage of instruction_memory/u_sram on met3 at x = 661.64 (the SRAM's right edge), and signal-to-signal met4 shorts clustered around x 900 to 955, a congested area near the register file and memory controller.
  <br><br>
  So I parsed the net names out of the report in Innovus and rerouted them from scratch:
<pre style="margin:10px 0; padding:12px 14px; background:#0d1117; border:1px solid #30363d; border-radius:6px; color:#c9d1d9; font-size:13px; white-space:pre-wrap;">set nets {}
foreach line [split [exec cat shorts.rpt] \n] {
  foreach {m n} [regexp -all -inline {Net (\S+)} $line] { lappend nets $n } }
set nets [lsort -unique $nets]
foreach n $nets { editDelete -net $n }
ecoRoute</pre>
  verify_drc then reported 0 violations, and I saved it with saveDesign outputs/apr/DBS/chip_top_fixed.enc. But verifyConnectivity -type all found 22 problems, all on power nets, with opens on VDD and no routing at all on VSS.
  <br><br>
  Running LVS after the reroute, the shorts were gone, but three new kinds of problems showed up. First, a mismatched net where layout net 280 drove about 30 transistor gates (like X618/M0 at (57.44, 19.115)), while the schematic net instruction_memory/CTS_1 only connected to CLKin of u_sram, since the SRAM was being compared at transistor level on one side and as a black box on the other. Second, data_memory/u_sram and instruction_memory/u_sram showed up as missing instances in the layout. Third, a bulk mismatch, where the NMOS body terminals were on layout net 1 instead of VSS (like cpu/u_fetch/clk_gate_pc_o_reg/latch/Mmn26), plus 2 "Stamping conflict in SCONNECT" warnings. To diagnose the VSS problem, I checked the power nets in Innovus:
<pre style="margin:10px 0; padding:12px 14px; background:#0d1117; border:1px solid #30363d; border-radius:6px; color:#c9d1d9; font-size:13px; white-space:pre-wrap;">dbGet [dbGet top.nets.isPwrOrGnd 1 -p].name   ;# -&gt; VDD VSS
dbGet -u top.nets.sWires.net.name              ;# -&gt; VDD only</pre>
  Only VDD had special routing. No VSS rings, stripes, or rails existed, so every cell's ground and body connections were floating. A grep of step_floorplan.tcl showed that addRing, addStripe, and sroute all included {VDD VSS}, so the script was fine, and the saved database (from October 18) was just stale compared to the current scripts.
  <br><br>
  Rerunning APR with the working power plan failed at first in the floorplan ("data_sram" does not match any object) and wiped outputs/apr/DBS. So I backed up all my local edits before touching anything, then recovered my completed floorplan from that backup:
<pre style="margin:10px 0; padding:12px 14px; background:#0d1117; border:1px solid #30363d; border-radius:6px; color:#c9d1d9; font-size:13px; white-space:pre-wrap;">git stash push -m "backup before restore" &amp;&amp; git stash apply
git show 'stash@{0}:scripts/apr/steps/step_floorplan.tcl' &gt; ~/floorplan_backup.tcl
cp ~/floorplan_backup.tcl scripts/apr/steps/step_floorplan.tcl</pre>
  That restored the correct macro names and placement (data_memory/u_sram at (20, 80) and instruction_memory/u_sram at (467.87, 80)), the block ring settings, and the halos. The rerun completed with VSS built, and LVS dropped to 50 errors (8 shorts/opens, 5 nets, 22 instances, and 15 parameters), like wdata_i[28] being shorted to isram_wdata[23] and isram_wdata[29].
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/riscv-lvs-debug-3-50-errors.png" alt="LVS results down to 50 errors" style="width:100%; max-width:720px; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">LVS down to 50 errors after rerunning APR with VSS built</figcaption>
  </figure>
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/riscv-lvs-debug-4-wdata-short.png" alt="LVS short between wdata_i[28] and isram_wdata nets" style="width:100%; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">One of the new run's shorts, wdata_i[28] shorted to isram_wdata[23] and isram_wdata[29]</figcaption>
  </figure>
  verify_drc on the new run found 25 violations (20 shorts), so I repeated the rip-up and reroute, this time filtering out the power nets so the grid wouldn't get deleted:
<pre style="margin:10px 0; padding:12px 14px; background:#0d1117; border:1px solid #30363d; border-radius:6px; color:#c9d1d9; font-size:13px; white-space:pre-wrap;">set nets [lsearch -all -inline -not -regexp [lsort -unique $nets] {^(VDD|VSS)$}]</pre>
  Shorts went from 20 to 11 to 8 over successive passes. For the SRAM edge shorts, I added a routing keep-out around the macro before rerouting:
<pre style="margin:10px 0; padding:12px 14px; background:#0d1117; border:1px solid #30363d; border-radius:6px; color:#c9d1d9; font-size:13px; white-space:pre-wrap;">addRoutingHalo -space 2 -top met3 -bottom met1 -inst instruction_memory/u_sram</pre>
  That left 5, with 4 against the SRAM blockage at x = 661.64 plus 1 met4 signal short, which I saved as ~/chip_top_fixed_v2.enc.
  <br><br>
  Exporting v2 and running LVS gave 3 errors, 1 short between register_crossbar[991] and cpu/u_reg_file/n1505, plus the 2 SRAM instances. The 4 SRAM edge shorts didn't show up at all, since they were against the abstract LEF obstruction and not real metal in the SRAM GDS, so they were false positives. I located the remaining short in Virtuoso using the Innovus bounds (948.615, 400.69) to (948.740, 401.87):
<pre style="margin:10px 0; padding:12px 14px; background:#0d1117; border:1px solid #30363d; border-radius:6px; color:#c9d1d9; font-size:13px; white-space:pre-wrap;">w = car(setof(x hiGetWindowList() x~&gt;cellView &amp;&amp; x~&gt;cellView~&gt;cellName=="chip_top"))
hiZoomIn(w list(list(948.2 400.3) list(949.2 402.3)))</pre>
  With only met4 visible, q on the shapes showed a met4 wire at x 948.615 to 948.915 overlapping the met4 pad of an M4M5_C via at (948.15, 401.28) on the other net by 0.125 um. The next met4 track (x around 949.2 to 949.5) was already taken, so there was no room for a local hand fix.
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/riscv-lvs-debug-5-3-errors.png" alt="LVS results down to 3 errors" style="width:100%; max-width:760px; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Down to 3 errors, with 1 short left between register_crossbar[991] and cpu/u_reg_file/n1505</figcaption>
  </figure>
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/riscv-lvs-debug-6-net.png" alt="Tracing the shorted net in Virtuoso" style="width:100%; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Tracing the shorted net in Virtuoso</figcaption>
  </figure>
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/riscv-lvs-debug-7-via.png" alt="The M4M5_C via near the short with only met4 visible" style="width:100%; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">The M4M5_C via near the short, with only met4 visible</figcaption>
  </figure>
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/riscv-lvs-debug-8-via-zoom.png" alt="Zoomed in on the M4M5_C via" style="width:100%; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Zoomed in on the M4M5_C via and the met4 wire next to it</figcaption>
  </figure>
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/riscv-lvs-debug-9-met4-wire.png" alt="Properties of the met4 wire overlapping the via pad" style="width:100%; max-width:620px; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">The met4 wire at x 948.615 to 948.915 that overlapped the via pad</figcaption>
  </figure>
  To fix the last short, I restricted the net to lower layers and rerouted it:
<pre style="margin:10px 0; padding:12px 14px; background:#0d1117; border:1px solid #30363d; border-radius:6px; color:#c9d1d9; font-size:13px; white-space:pre-wrap;">setAttribute -net cpu/u_reg_file/n1505 -top_preferred_routing_layer 3
editDelete -net cpu/u_reg_file/n1505
ecoRoute</pre>
  The short moved instead of disappearing, first to FE_RN_10 and FE_OFN2380_n1337 at (918.5, 226), then to FE_OCPN2584_n764 and CTS_16 at (934.47, 224.4). That spot kept coming up, which marked it as a congestion hotspot. So I switched from per-net to area-based rip-up, so the router could redo the whole region at once, with regular wires only to protect the power stripes:
<pre style="margin:10px 0; padding:12px 14px; background:#0d1117; border:1px solid #30363d; border-radius:6px; color:#c9d1d9; font-size:13px; white-space:pre-wrap;">editDelete -area {926 217 943 233} -layer {met2 met3 met4} -type Regular
ecoRoute</pre>
  That got it to 0 met4 shorts, with only the 4 false positive SRAM edge shorts and 1 NSMet on VSS left. I checked verifyConnectivity -type regular, saved ~/chip_top_fixed_v5.enc, streamed out chip_top_v5.merged.gds with the fixed map file, re-imported it into Virtuoso, and reapplied the pin SKILL script.
  <br><br>
  The final LVS run had no shorts, opens, or net mismatches, and the only 2 errors left are data_memory/u_sram and instruction_memory/u_sram showing up as missing instances. These are expected, since the required LVS setup excludes the SRAM macro (exclude_cell *CF_SRAM* under Rules &gt; Include PVL), which removes it from the layout while the schematic still instantiates both SRAMs. Overall, LVS went from 74 errors to 2 expected exclusion mismatches, and the real defects fixed were around 45 routing shorts across two APR runs and a missing VSS power grid.
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/riscv-lvs-final.png" alt="Final LVS results with only the 2 SRAM exclusion mismatches" style="width:100%; max-width:760px; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Final LVS, with only the 2 expected SRAM exclusion mismatches left</figcaption>
  </figure>
</div>
</details>

</div>
</details>


</div>

<script>document.addEventListener('DOMContentLoaded', function() { hljs.highlightAll(); });</script>


## Outcome

### RTL

<figure style="margin:16px 0; text-align:center;">
  <img src="/images/riscv-make-regress.png" alt="make regress output showing 13 of 13 functional tests passing" style="width:100%; max-width:520px; border-radius:8px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">All 13 functional regression tests passing with make regress</figcaption>
</figure>

### UVM Design + Testbench

#### Test Plan

The final test plan shows every test that passed, along with the random testing, assertions, and bug hunt: <a href="/riscv-test-plan" style="color:#58a6ff;">RISC-V CPU Test Plan</a>

#### Code Coverage

<figure style="margin:16px 0; text-align:center;">
  <img src="/images/riscv-code-coverage.png" alt="Cadence IMC code coverage report for the testbench" style="width:100%; border-radius:8px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Code coverage in Cadence IMC, 98.21% on the testbench instances and 98.05% on the DUT, with both assertions at 100%</figcaption>
</figure>

#### Bug Hunt

These bug hunts were run with random testing on a provided CPU with known bugs that I had to debug, which is different from mine. For each bug, the random instance is the failure the random testing caught on its own. Then for the reproduced instance, I analyzed the random program from that same seed, reproduced the failure with a minimized directed test, and debugged it in Cadence SimVision.

| Bug | Seed | Trigger | Observed behavior |
| --- | --- | --- | --- |
| 1 | 1140002485 | A beq right after a lw that loads one of the beq's source registers | The beq compares using the register's old value from before the load, so the branch goes the wrong way |
| 2 | 2126479426 | A lw or sw where adding the low 8 bits of the base register and the offset produces a carry | The address comes out 0x100 lower than it should, so the load or store uses the wrong memory word |
| 3 | 969678978 | A lw immediately after a sw, where the two addresses are different but have the same low 6 bits | The lw puts the sw's data into the destination register instead of the value read from memory |

**Bug 1**

<figure style="margin:16px 0;">
  <img src="/images/riscv-bug1-random.png" alt="SimVision waveform of the random instance of bug 1" style="width:100%; border-radius:8px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Random instance of bug #1 in SimVision. The beq right after lw x30 is taken using x30's old value of 0, so the CPU skips the stores and halts early.</figcaption>
</figure>

<figure style="margin:16px 0;">
  <img src="/images/riscv-bug1-repro.png" alt="SimVision waveform of the reproduced instance of bug 1" style="width:100%; border-radius:8px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Reproduced instance of bug #1 in SimVision. In the minimized test, the beq reads x3 as 0 instead of the 5 just loaded, so the branch is taken and x10 never gets set.</figcaption>
</figure>

**Bug 2**

<figure style="margin:16px 0;">
  <img src="/images/riscv-bug2-random.png" alt="SimVision waveform of the random instance of bug 2" style="width:100%; border-radius:8px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Random instance of bug #2 in SimVision. lw x5, 1853(x5) accesses word 0x185 instead of 0x1C5, 0x100 too low, so the wrong value gets loaded.</figcaption>
</figure>

<figure style="margin:16px 0;">
  <img src="/images/riscv-bug2-repro.png" alt="SimVision waveform of the reproduced instance of bug 2" style="width:100%; border-radius:8px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Reproduced instance of bug #2 in SimVision. The minimized lw also lands 0x100 too low, since the carry out of bit 7 in the address is dropped.</figcaption>
</figure>

**Bug 3**

<figure style="margin:16px 0;">
  <img src="/images/riscv-bug3-random.png" alt="SimVision waveform of the random instance of bug 3" style="width:100%; border-radius:8px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Random instance of bug #3 in SimVision. The lw right after a sw gets the store's data (0) instead of what memory returned, so the next addi gives the wrong x1.</figcaption>
</figure>

<figure style="margin:16px 0;">
  <img src="/images/riscv-bug3-repro.png" alt="SimVision waveform of the reproduced instance of bug 3" style="width:100%; border-radius:8px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Reproduced instance of bug #3 in SimVision. In the minimized test, x2 gets the sw's data 0xFFFFFD69 instead of the loaded value, since both addresses match in their low 6 bits.</figcaption>
</figure>

### Physical Design

#### Flow Completion

<figure style="margin:16px 0; text-align:center;">
  <img src="/images/riscv-syn-flow-summary.png" alt="Synthesis flow_summary.log with every step OK" style="width:100%; max-width:600px; border-radius:8px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Synthesis flow summary, every step completed OK</figcaption>
</figure>

<figure style="margin:16px 0; text-align:center;">
  <img src="/images/riscv-apr-flow-summary.png" alt="Place-and-route flow_summary.log with every step OK" style="width:100%; max-width:540px; border-radius:8px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Place-and-route flow summary, every step completed OK</figcaption>
</figure>

#### Signoff

<figure style="margin:16px 0; text-align:center;">
  <img src="/images/riscv-drc-clean.png" alt="Pegasus DRC results with 0 errors" style="width:100%; border-radius:8px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">DRC clean, 0 results (density checks waived)</figcaption>
</figure>

<figure style="margin:16px 0; text-align:center;">
  <img src="/images/riscv-lvs-final.png" alt="Final LVS results with only the 2 SRAM exclusion mismatches" style="width:100%; max-width:760px; border-radius:8px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Final LVS, no shorts, opens, or net mismatches, with only the 2 expected SRAM exclusion mismatches left</figcaption>
</figure>

#### Final Layout

<figure style="margin:16px 0; text-align:center;">
  <img src="/images/riscv-final-layout.png" alt="Final chip_top layout in Virtuoso" style="width:100%; border-radius:8px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Final chip_top layout in Virtuoso</figcaption>
</figure>

{% endraw %}
