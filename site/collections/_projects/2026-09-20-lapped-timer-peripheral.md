---
date: 2026-09-20
title: Lapped Timer Peripheral
subtitle: "ECE 2031: Digital Design Lab – VHDL & FPGA"
image: '/images/lapped-timer-board.jpg'
---

## Overview

For ECE 2031: Digital Design Lab, I designed a memory-mapped lap-timer peripheral in VHDL for the Simple Computer (SCOMP), a teaching CPU architecture, targeting a Cyclone V FPGA. The goal was to give SCOMP programs a hardware timer that could start, stop, record individual lap times, and report them back over the shared I/O bus, all without the CPU requiring polling or inhibiting the usage of the original timer.

## Technical Details

The peripheral uses a 6-register I/O interface so SCOMP instructions can control and read the timer like any other device on the bus. A control finite state machine (FSM) manages the timer's start, stop, lap-capture, and reset behavior, and a tri-state bus output lets the peripheral drive the shared SCOMP data bus only when addressed, so it coexists with the system's other I/O devices. Because the timer runs on its own clock domain separate from SCOMP's, every command crossing from the CPU into the timer had to be handled carefully to avoid metastability.

## Design Process

<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/styles/atom-one-dark.min.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/highlight.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/vhdl.min.js"></script>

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

<details>
<summary>Register Map</summary>
<div class="code-description">
  <strong>Approach:</strong> There were a couple goals that drove the design of the register map: keeping the design intuitive to use, efficient for time-based mapping, and not overdoing anything. This led to a 6-register design that I settled was the best option. Each register has one job, which keeps the assembly code simple. The four small registers (CONTROL, STATUS, LAP_COUNT, and LAP_CALL) only need the bottom 4 bits, and the two time registers (LAP_VAL and CURRENT_TIME) use the full 16 bits since time is stored in 16 bits. They all sit back to back at 0x70 to 0x75, which leaves 0x76 to 0x7F unused.
  <br><br>
  The peripheral is an extension to the current SCOMP Timer peripheral, which now lets the timer record the elapsed time whenever it's reset, like a stopwatch recording laps, before resetting the time value, and the user can retrieve the laps at will. The peripheral also resets the time without recording a lap whenever the time exceeds 0xFFFF. This lets the user record multiple times without manually recording and computing elapsed times in the assembly code, which is especially useful for tasks where the user has to record the time passed since a specific point in their program. The peripheral stores up to nine laps of sixteen bits each and takes up six I/O addresses for its registers.
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/lapped-timer-register-table.png" alt="Lap timer register addresses, names, and descriptions" style="width:100%; max-width:720px; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Register addresses and what each one does</figcaption>
  </figure>
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/lapped-timer-register-bits.png" alt="Lap timer register bit map" style="width:100%; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Bit layout of each register</figcaption>
  </figure>
  CONTROL (0x70) receives the commands from the user, starting the timer and incrementing time (RUN), resetting the timer and recording a new lap (GEN_RESET), and resetting the laps (LAP_RESET). STATUS (0x71) records the current state of the timer, which has four states. RUNNING means the timer is incrementing time and is generally the default state. NEW_LAP means a lap has been stored, and it gets set back to 0 once the lap is read. FULL_TIME means the timer has reached 0xFFFF and needs a hard reset, and FULL_LAP means all the laps have been filled and no more can be recorded.
  <br><br>
  LAP_COUNT (0x72) holds the number of currently stored laps, and since there are 9 max laps, it needs 4 bits. LAP_CALL (0x73) holds which lap the user wants to retrieve, which is also 4 bits for the same reason. LAP_VAL (0x74) then holds the time value of the lap picked in LAP_CALL, and since time is stored in 16 bits, it's 16 bits wide. Lastly, CURRENT_TIME (0x75) holds the current time being incremented on the timer, which is also 16 bits wide.
</div>
</details>

<details class="accordion-group">
<summary>VHDL Design</summary>
<div class="accordion-group-body">

