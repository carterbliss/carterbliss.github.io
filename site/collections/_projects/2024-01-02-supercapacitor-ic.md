---
date: 2026-03-26
title: Supercapacitor IC
subtitle: Circuit Design – Power Electronics
image: '/images/hasp-balloon.jpg'
featured: 3
---

## Overview

As a systems design subteam engineer on the Chip Scale Power & Energy Vertically Integrated Projects (VIP) team at Georgia Tech, I led the design of an integrated circuit for a supercapacitor characterization experiment. The supercapacitors being tested are fabricated in-house and are meant for space-based energy storage. Our supercapacitors and experiment cards will fly on a NASA balloon in Fall 2026 inside a payload through the High Altitude Student Platform (HASP). The circuit runs Galvanostatic Charge Discharge (GCD) cycling to figure out how the supercapacitor's capacitance and resistance hold up over time.

## Technical Details

The core requirement is constant current charge and discharge at 10uA. For charging, this meant picking a dedicated constant current chip and making sure there were safeguards against overcharging. For discharging, it meant designing a custom subcircuit out of components that can hold the current steady as the supercapacitor voltage drops. Since our experiment will take place in the stratosphere, we had to carefully pick components rated down to -60 degrees C.

As the experiment card circuit lead, I used my prior PCB experience from HyTech Racing to guide teammates through circuit design fundamentals while building out the discharge section in KiCad.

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
<summary>Constant Current Charge</summary>
<div class="code-description">
  <strong>Approach:</strong> The charging path is enabled by the RX_MISO_D0 pin coming from our microcontroller, which is a PWM signal coded to alternate between high and low (0 to 3.3V). We set the frequency so there's enough time for the supercapacitor to fully charge, and the pin drives PMOS2, which sits in series with the path, so once the PWM goes low, the path is enabled. For charging we use the LM134H, a dedicated constant current source chip. It's powered by 5VA and delivers a fixed current directly into the supercapacitor, with the output current set entirely by a single external resistor, I = 67.7mV / R_SET. With R1 at 6.67k ohms, this gives I = 67.7mV / 6670 ohms, which is about 10uA.
  <br><br>
  What makes this chip a good fit is that it internally adjusts its output to make up for the resistance the path presents as the voltage rises during charging. It samples the voltage and uses internal feedback to keep the current constant no matter how the path resistance changes.
  <br><br>
  The risk with this is that once the supercapacitor is fully charged, the LM134H can keep driving its voltage above the rated limit. To prevent this, the LM193 comparator monitors the supercapacitor voltage against a 3V reference (the max the supercapacitor can take). If the voltage goes above 3V, the comparator output floats and gets pulled up to 3.3V by a pull-up resistor, which turns off PMOS1 in series with the charge path and cuts off the current. Below 3V, the output is pulled low, keeping the PMOS on.
  <br><br>
  Since the LM134H relies on an external component model that KiCad's SPICE engine can't simulate, running a transient analysis on the schematic gives no result. So to check the behavior, we swapped the LM134H out for an IDC source set to 10uA, which let us confirm that a 10uA source works correctly with the rest of the circuit before committing to the real chip.
</div>
<img src="/images/supercap-cc-schematic.png" alt="LM134H constant current charging circuit" style="width:100%; display:block; margin:16px 0; border-radius:6px; border:1px solid #30363d;">

<figure style="margin:8px 0 16px; text-align:center;">
  <img src="/images/supercap-idc-sim.png" alt="IDC constant current simulation" style="width:100%; border-radius:6px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Transient simulation with IDC, I(R1) holds flat at 10uA</figcaption>
</figure>
</details>

<details>
<summary>Constant Current Discharge</summary>
<div class="code-description">
  <strong>Approach:</strong> The discharge circuit is built around an op-amp feedback loop that forces a constant 10uA out of the supercapacitor no matter how its voltage changes over time. Since the current is constant, the voltage drops linearly.
  <br><br>
  NMOS1 connects directly to the microcontroller through the TX_MOSI_D1 connector pin, which is a PWM signal that enables the discharge path when it's high. The current is set by R7 (9k ohms). With a 0.1V reference, the target voltage across R7 is 0.1V, giving I = 0.1V / 9k ohms, which is about 11uA, or about 10uA with the NMOS propagation delay. The TSZ901ILT2 op-amp compares the 0.1V reference against the actual voltage across R7 and drives the gate of NMOS2 to correct any difference, so if the current rises, NMOS2 gets turned down, and if it falls, NMOS2 gets turned up. This feedback loop is what keeps the current constant and gives the linear voltage drop.
