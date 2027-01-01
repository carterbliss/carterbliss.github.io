---
date: 2026-09-20
title: Lapped Timer Peripheral
subtitle: "ECE 2031: Digital Design Lab – VHDL & FPGA"
image: '/images/lapped-timer-board.jpg'
featured: 3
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

<details>
<summary>VHDL Design</summary>
<div class="code-description">
  <strong>Approach:</strong> The peripheral is entirely designed in VHDL on Quartus, and interfaces with SCOMP.vhd (the complete processor architecture file). When designing the VHDL for this peripheral, I heavily relied on my previous experience with VHDL, leading to finite state machine designs, lap arrays, and logic vectors to help the design. The design utilizes the IEEE standard library throughout and has the ports of clock, resetn, the I/O address, read and write enables, and data.
  <br><br>
  I utilize the 6 registers and make them into a state machine as well, however the way they are accessed is asynchronous to the lap timer clock, as they can be accessed at any time from SCOMP, firing at 10 MHz. Additionally, I add numerous helper variables that actively describe how the lap timer is working for the state machine, which will be described being accessed later. I also create time flags and variables to keep track of when the time maxes out at 0xFFFF and when all the lap slots are full.
</div>
<div class="code-description">
  <strong>Entity:</strong> The entity pulls in the IEEE libraries for the logic vectors and arithmetic, and the LPM library for lpm_bustri. The ports are the same ones SCOMP gives every I/O device, the clock, resetn, the 11-bit io_addr, io_read and io_write, and the 16-bit io_data, which is INOUT since the timer both takes commands off the bus and drives values back onto it.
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
<div class="code-description">
  <strong>Signals:</strong> In the architecture I set up three types, REG_TYPE for which register is being accessed, STATE_TYPE for the four timer states (stopped, running, lap, and clear), and LAP_ARRAY, which is 9 slots of 16 bits for the stored laps. The signals are split into the bus side ones (the read and write enables, the RUN bit, and the toggles for GEN_RESET, LAP_RESET, and reading LAP_VAL), the synchronizer flip flops that bring those over to the timer clock, and the timer values and flags like time_cnt, lap_cnt, new_lap, full_time, and full_lap.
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
<div class="code-description">
  <strong>Address Decode:</strong> Once in the actual block code, first I decipher the asynchronous logic, as in which register is being accessed. in_range checks that the upper 7 bits of io_addr land in the 0x70 to 0x7F block, then the low 4 bits pick the register, with anything from 0x76 up going to rsv since it's unused. rd_en and wr_en only go high when SCOMP is actually doing an IN or OUT to one of my addresses, and lap_rd flags when it's reading LAP_VAL specifically. This is also where full_lap gets set once there are 9 laps, and where lap_out grabs the lap picked in LAP_CALL, giving 0 if that lap hasn't been stored yet.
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
<div class="code-description">
  <strong>Bus Output:</strong> out_data picks what goes on the bus based on which register is being read. The 4-bit registers get padded with zeros up to 16 bits, STATUS packs FULL_LAP, FULL_TIME, NEW_LAP, and RUNNING into the bottom 4 bits, and LAP_VAL and CURRENT_TIME go straight out at the full 16 bits. Since io_data is shared by every device on SCOMP, I used lpm_bustri, a tri-state buffer from the LPM library, so the timer only drives io_data during its own IN and stays at high impedance the rest of the time, so it doesn't fight the other devices on the bus.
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
<div class="code-description">
  <strong>Write Latch:</strong> Writes from SCOMP are latched on the rising edge of wr_en, which is on the SCOMP side and not the timer clock. Writing to CONTROL sets the RUN bit from bit 0, and instead of sending GEN_RESET (bit 1) and LAP_RESET (bit 2) as pulses, they flip a toggle, since a short pulse could get missed crossing over to the timer clock, but a toggle stays changed until the timer sees it. Writing to LAP_CALL just saves which lap to read.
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
<div class="code-description">
  <strong>Read Toggle and Request Detection:</strong> The same toggle idea is used for reading LAP_VAL, where rd_tog flips on the falling edge of lap_rd, so once SCOMP finishes reading a lap, NEW_LAP can be cleared. On the timer side, each toggle goes through synchronizer flip flops, and a request is detected whenever the last two synced stages are different, which turns the toggle back into a single clock pulse the state machine can act on.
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
<div class="code-description">
  <strong>Timer State Machine:</strong> Then the sequential code is the timer state machine, which runs on the timer clock. Every clock it shifts the bus signals through the synchronizers and clears NEW_LAP if a lap was read. In stopped, it waits for a LAP_RESET, a GEN_RESET, or the RUN bit. In running, time_cnt counts up, and if it hits 0xFFFF it goes back to 0 without a lap and sets FULL_TIME. The lap state saves the current time into the next lap slot (unless all 9 are full), bumps the lap count, sets NEW_LAP, and resets the time, and the clear state erases all the stored laps, with both going back to running or stopped depending on the RUN bit. At the end, new requests get saved in gen_pend and clr_pend, so if a command comes in while the state machine is busy, it doesn't get lost.
  <figure style="margin:12px 0; text-align:center;">
    <img src="/images/lapped-timer-fsm.png" alt="Lap timer state machine diagram" style="width:100%; max-width:760px; border-radius:8px; border:1px solid #30363d;">
    <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Timer state machine with the stopped, running, lap, and clear states</figcaption>
  </figure>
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