<div class="code-description">
  <strong>Approach:</strong> The peripheral is entirely designed in VHDL on Quartus, and interfaces with SCOMP.vhd (the complete processor architecture file). When designing the VHDL for this peripheral, I heavily relied on my previous experience with VHDL, leading to finite state machine designs, lap arrays, and logic vectors to help the design. The design utilizes the IEEE standard library throughout and has the ports of chip select, data, clock, and resetn.
  <br><br>
  I utilize the 6 registers and make them into a state machine as well, however the way they are accessed are asynchronous to the laptimer clock, as they can be accessed by anytime from SCOMP, firing at 10 Mhz. Additionally, I add numerous helper variables that actively describe how the lap timer is working for the state machine, which will be described being accessed later. I also create time flags and variables to ...
</div>

<details>
<summary>Entity</summary>
<div class="code-description">
  <strong>Approach:</strong> describe the libraries and ports
</div>
<pre><code class="language-vhdl">LIBRARY IEEE;
LIBRARY LPM;
USE IEEE.STD_LOGIC_1164.ALL;
USE IEEE.STD_LOGIC_ARITH.ALL;
USE IEEE.STD_LOGIC_UNSIGNED.ALL;
USE LPM.LPM_COMPONENTS.ALL;

-- Lap timer peripheral for SCOMP
-- Timer that records the elapsed time as a lap every time it is reset
-- L06 Group 4
-- Carter B, Steven P, Nick C, James H, John Y

ENTITY LapTimer IS
	PORT (
		clock    : IN    STD_LOGIC;
		resetn   : IN    STD_LOGIC;
		io_addr  : IN    STD_LOGIC_VECTOR(10 DOWNTO 0);
		io_read  : IN    STD_LOGIC;	
		io_write : IN    STD_LOGIC;
		io_data  : INOUT STD_LOGIC_VECTOR(15 DOWNTO 0)
	);
END LapTimer;</code></pre>
</details>

<details>
<summary>Signals</summary>
<div class="code-description">
  <strong>Approach:</strong> describe the types, signals, and helper variables
</div>
<pre><code class="language-vhdl">ARCHITECTURE arch OF LapTimer IS
	TYPE REG_TYPE IS (ctrl, status, count, call, lap_val, cur_time, rsv);
	TYPE STATE_TYPE IS (stopped, running, lap, clear);
	TYPE LAP_ARRAY IS ARRAY (0 TO 8) OF STD_LOGIC_VECTOR(15 DOWNTO 0);

	-- Which register SCOMP is accessing, and timer state
	SIGNAL reg      : REG_TYPE;
	SIGNAL state    : STATE_TYPE;
	SIGNAL in_range : STD_LOGIC;

	-- Signals for the bus
	SIGNAL rd_en    : STD_LOGIC;
	SIGNAL wr_en    : STD_LOGIC;
	SIGNAL lap_rd   : STD_LOGIC;                      -- SCOMP is reading LAP_VAL
	SIGNAL out_data : STD_LOGIC_VECTOR(15 DOWNTO 0);
	SIGNAL run_bit  : STD_LOGIC;
	SIGNAL gen_tog  : STD_LOGIC;                      -- GEN_RESET request
	SIGNAL clr_tog  : STD_LOGIC;                      -- LAP_RESET request
	SIGNAL rd_tog   : STD_LOGIC;                      -- LAP_VAL was read
	SIGNAL lap_sel  : STD_LOGIC_VECTOR(3 DOWNTO 0);

	-- Syncing bus side signals
	SIGNAL run_s1, run_s2         : STD_LOGIC;
	SIGNAL gen_s1, gen_s2, gen_s3 : STD_LOGIC;
	SIGNAL clr_s1, clr_s2, clr_s3 : STD_LOGIC;
	SIGNAL rd_s1, rd_s2, rd_s3    : STD_LOGIC;
	SIGNAL gen_req, clr_req, rd_req : STD_LOGIC;
	SIGNAL gen_pend, clr_pend       : STD_LOGIC;

	-- Timer values, flags and lap storage
	SIGNAL time_cnt  : STD_LOGIC_VECTOR(15 DOWNTO 0);
	SIGNAL laps      : LAP_ARRAY;
	SIGNAL lap_cnt   : STD_LOGIC_VECTOR(3 DOWNTO 0);   -- 0 to 9
	SIGNAL lap_out   : STD_LOGIC_VECTOR(15 DOWNTO 0);
	SIGNAL new_lap   : STD_LOGIC;
	SIGNAL full_time : STD_LOGIC;
	SIGNAL full_lap  : STD_LOGIC;</code></pre>