</div>
<img src="/images/supercap-discharge-schematic.png" alt="Discharge circuit schematic" style="width:100%; display:block; margin:16px 0; border-radius:6px; border:1px solid #30363d;">
<p style="font-size:14px; line-height:1.6; color:#8b949e; margin:0 0 8px;">The transient simulation shows the circuit works as designed. The simulation was run on an earlier version of the schematic, so R1 in the simulation is R7 in the current schematic. I(R1) holds at 9.99uA through each discharge phase, which shows the feedback loop is working. The voltage (blue trace) drops linearly during discharge, and when it jumps sharply back up, that's the capacitor being fully charged again before the next discharge cycle starts. The green trace is the control signal switching between charge and discharge.</p>
<figure style="margin:8px 0 16px; text-align:center;">
  <img src="/images/supercap-sim.png" alt="Transient simulation showing constant current discharge" style="width:100%; border-radius:6px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Linear voltage discharge</figcaption>
</figure>
</details>

<details>
<summary>Monitor Current & Monitor Voltage</summary>
<div class="code-description">
  <strong>Approach:</strong> To see how the supercapacitor's capacitance and resistance hold up in the stratosphere, we need to record the voltage and current through the path during each cycle and send those values back to our microcontroller (STM32). These analog signals are logged to flash to keep all the experimental data.
  <br><br>
  For current monitoring, we use the INA190 bidirectional current sense amplifier. It adds very little voltage drop to the path and outputs an analog voltage proportional to the current, which the STM32 converts to a digital reading.
  <br><br>
  R3 (6k ohms) is the shunt resistor, sized by the expected voltage drop, V = I * R, so 60mV = 10uA * 6k ohms. The INA190 reads the differential voltage across IN+ and IN-, multiplies it by a gain, and adds it to a reference voltage. The 1.65V reference comes from a TSZ901ILT3 op-amp buffer with equal resistors (R5 and R6 at 10k ohms each), centering the output at half of 3.3V. The reference is needed because the INA190 is bidirectional, so positive current reads above 1.65V and negative current reads below it. Without it, negative current would collapse to 0V and the data would be useless.
  <br><br>
  The output equation for IN1 is Vout = Vref + (Gain * Vsense), which works out to 1.65 + (25 * 60mV) = 1.65 + 1.5 = 3.15V at +10uA, and 1.65 - 1.5 = 0.15V at -10uA. We picked the INA190A1 variant for a gain of 25.
  <br><br>
  A DNP (Do Not Populate) low pass filter is included on the output in case we need to cut noise after testing. Since the output reaches 3.15V and the STM32 ADC only takes up to 3V, we step it down with a voltage divider, V_IN1 = Vout_INA * (10k / 11k) = Vout_INA * 0.909.
  <br><br>
  For voltage monitoring, we use the OPA333 op-amp in a unity-gain configuration. It reads the supercapacitor voltage and passes it to the STM32 through IN0. Like the current monitoring, there's a DNP low pass filter in case fluctuations show up during testing, and a similar voltage divider keeps the signal under the 3V ADC limit.
  <br><br>
  Since neither chip is in the KiCad library, we made both the symbols and footprints by hand from their datasheets. We can't simulate them without a KiCad SPICE model, so the measured values will be validated during thermal testing after fabrication.
</div>
<figure style="margin:16px 0; text-align:center;">
  <img src="/images/supercap-monitor-current.png" alt="INA190 current monitoring circuit" style="width:100%; border-radius:6px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Current monitoring circuit</figcaption>
</figure>
<figure style="margin:8px 0 16px; text-align:center;">
  <img src="/images/supercap-monitor-voltage.png" alt="OPA333 voltage monitoring circuit" style="width:100%; border-radius:6px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Voltage monitoring circuit</figcaption>
</figure>
</details>

<details>
<summary>MCU Connector</summary>
<div class="code-description">
  <strong>Approach:</strong> To read the current and voltage values for each GCD cycle, we connect our analog outputs and PWM inputs through the SM12B-GHS-TB, a 12-pin connector powered by 3.3V and 5VA. Since neither power input has a dedicated power output pin driving it on the connector, we added PWR_FLAG symbols to pass the ERC. In case something on the experiment card shorts, a fuse on each power input protects the microcontroller board. IN0 and IN1 are the voltage and current monitoring pins going from the experiment card to the microcontroller, and RX_MISO_D0 and TX_MOSI_D1 are the PWM control pins driven by the microcontroller. Instead of sharing one PWM pin for charge and discharge, using separate pins with a slight delay between them gets rid of the risk of both paths being on at the same time and shorting on a clock edge. In the high-impedance state, RX_MISO_D0 is pulled high by a resistor to keep the charge circuit off, and TX_MOSI_D1 is pulled low to keep the discharge circuit off.
  <br><br>
  The schematic also has decoupling capacitors at the power inputs of every chip, which filter out transient voltage fluctuations and cut down noise on the supply lines to our components.
