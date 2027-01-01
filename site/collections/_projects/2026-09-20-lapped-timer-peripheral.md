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
<summary>Stress Testing</summary>
<div class="code-description">
  <strong>Approach:</strong> Rather than relying on simulation alone, I verified the peripheral directly on the Cyclone V FPGA using an 8-case assembly test suite covering start/stop behavior, single and multiple lap captures, and reset behavior. The most important cases targeted the clock domain crossing logic directly: issuing commands back-to-back and in rapid succession from SCOMP to see whether the toggle synchronizers could keep up without dropping or duplicating a command. All 8 cases passed on hardware, confirming the synchronizer and FSM design held up under timing pressure that simulation alone wouldn't have fully captured.
</div>
</details>

<details>
<summary>VHDL Design</summary>
<div class="code-description">
  <strong>Approach:</strong> The peripheral's behavior is governed by a finite state machine in VHDL: idle, running, lap-capture, and stopped states, with transitions driven by command writes from SCOMP. Capturing a lap had to happen without disturbing the running count, so the FSM latches the current time into a separate lap register on a capture command instead of resetting or pausing the main counter, letting the timer count continuously through multiple laps while still giving SCOMP a clean snapshot of each one.
  <br><br>
  SCOMP and the timer run on independent clocks, so commands crossing into the timer's domain risked metastability if sampled directly. I implemented toggle synchronizers paired with edge detection: a command toggles a signal in the SCOMP domain, that toggle passes through synchronizer flip-flops in the timer domain, and an edge detector converts the synchronized toggle back into a single-cycle pulse the FSM can act on, letting SCOMP issue commands asynchronously without risking corrupted or dropped commands.
</div>
</details>

<details>
<summary>Assembly Code Application</summary>
<div class="code-description">
  <strong>Approach:</strong> From SCOMP's side, the timer looks like any other memory-mapped device: assembly programs drive it entirely through IN and OUT instructions addressed to its registers, with no special-cased hardware support needed in the CPU. A typical lap-timing routine writes a start command to the control register, periodically issues a lap-capture command to snapshot the current time, and reads back stored lap values through the time and lap registers once the run is stopped. Each of the 8 hardware test cases was written as its own short SCOMP assembly program exercising a specific sequence of these commands, which doubled as both the verification suite and a working example of how a real program would use the peripheral.
</div>
</details>

</div>

## Outcome

<figure style="margin:16px 0; text-align:center;">
  <div style="position:relative; width:100%; padding-bottom:56.25%; height:0; overflow:hidden; border-radius:8px; border:1px solid #30363d;">
    <iframe src="https://www.youtube.com/embed/4KFStB7iOlQ" title="Lap Timer Peripheral demo" style="position:absolute; top:0; left:0; width:100%; height:100%; border:0;" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
  </div>
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Demo of the lap timer peripheral running on the FPGA</figcaption>
</figure>