</details>

<details>
<summary>Address Decode</summary>
<div class="code-description">
  <strong>Approach:</strong> Once in the actual block code, first I decipher the asynchronous logic, as in which register is being accessed. ..describe what happens
</div>
<pre><code class="language-vhdl">BEGIN
	-- 0x70 - 0x7F, low 4 bits pick register
	in_range &lt;= '1' WHEN io_addr(10 DOWNTO 4) = "0000111" ELSE '0';

	WITH io_addr(3 DOWNTO 0) SELECT
		reg &lt;= ctrl     WHEN "0000",  -- 0x70 CONTROL
		       status   WHEN "0001",  -- 0x71 STATUS
		       count    WHEN "0010",  -- 0x72 LAP_COUNT
		       call     WHEN "0011",  -- 0x73 LAP_CALL
		       lap_val  WHEN "0100",  -- 0x74 LAP_VAL
		       cur_time WHEN "0101",  -- 0x75 CURRENT_TIME
		       rsv      WHEN OTHERS;  -- 0x76 - 0x7F unused

	-- Only act when SCOMP is actually doing an IN or OUT
	rd_en  &lt;= io_read AND in_range;
	wr_en  &lt;= io_write AND in_range;
	lap_rd &lt;= '1' WHEN (rd_en = '1') AND (reg = lap_val) ELSE '0';

	-- Lap storage is full at 9
	full_lap &lt;= '1' WHEN lap_cnt = "1001" ELSE '0';

	-- Selected lap, 0 if that lap hasnt been stored
	lap_out &lt;= laps(CONV_INTEGER(lap_sel)) WHEN (lap_sel &lt; lap_cnt) ELSE
	           x"0000";</code></pre>
</details>

<details>
<summary>Bus Output</summary>
<div class="code-description">
  <strong>Approach:</strong> talk about lmp_bustri
</div>
<pre><code class="language-vhdl">	-- what goes on the bus
	WITH reg SELECT
		out_data &lt;= ("000000000000000" &amp; run_bit)                          WHEN ctrl,     -- commands read back as 0
		            ("000000000000" &amp; full_lap &amp; full_time &amp; new_lap &amp; run_s2) WHEN status,
		            ("000000000000" &amp; lap_cnt)                             WHEN count,
		            ("000000000000" &amp; lap_sel)                             WHEN call,
		            lap_out                                                WHEN lap_val,
		            time_cnt                                               WHEN cur_time,
		            x"0000"                                                WHEN OTHERS;

	-- Drive io_data only during our own IN
	io_bus: lpm_bustri
	GENERIC MAP (
		lpm_width =&gt; 16
	)
	PORT MAP (
		data     =&gt; out_data,
		enabledt =&gt; rd_en,
		tridata  =&gt; io_data
	);</code></pre>
</details>

<details>
<summary>Write Latch</summary>
<div class="code-description">
  <strong>Approach:</strong> describe how writes from SCOMP get latched
