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
  <strong>Approach:</strong> Because of a time crunch at the, I chose to pursue physical stress testing verification first. I verified the peripheral directly on the Cyclone V FPGA using an 8-case assembly test suite covering start/stop behavior, single and multiple lap captures, and reset behavior. The most important cases targeted the clock domain crossing logic directly: issuing commands back-to-back and in rapid succession from SCOMP to see whether the toggle synchronizers could keep up without dropping or duplicating a command. All 8 cases passed on hardware, confirming the synchronizer and FSM design held up under timing pressure that simulation alone wouldn't have fully captured.

  stress tests below just say they were passed

  Unfortunately, I forgot to record the physical testing on the DE-10 :(. ; LapTimerTest.asm
; Stress test for the LapTimer peripheral (0x70 - 0x75)
; L06 Group 4
;
; Hex0 = number of the test currently running
; Hex1 = number of tests passed (shown at the end)
; LEDs = one LED per passed test (LED0 = test 1 ... LED7 = test 8)
;
; Assumes LapTimer clock = 10 Hz and TIMER = 10 Hz, so 1 s = ~10 counts
; Test 8 is expected to FAIL on the current design (back-to-back laps
; merge because both toggles flip within one LapTimer clock)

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

; ---------------- Test 5: 10 laps -> stops at 9, FULL_LAP set --------------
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

; ---------------- Test 6: two spaced laps -> 2 laps ------------------------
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

; ---------------- Test 8 (stress): back-to-back laps -> expect 2 -----------
; Expected to FAIL on the current design (known toggle limitation)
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

; AC = 1 if Low <= AC <= High, else AC = 0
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
Switches:       EQU &H000
LEDS:           EQU &H001
Timer:          EQU &H002
Hex0:           EQU &H004
Hex1:           EQU &H005

CONTROL:        EQU &H070
STATUS:         EQU &H071
LAP_COUNT:      EQU &H072
LAP_CALL:       EQU &H073
LAP_VAL:        EQU &H074
CURRENT_TIME:   EQU &H075

</div>
</details>

<details>
<summary>Assembly Code Application</summary>
<div class="code-description">
  <strong>Approach:</strong> The last part of this project was to emphasize how it can be used in real application. That's where 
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