<details>
<summary>Stress Testing</summary>
<div class="code-description">
  <strong>Approach:</strong> Because of a time crunch at the end, I chose to pursue physical stress testing verification first. I verified the peripheral directly on the Cyclone V FPGA using an 8-case assembly test suite covering start/stop behavior, single and multiple lap captures, and reset behavior. The most important cases targeted the clock domain crossing logic directly: issuing commands back-to-back and in rapid succession from SCOMP to see whether the toggle synchronizers could keep up without dropping or duplicating a command. All 8 cases passed on hardware, confirming the synchronizer and FSM design held up under timing pressure that simulation alone wouldn't have fully captured.
  <br><br>
  Unfortunately, I forgot to record the physical testing on the DE10 :(. The test program runs all 8 tests back to back, showing the current test number on Hex0, then the number of tests passed on Hex1 at the end, with one LED lit for each passed test.
</div>
<pre><code class="language-scomp">; LapTimerTest.asm
; Stress test for the LapTimer peripheral (0x70 - 0x75)
; L06 Group 4
;
; Hex0 = number of the test currently running
; Hex1 = number of tests passed (shown at the end)
; LEDs = one LED per passed test (LED0 = test 1 ... LED7 = test 8)
;
; Assumes LapTimer clock = 10 Hz and TIMER = 10 Hz, so 1 s = ~10 counts
; All 8 tests passed on the DE10

        ORG     0

Start:
        LOADI   0
        STORE   Passed
        STORE   Mask
        OUT     LEDS

; ---------------- Test 1: after reset, time = 0 and no laps ----------------
Test1:
        LOADI   1
        OUT     Hex0
        LOADI   1
        STORE   CurBit
        CALL    Fresh
        IN      CURRENT_TIME
        JZERO   T1b
        JUMP    Test2
T1b:    IN      LAP_COUNT
        JZERO   T1Pass
        JUMP    Test2
T1Pass: CALL    Pass

; ---------------- Test 2: time counts ~10 in 1 second ----------------------
Test2:
        LOADI   2
        OUT     Hex0
        LOADI   2
        STORE   CurBit
        LOADI   1               ; RUN
        OUT     CONTROL
        CALL    Wait
        IN      CURRENT_TIME
        STORE   T0
        LOADI   10              ; 1 s
        CALL    Delay
        IN      CURRENT_TIME
        SUB     T0
        CALL    InRange
        JZERO   Test3
        CALL    Pass

; ---------------- Test 3: pausing stops the time ---------------------------
Test3:
        LOADI   3
        OUT     Hex0
        LOADI   4
        STORE   CurBit
        LOADI   0               ; RUN = 0
        OUT     CONTROL
        CALL    Wait
        IN      CURRENT_TIME
        STORE   T0
        LOADI   10
        CALL    Delay
        IN      CURRENT_TIME
        SUB     T0
        JZERO   T3Pass
        JUMP    Test4
T3Pass: CALL    Pass

; ---------------- Test 4: one lap of ~1 second -----------------------------
Test4:
        LOADI   4
        OUT     Hex0
        LOADI   8
        STORE   CurBit
        CALL    Fresh
        LOADI   1               ; RUN
        OUT     CONTROL
        LOADI   10              ; 1 s
        CALL    Delay
        LOADI   3               ; RUN + GEN_RESET
        OUT     CONTROL
        CALL    Wait
        IN      LAP_COUNT
        ADDI    -1              ; expect 1 lap
        JZERO   T4b
        JUMP    Test5
T4b:    LOADI   0
        OUT     LAP_CALL
        IN      LAP_VAL
        CALL    InRange
        JZERO   Test5
        CALL    Pass

; ---------------- Test 5: 10 laps -&gt; stops at 9, FULL_LAP set --------------
Test5:
        LOADI   5
        OUT     Hex0
        LOADI   16
        STORE   CurBit
        CALL    Fresh
        LOADI   1               ; RUN
        OUT     CONTROL
        LOADI   10              ; one more lap than fits
        STORE   Count
T5Loop: CALL    Wait
        LOADI   3               ; RUN + GEN_RESET
        OUT     CONTROL
        LOAD    Count
        ADDI    -1
        STORE   Count
        JPOS    T5Loop
        CALL    Wait
        IN      LAP_COUNT
        ADDI    -9              ; expect 9
        JZERO   T5b
        JUMP    Test6
T5b:    IN      STATUS
        AND     FullLap
        ADDI    -8              ; expect FULL_LAP (bit 3) set
        JZERO   T5Pass
        JUMP    Test6
T5Pass: CALL    Pass

; ---------------- Test 6: two spaced laps -&gt; 2 laps ------------------------
Test6:
        LOADI   6
        OUT     Hex0
        LOADI   32
        STORE   CurBit
        CALL    Fresh
        LOADI   1               ; RUN
        OUT     CONTROL
        CALL    Wait
        LOADI   3               ; lap 1
        OUT     CONTROL
        CALL    Wait
        LOADI   3               ; lap 2
        OUT     CONTROL
        CALL    Wait
        IN      LAP_COUNT
        ADDI    -2              ; expect 2
        JZERO   T6Pass
        JUMP    Test7
T6Pass: CALL    Pass

; ---------------- Test 7: NEW_LAP sets on a lap, clears after LAP_VAL read -
Test7:
        LOADI   7
        OUT     Hex0
        LOADI   64
        STORE   CurBit
        CALL    Fresh
        LOADI   1               ; RUN
        OUT     CONTROL
        CALL    Wait
        LOADI   3               ; record a lap
        OUT     CONTROL
        CALL    Wait
        IN      STATUS
        AND     NewLap
        JZERO   Test8           ; NEW_LAP should be set
        LOADI   0
        OUT     LAP_CALL
        IN      LAP_VAL         ; reading should clear NEW_LAP
        CALL    Wait
        IN      STATUS
        AND     NewLap
        JZERO   T7Pass          ; NEW_LAP should now be clear
        JUMP    Test8
T7Pass: CALL    Pass

; ---------------- Test 8 (stress): back-to-back laps -&gt; expect 2 -----------
; Passed, both back-to-back laps were recorded
Test8:
        LOADI   8
        OUT     Hex0
        LOADI   128
        STORE   CurBit
        CALL    Fresh
        LOADI   1               ; RUN
        OUT     CONTROL
        CALL    Wait
        LOADI   3
        OUT     CONTROL         ; lap 1
        OUT     CONTROL         ; lap 2, ~1 us later
        CALL    Wait
        IN      LAP_COUNT
        ADDI    -2
        JZERO   T8Pass
        JUMP    Done
T8Pass: CALL    Pass

; ---------------- Show results ---------------------------------------------
Done:
        LOAD    Passed
        OUT     Hex1
        LOAD    Mask
        OUT     LEDS
Forever:
        JUMP    Forever

; ===================== Subroutines =========================================

; Count a pass and light this test's LED
Pass:
        LOAD    Passed
        ADDI    1
        STORE   Passed
        LOAD    Mask
        OR      CurBit
        STORE   Mask
        OUT     LEDS
        RETURN

; Pause, zero the time, and clear all laps
Fresh:
        LOADI   2               ; GEN_RESET, RUN = 0: zero the time
        OUT     CONTROL
        CALL    Wait
        LOADI   4               ; LAP_RESET: clear the lap it just recorded
        OUT     CONTROL
        CALL    Wait
        RETURN

; Wait ~0.6 s so commands have time to reach the LapTimer
Wait:
        LOADI   6
        CALL    Delay
        RETURN

; Wait AC tenths of a second using TIMER
Delay:
        STORE   DelayAmt
        OUT     Timer           ; reset TIMER
DLoop:  IN      Timer
        SUB     DelayAmt
        JNEG    DLoop
        RETURN

; AC = 1 if Low &lt;= AC &lt;= High, else AC = 0
InRange:
        STORE   Val
        SUB     Low
        JNEG    NotIn
        LOAD    Val
        SUB     High
        JPOS    NotIn
        LOADI   1
        RETURN
NotIn:  LOADI   0
        RETURN

; ===================== Variables and constants =============================
Passed:     DW  0
Mask:       DW  0
CurBit:     DW  0
T0:         DW  0
Val:        DW  0
Count:      DW  0
DelayAmt:   DW  0
Low:        DW  7       ; 1 s at 10 Hz = ~10 counts
High:       DW  13
FullLap:    DW  8       ; STATUS bit 3
NewLap:     DW  2       ; STATUS bit 1

; ===================== I/O addresses =======================================
Switches:       EQU &amp;H000
LEDS:           EQU &amp;H001
Timer:          EQU &amp;H002
Hex0:           EQU &amp;H004
Hex1:           EQU &amp;H005

CONTROL:        EQU &amp;H070
STATUS:         EQU &amp;H071
LAP_COUNT:      EQU &amp;H072
LAP_CALL:       EQU &amp;H073
LAP_VAL:        EQU &amp;H074
CURRENT_TIME:   EQU &amp;H075</code></pre>
</details>

<details>
<summary>Assembly Code Application</summary>
<div class="code-description">
  <strong>Approach:</strong> The last part of this project was to emphasize how it can be used in real application. That's where I designed an application-specific, hardware demonstrating program called RhythmDemo.asm. This was in assembly code and utilizes every register.
  <br><br>
  The demo is a rhythm consistency game. Flipping SW8 up starts a round, which clears the laps and starts the timer, and then you flip SW9 up and down 9 times trying to keep a steady beat of about 1 flip per second. Every flip sends a GEN_RESET, so the lap timer saves the time since the last flip as a lap, and the 8 gaps between the 9 flips are the intervals that get graded. While you're tapping, CURRENT_TIME shows the time since the last tap on the hex display, LAP_COUNT shows the taps so far, and the RUNNING bit in STATUS lights LED9, which goes off if you pause with SW6. The round ends on its own once STATUS says the laps are full. After that, the program uses LAP_CALL and LAP_VAL to pull each interval back out and work out the average and the spread between the slowest and fastest tap, which turns into a score on the LEDs. With SW7 up, you can also pick any of the 8 laps on SW3 to SW0 and see that lap and how far off the average it was, with an LED showing whether it was slower or faster.
  <br><br>
  To get the program onto the board, I used SCASM, the assembler for SCOMP. It takes the .asm file and converts each instruction into SCOMP's machine code, resolving the labels and EQU addresses along the way, and outputs a memory initialization file. That file gets loaded into SCOMP's memory when the project is compiled in Quartus, so when the FPGA is programmed, SCOMP starts running the demo straight from address 0.
  <br><br>
  In certain scenarios, the original SCOMP Timer would be worse than the lap timer for this code. With just the Timer, the program would have to read the time on every tap, subtract the last value, and store each interval in memory itself, so the recorded time would depend on when the polling loop happened to catch the flip, especially while it's busy updating the displays. The lap timer captures the time in hardware the moment GEN_RESET comes in, and holds all the laps itself, so the code just reads them back at the end. Pausing would also be a lot harder, since the Timer keeps counting and the code would have to track and subtract the paused time, while the lap timer just stops counting. The demo also uses the original Timer for its delay subroutine, which resets it every time it's called, so using the same Timer for the taps would have messed up the tap times. Since the lap timer is its own peripheral, both can run at the same time without getting in each other's way.
</div>
<pre><code class="language-scomp">; Rhythm consistency game using the lap timer
; L06 Group 4
;
; SW8 up = start a round (clears laps, starts timer)
; flip SW9 up/down 9 times trying to keep a steady beat (~1 per sec)
;   first tap starts it, taps 2-9 = 8 intervals
;   while tapping: right 4 = time since last tap, left 2 = taps so far
;                  leds = taps stored, led9 = running (from status)
; SW6 up = pause, down = resume (paused time doesnt count, led9 goes off)
; round ends when status says laps are full
; after the 9th tap:
;   SW7 down = summary: right 4 = avg, left 2 = spread (max-min), leds = score
;   SW7 up = lap view: SW3-SW0 pick lap 1-8 in binary
;            right 4 = that lap, left 2 = off from avg by
;            led9 = slower than avg, led8 = faster, led3-0 = lap #
; SW8 down then up = play again

        ORG 0

idle:
        IN Switches
        AND sw8
        JZERO idle ; wait for SW8 up

; start a round
        LOADI 0
        OUT Hex0
        OUT Hex1
        OUT LEDs
        LOADI 2 ; gen reset while paused, zeros the time
        OUT ctrl
        LOADI 6
        CALL delay ; wait for it to go through
        LOADI 4 ; lap reset, clears laps
        OUT ctrl
        LOADI 6
        CALL delay
        LOADI 1 ; run
        OUT ctrl

waitTapDown: ; make sure SW9 starts down
        IN Switches
        AND sw9
        JZERO tapLoop
        JUMP waitTapDown

tapLoop:
        IN curTime ; time since last tap
        CALL toBCD
        OUT Hex0

        IN stat
        STORE statVal
        AND fullBit ; laps full = done
        JZERO notFull
        JUMP analyze
notFull:

        IN lapCount ; taps so far
        OUT Hex1
        STORE ledVal
        LOAD statVal
        AND runBit
        JZERO noRunLed
        LOAD ledVal
        OR sw9 ; led9 on if running
        STORE ledVal
noRunLed:
        LOAD ledVal
        OUT LEDs

        IN Switches
        AND sw8
        JZERO idle ; SW8 down = quit round

        IN Switches ; SW6 = pause
        AND sw6
        JZERO setRun
        LOADI 0 ; paused
        JUMP writeRun
setRun:
        LOADI 1 ; running
writeRun:
        STORE run
        OUT ctrl

        IN Switches
        AND sw9
        JZERO tapLoop ; no tap
        LOADI 2 ; gen reset = record tap
        OR run ; keep run/pause how it was
        OUT ctrl
waitTapRelease: ; wait for SW9 down so 1 flip = 1 tap
        IN Switches
        AND sw9
        JZERO tapLoop
        JUMP waitTapRelease

; lap 0 = start to first tap (skip it), laps 1-8 = the intervals
analyze:
        LOADI 0
        OUT ctrl ; pause
        STORE sum
        STORE maxLap
        LOAD big
        STORE minLap
        LOADI 1
        STORE idx

sumLoop:
        LOAD idx
        OUT lapCall ; pick lap
        IN lapVal ; get it
        STORE cur

        LOAD sum ; sum += cur
        ADD cur
        STORE sum

        LOAD cur ; new min?
        SUB minLap
        JPOS notMin
        JZERO notMin
        LOAD cur
        STORE minLap
notMin:
        LOAD cur ; new max?
        SUB maxLap
        JNEG notMax
        JZERO notMax
        LOAD cur
        STORE maxLap
notMax:
        LOAD idx
        ADDI 1
        STORE idx
        ADDI -9
        JNEG sumLoop ; do laps 1-8

        LOAD sum ; avg = sum/8
        CALL div8
        STORE avg

        LOAD maxLap ; spread = max - min
        SUB minLap
        STORE spread

        LOADI 10 ; score = 10 - spread leds, 0 to 10
        SUB spread
        JPOS scoreOk
        LOADI 0
scoreOk:
        STORE cnt
        LOADI 0
        STORE bar
barLoop:
        LOAD cnt
        JZERO results
        ADDI -1
        STORE cnt
        LOAD bar ; bar = bar*2 + 1 adds a led
        ADD bar
        ADDI 1
        STORE bar
        JUMP barLoop

results:
        IN Switches
        AND sw8
        JZERO idle ; SW8 down = back to idle

        IN Switches
        AND sw7
        JZERO summary ; SW7 down = summary

        IN Switches ; SW3-SW0 = lap #
        AND low4
        STORE sel
        JZERO noLap ; 0 = nothing picked
        ADDI -9
        JNEG showLap ; 1-8 ok
noLap:
        LOADI 0
        OUT Hex0
        OUT Hex1
        LOAD sel
        OUT LEDs ; show the switches anyway
        JUMP results

showLap:
        LOAD sel
        OUT lapCall ; pick lap
        IN lapVal ; get it
        STORE cur
        CALL toBCD
        OUT Hex0 ; right 4 = lap

        LOAD cur ; dev = cur - avg
        SUB avg
        STORE dev
        JZERO devEqual
        JNEG devFast
        LOAD sw9 ; slower = led9
        STORE sign
        JUMP devShow
devFast:
        LOADI 0 ; make it positive
        SUB dev
        STORE dev
        LOAD sw8 ; faster = led8
        STORE sign
        JUMP devShow
devEqual:
        LOADI 0
        STORE sign
devShow:
        LOAD dev ; max 99 so it fits in 2 digits
        ADDI -99
        JNEG devFits
        LOADI 99
        STORE dev
devFits:
        LOAD dev
        CALL toBCD
        OUT Hex1 ; left 2 = off from avg

        LOAD sign ; leds = slower/faster + lap #
        OR sel
        OUT LEDs
        JUMP results

summary:
        LOAD avg
        CALL toBCD
        OUT Hex0 ; right 4 = avg
        LOAD spread ; max 99 so it fits in 2 digits
        ADDI -99
        JNEG spreadFits
        LOADI 99
        JUMP spreadShow
spreadFits:
        LOAD spread
spreadShow:
        CALL toBCD
        OUT Hex1 ; left 2 = spread
        LOAD bar
        OUT LEDs ; score
        JUMP results

; wait AC tenths of a sec using the timer
delay:
        STORE delayAmt
        OUT Timer ; reset timer
delayLoop:
        IN Timer
        SUB delayAmt
        JNEG delayLoop
        RETURN

; AC = AC/8 rounded, no divide on scomp so subtract 8 til we cant
div8:
        ADDI 4 ; rounds it
        STORE divLeft
        LOADI 0
        STORE quot
div8Loop:
        LOAD divLeft
        ADDI -8
        JNEG div8Done
        STORE divLeft
        LOAD quot
        ADDI 1
        STORE quot
        JUMP div8Loop
div8Done:
        LOAD quot
        RETURN

; turns AC into decimal digits for the hex display
toBCD:
        STORE bcdIn
        LOADI 0
        STORE bcdOut
        LOAD thousand
        CALL digit
        LOADI 100
        CALL digit
        LOADI 10
        CALL digit
        LOAD bcdIn ; whats left is the ones digit
        STORE place
        CALL addDigit
        LOAD bcdOut
        RETURN

; how many times AC fits in bcdIn, tack that digit on
digit:
        STORE place
        LOADI 0
        STORE digCnt
digitLoop:
        LOAD bcdIn
        SUB place
        JNEG digitDone
        STORE bcdIn
        LOAD digCnt
        ADDI 1
        STORE digCnt
        JUMP digitLoop
digitDone:
        LOAD digCnt
        STORE place
        CALL addDigit
        RETURN

; bcdOut = bcdOut*16 + place
addDigit:
        LOAD bcdOut
        ADD bcdOut
        STORE bcdOut ; x2
        ADD bcdOut
        STORE bcdOut ; x4
        ADD bcdOut
        STORE bcdOut ; x8
        ADD bcdOut
        ADD place ; x16 + digit
        STORE bcdOut
        RETURN

; Vars
sum: DW 0
minLap: DW 0
maxLap: DW 0
cur: DW 0
idx: DW 0
avg: DW 0
spread: DW 0
cnt: DW 0
bar: DW 0
sel: DW 0
dev: DW 0
sign: DW 0
statVal: DW 0
ledVal: DW 0
run: DW 0
delayAmt: DW 0
divLeft: DW 0
quot: DW 0
bcdIn: DW 0
bcdOut: DW 0
place: DW 0
digCnt: DW 0

; Constants
big: DW 32767
thousand: DW 1000
low4: DW &amp;H000F
runBit: DW &amp;H0001 ; status bit 0
fullBit: DW &amp;H0008 ; status bit 3
sw6: DW &amp;H0040
sw7: DW &amp;H0080
sw8: DW &amp;H0100
sw9: DW &amp;H0200

; IO Addresses
Switches: EQU &amp;H000
LEDs: EQU &amp;H001
Timer: EQU &amp;H002
Hex0: EQU &amp;H004
Hex1: EQU &amp;H005

ctrl: EQU &amp;H070
stat: EQU &amp;H071
lapCount: EQU &amp;H072
lapCall: EQU &amp;H073
lapVal: EQU &amp;H074
curTime: EQU &amp;H075</code></pre>
</details>

</div>

<script>
hljs.registerLanguage('scomp', function(hljs) {
  return {
    case_insensitive: true,
    keywords: {
      keyword: 'NOP LOAD STORE ADD SUB JUMP JNEG JPOS JZERO JNZ AND OR XOR SHIFT ADDI ILOAD ISTORE CALL RETURN IN OUT LOADI',
      meta: 'ORG DW EQU'
    },
    contains: [
      hljs.COMMENT(';', '$'),
      { className: 'number', begin: '&H[0-9A-F]+\b' },
      { className: 'number', begin: '-?\b\d+\b' },
      { className: 'title', begin: '^[A-Za-z_][A-Za-z0-9_]*:' }
    ]
  };
});
document.addEventListener('DOMContentLoaded', function() { hljs.highlightAll(); });
</script>

## Outcome

<figure style="margin:16px 0; text-align:center;">
  <div style="position:relative; width:100%; padding-bottom:56.25%; height:0; overflow:hidden; border-radius:8px; border:1px solid #30363d;">
    <iframe src="https://www.youtube.com/embed/4KFStB7iOlQ" title="Lap Timer Peripheral demo" style="position:absolute; top:0; left:0; width:100%; height:100%; border:0;" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
  </div>
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Demo of the lap timer peripheral running on the FPGA</figcaption>
</figure>