</div>
<pre><code class="language-vhdl">	-- Latch writes from SCOMP on the rising edge of write
	PROCESS (wr_en, resetn)
	BEGIN
		IF (resetn = '0') THEN
			run_bit &lt;= '0';
			gen_tog &lt;= '0';
			clr_tog &lt;= '0';
			lap_sel &lt;= "0000";
		ELSIF (RISING_EDGE(wr_en)) THEN
			CASE reg IS
				WHEN ctrl =&gt;
					run_bit &lt;= io_data(0);           -- RUN: 1 = run, 0 = pause
					IF (io_data(1) = '1') THEN
						gen_tog &lt;= NOT gen_tog;       -- GEN_RESET: record lap + reset time
					END IF;
					IF (io_data(2) = '1') THEN
						clr_tog &lt;= NOT clr_tog;       -- LAP_RESET: clear stored laps
					END IF;
				WHEN call =&gt;
					lap_sel &lt;= io_data(3 DOWNTO 0);
				WHEN OTHERS =&gt;
					NULL;
			END CASE;
		END IF;
	END PROCESS;</code></pre>
</details>

<details>
<summary>Read Toggle and Request Detection</summary>
<div class="code-description">
  <strong>Approach:</strong> describe the toggles and edge detection
</div>
<pre><code class="language-vhdl">	-- Flip a toggle when SCOMP finishes reading LAP_VAL (clears NEW_LAP)
	PROCESS (lap_rd, resetn)
	BEGIN
		IF (resetn = '0') THEN
			rd_tog &lt;= '0';
		ELSIF (FALLING_EDGE(lap_rd)) THEN
			rd_tog &lt;= NOT rd_tog;
		END IF;
	END PROCESS;

	-- A request is new when the synced toggle changes
	gen_req &lt;= '1' WHEN (gen_s2 /= gen_s3) ELSE '0';
	clr_req &lt;= '1' WHEN (clr_s2 /= clr_s3) ELSE '0';
	rd_req  &lt;= '1' WHEN (rd_s2 /= rd_s3) ELSE '0';</code></pre>
</details>

<details>
<summary>Timer State Machine</summary>
<div class="code-description">
  <strong>Approach:</strong> then talk about the sequential code