</div>
<figure style="margin:16px 0; text-align:center;">
  <img src="/images/supercap-mcu-connector.png" alt="SM12B-GHS-TB MCU connector schematic" style="width:100%; border-radius:6px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">MCU connector schematic</figcaption>
</figure>
<figure style="margin:8px 0 16px; text-align:center;">
  <img src="/images/supercap-decoupling-caps.png" alt="Decoupling capacitors" style="width:100%; border-radius:6px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Decoupling capacitors</figcaption>
</figure>
</details>

<details>
<summary>Routing, Footprints, Design and Electrical Rule Checks</summary>
<div class="code-description">
  <strong>Approach:</strong> Before routing, we run the Electrical Rules Check (ERC) to make sure the schematic is correct, with pins connected to the right power rails, no floating inputs, no duplicate references, and every footprint assigned. The schematic has to pass ERC with 0 violations before moving on to the PCB layout.
  <br><br>
  All the components have footprints either pulled from the KiCad library or made by hand. Our supercapacitor holder is one of the custom footprints, which a teammate built from the dimensions of the actual supercapacitor holder.
  <br><br>
  PCB routing connects all the power nets to their supply pins and GND pins, with the decoupling capacitors placed as close as possible to each chip's supply pin to cut down noise. Once routing is done, the Design Rules Check (DRC) verifies there aren't any layout violations.
</div>
<figure style="margin:16px 0; text-align:center;">
  <img src="/images/supercap-erc.png" alt="ERC showing 0 violations" style="width:100%; border-radius:6px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">ERC</figcaption>
</figure>
<figure style="margin:8px 0 16px; text-align:center;">
  <img src="/images/supercap-footprint-assignments.png" alt="Symbol to footprint assignments" style="width:100%; border-radius:6px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Footprint assignments</figcaption>
</figure>
<figure style="margin:8px 0 16px; text-align:center;">
  <img src="/images/supercap-holder-footprint.png" alt="Custom supercapacitor holder footprint" style="width:100%; border-radius:6px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Custom supercapacitor holder footprint</figcaption>
</figure>
<figure style="margin:8px 0 16px; text-align:center;">
  <img src="/images/supercap-pcb-routed.png" alt="Routed PCB layout" style="width:100%; border-radius:6px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Routed PCB layout</figcaption>
</figure>
<figure style="margin:8px 0 16px; text-align:center;">
  <img src="/images/supercap-drc.png" alt="DRC showing 0 violations" style="width:100%; border-radius:6px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">DRC</figcaption>
</figure>
</details>

<details>
<summary>Future Work</summary>
<div class="code-description">
  <strong>Approach:</strong> My role has been designing and integrating all the subcircuits into a single schematic and walking teammates through the design decisions. Experiment card V1 has been fabricated and is ready for component population and testing. With the semester ending, hardware assembly will be handled by team members staying at Georgia Tech over the summer. In the meantime, I'm shifting focus to the STM32 firmware, mainly the PWM control logic for the charge and discharge cycling. In July, the team will integrate the finalized boards and supercapacitors onto the HASP payload, which will fly in August.
  <br><br>
  Since this project is run through Dr. Ready's lab at the Georgia Tech Research Institute, our team got the chance to present our research and findings to members of the United States Space Force, including Chief Master Sergeant John F. Bentivegna and other active-duty members. Presenting work that could one day be used in space to the people who actually operate in that environment was an experience unlike any other.
</div>
</details>

</div>

## Outcome

<figure style="margin:16px 0; text-align:center;">
  <img src="/images/supercap-drc.png" alt="DRC showing 0 violations" style="width:100%; border-radius:6px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">DRC with 0 errors</figcaption>
</figure>
<figure style="margin:16px 0; text-align:center;">
  <img src="/images/supercap-fabricated-board.jpg" alt="Fabricated experiment board V1" style="width:100%; border-radius:6px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Fabricated experiment card V1</figcaption>
</figure>
<figure style="margin:16px 0; text-align:center;">
  <img src="/images/supercap-vip-presentation.jpg" alt="VIP team presenting to US Space Force at GTRI" style="width:100%; border-radius:6px; border:1px solid #30363d;">
  <figcaption style="font-size:13px; color:#8b949e; margin-top:8px;">Our VIP team presenting to US Space Force personnel at GTRI</figcaption>
</figure>