</div>
<pre><code class="language-vhdl">	-- Timer state machine
	PROCESS (clock, resetn)
	BEGIN
		IF (resetn = '0') THEN
			state     &lt;= stopped;
			run_s1    &lt;= '0';
			run_s2    &lt;= '0';
			gen_s1    &lt;= '0';
			gen_s2    &lt;= '0';
			gen_s3    &lt;= '0';
			clr_s1    &lt;= '0';
			clr_s2    &lt;= '0';
			clr_s3    &lt;= '0';
			rd_s1     &lt;= '0';
			rd_s2     &lt;= '0';
			rd_s3     &lt;= '0';
			gen_pend  &lt;= '0';
			clr_pend  &lt;= '0';
			time_cnt  &lt;= x"0000";
			laps      &lt;= (OTHERS =&gt; x"0000");
			lap_cnt   &lt;= "0000";
			new_lap   &lt;= '0';
			full_time &lt;= '0';

		ELSIF (RISING_EDGE(clock)) THEN
			-- sync
			run_s1 &lt;= run_bit;
			run_s2 &lt;= run_s1;
			gen_s1 &lt;= gen_tog;
			gen_s2 &lt;= gen_s1;
			gen_s3 &lt;= gen_s2;
			clr_s1 &lt;= clr_tog;
			clr_s2 &lt;= clr_s1;
			clr_s3 &lt;= clr_s2;
			rd_s1  &lt;= rd_tog;
			rd_s2  &lt;= rd_s1;
			rd_s3  &lt;= rd_s2;

			-- lap was read, so it isnt new anymore
			IF (rd_req = '1') THEN
				new_lap &lt;= '0';
			END IF;

			CASE state IS
				WHEN stopped =&gt;
					IF (clr_pend = '1') THEN
						state &lt;= clear;
					ELSIF (gen_pend = '1') THEN
						state &lt;= lap;
					ELSIF (run_s2 = '1') THEN
						state &lt;= running;
					END IF;

				WHEN running =&gt;
					-- at max time, go back to 0 without a lap
					IF (time_cnt = x"FFFF") THEN
						time_cnt  &lt;= x"0000";
						full_time &lt;= '1';
					ELSE
						time_cnt &lt;= time_cnt + 1;
					END IF;

					IF (clr_pend = '1') THEN
						state &lt;= clear;
					ELSIF (gen_pend = '1') THEN
						state &lt;= lap;
					ELSIF (run_s2 = '0') THEN
						state &lt;= stopped;
					END IF;

				WHEN lap =&gt;
					-- GEN_RESET: save elapsed time as a lap, then reset time
					IF (full_lap = '0') THEN
						laps(CONV_INTEGER(lap_cnt)) &lt;= time_cnt;
						lap_cnt &lt;= lap_cnt + 1;
						new_lap &lt;= '1';
					END IF;
					time_cnt  &lt;= x"0000";
					full_time &lt;= '0';
					gen_pend  &lt;= '0';

					IF (run_s2 = '1') THEN
						state &lt;= running;
					ELSE
						state &lt;= stopped;
					END IF;

				WHEN clear =&gt;
					-- LAP_RESET: erase stored laps
					laps     &lt;= (OTHERS =&gt; x"0000");
					lap_cnt  &lt;= "0000";
					new_lap  &lt;= '0';
					clr_pend &lt;= '0';

					IF (run_s2 = '1') THEN
						time_cnt &lt;= time_cnt + 1;
						state &lt;= running;
					ELSE
						state &lt;= stopped;
					END IF;

				WHEN OTHERS =&gt;
					state &lt;= stopped;
			END CASE;

			-- save new requests so none get lost while busy
			IF (gen_req = '1') THEN
				gen_pend &lt;= '1';
			END IF;
			IF (clr_req = '1') THEN
				clr_pend &lt;= '1';
			END IF;
		END IF;
	END PROCESS;

END arch;</code></pre>
</details>

</div>
</details>

<details>
<summary>Stress Testing</summary>
<div class="code-description">
  <strong>Approach:</strong> Rather than relying on simulation alone, I verified the peripheral directly on the Cyclone V FPGA using an 8-case assembly test suite covering start/stop behavior, single and multiple lap captures, and reset behavior. The most important cases targeted the clock domain crossing logic directly: issuing commands back-to-back and in rapid succession from SCOMP to see whether the toggle synchronizers could keep up without dropping or duplicating a command. All 8 cases passed on hardware, confirming the synchronizer and FSM design held up under timing pressure that simulation alone wouldn't have fully captured.
</div>
</details>

<details>
<summary>Assembly Code Application</summary>
<div class="code-description">
  <strong>Approach:</strong> From SCOMP's side, the timer looks like any other memory-mapped device: assembly programs drive it entirely through IN and OUT instructions addressed to its registers, with no special-cased hardware support needed in the CPU. A typical lap-timing routine writes a start command to the control register, periodically issues a lap-capture command to snapshot the current time, and reads back stored lap values through the time and lap registers once the run is stopped. Each of the 8 hardware test cases was written as its own short SCOMP assembly program exercising a specific sequence of these commands, which doubled as both the verification suite and a working example of how a real program would use the peripheral.
</div>
</details>

</div>

<script>document.addEventListener('DOMContentLoaded', function() { hljs.highlightAll(); });</script>

## Outcome

<figure style="margin:16px 0; text-align:center;">
  <div style="position:relative; width:100%; padding-bottom:56.25%; height:0; overflow:hidden; border-radius:8px; border:1px solid #30363d;">
    <iframe src="https://www.youtube.com/embed/4KFStB7iOlQ" title="Lap Timer Peripheral demo" style="position:absolute; top:0; left:0; width:100%; height:100%; border:0;" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
  </div>
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Demo of the lap timer peripheral running on the FPGA</figcaption>
</figure>
