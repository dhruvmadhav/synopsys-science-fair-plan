# Functionally Graded Gyroid Lattice Composite Heat Sink with Phase-Change Material for Micro-UAV ESCs

**Authors:** Dhruv Madhav Mathilakath & Ryan Kim\
**Date:** October 21, 2026

## Overview & Engineering Goal

The goal of this project is to design and validate a lightweight, 3D-printed **functionally graded gyroid lattice heat sink** infused with **paraffin wax Phase-Change Material (PCM)** to provide transient thermal management for Electronic Speed Controllers (ESCs) in sub-$2\text{ kg}$ electric VTOL micro-UAVs during high-stress hover phases and rapid climbs.

## Design Criteria

To ensure effective thermal buffering without compromising flight performance, the heat sink must meet the following performance targets:

* **Peak Temperature Limit:** Keep the simulated ESC interface temperature below $80^\circ\text{C}$ during a sustained $120\text{ s}$, $15\text{ W}$ thermal pulse (baseline maximum hover load).
* **Thermal Saturation Delay:** Delay thermal saturation by at least $22\%\text{–}25\%$ relative to an equal-mass solid ASA block, extending the latent-heat plateau by approximately $25\text{ to }30\text{ s}$.
* **Peak Suppression:** Lower peak interface temperature by at least $5^\circ\text{C}$ compared to a uniform-density gyroid lattice under the same $15\text{ W}$ thermal load.
* **Rapid Flight Recovery:** Return to benchmark ambient temperature ($22^\circ\text{C}$) and fully re-solidify the internal paraffin wax within $180\text{ s}$ ($3\text{ minutes}$) under $3\text{ m/s}$ forced airflow (simulating transitional forward flight).

## Engineering Constraints

* **Mass:** Total assembled mass (printed ASA shell, internal gyroid lattice, and paraffin PCM core) must not exceed $7\text{ g}$ to preserve the UAV's power-to-weight ratio.
* **Form Factor:** Maximum outer dimensions are constrained to $35\text{ mm} \times 20\text{ mm} \times 20\text{ mm}$ to mount directly atop a standard $20\text{ mm} \times 20\text{ mm}$ micro-UAV ESC stack without obstructing motor wiring.
* **Fabrication & Budget:** Unit material cost must remain between $\$25$ and $\$40$, fabricated using a standard desktop FFF 3D printer ($0.4\text{ mm}$ nozzle) with an internal high-temperature epoxy coating to prevent PCM seepage.
* **Thermal Structural Margin:** Printed using high-temperature **ASA filament** (softening temperature $\approx 105^\circ\text{C}$) to contain paraffin wax (melting range $52^\circ\text{C–}58^\circ\text{C}$), maintaining at least a $45^\circ\text{C}$ structural safety margin.
* **Volumetric Expansion Allowance:** Includes a $1.2\text{ cm}^3$ ($10\%\text{–}12\%$) internal air expansion headspace to accommodate paraffin phase-change expansion without pressure spikes or leakage.

## Prototype Configurations

Three physical configurations are evaluated across identical boundary conditions:

1. **Prototype A (Control):** Solid outer enclosure with fin structure and bulk solid paraffin wax core ($10\%$ expansion headspace).
2. **Prototype B (Uniform Lattice):** Uniform-density 3D-printed gyroid TPMS lattice infused with paraffin PCM ($0.4\text{ mm}$ wall specification).
3. **Prototype C (Functionally Graded Lattice):** Graded gyroid TPMS lattice featuring a high-density downward thermal conduction region near the ESC interface ($80\%\text{–}85\%$ solid) transitioning to a high-porosity upper storage region ($80\%\text{–}85\%$ pore volume) for optimal PCM latent heat absorption.

*(Note: Upload your prototype CAD renders and hand-drawn design schematics to a `docs/` or `images/` folder and link them here.)*

## Test Bench Hardware & Firmware Architecture

* **Simulated ESC Heat Source:** $15\text{ W}$ aluminum power resistor bolted to a $6061$ aluminum thermal plate, powered by a $12\text{ V}$ DC bench supply and switched via an N-channel MOSFET to simulate throttle bursts.
* **Microcontroller & Timing:** **Raspberry Pi Pico** running **MicroPython** to generate PWM gate control signals and manage test timing.
* **Temperature Sensing:** **PT100 RTD** probe interfaced through an **Adafruit MAX31865** amplifier over hardware SPI (`GP16`–`GP19`).
* **Data Acquisition:** Real-time serial telemetry streamed to a host laptop running a **Python** data-logging script that writes timestamped temperature records directly to `.csv` files.

## Experimental Test & Data Analysis Plan

1. **Mass & Dimensional Verification:** Weigh each assembled prototype on an analytical scale ($\pm 0.01\text{ g}$ precision) to verify compliance with the $< 7.0\text{ g}$ mass limit and verify exterior dimensions.
2. **Still-Air Hover Test ($0\text{ m/s}$):** Mount each prototype onto the simulated ESC heater block using thermal interface material and a $0.5\text{ mm}$ thermal pad. Apply a continuous $15\text{ W}$ load for $120\text{ s}$ inside a still-air enclosure while logging interface and outer wall temperatures every $0.5\text{–}0.75\text{ s}$.
3. **Transitional Flight Recovery Test ($3\text{ m/s}$):** Immediately after the $120\text{ s}$ pulse, cut heater power and engage a calibrated $5\text{ V}$ cooling fan delivering $3\text{ m/s}$ airflow from $10\text{–}15\text{ cm}$ away, measuring cooldown and re-solidification time back to $22^\circ\text{C}$.
4. **Statistical Analysis ($n = 5$ Cycles per Prototype):**
   * Plot Temperature vs. Time curves to identify the duration and slope of the latent-heat plateau.
   * Compute peak temperature suppression:

     $$
     \Delta T_{\text{peak}} = T_{\text{control}} - T_{\text{functionally graded lattice}}
     $$
   * Calculate absorbed thermal energy prior to reaching the $80^\circ\text{C}$ threshold:

     $$
     Q = P \cdot \Delta t
     $$
   * Perform a one-way **ANOVA** across trials ($p < 0.05$) to verify statistically significant performance differences among the solid control, uniform gyroid, and functionally graded gyroid configurations.

## References

1. Overclockers. *Measuring Heatsink Temperatures*. Reviewed October 22, 2026. <https://www.overclockers.com>
2. Qureshi, Z. A., Al-Omari, S. A. B., Elnajjar, E., Al-Ketan, O., & Abu Al-Rub, R. *On the effect of porosity and functional grading of 3D printable triply periodic minimal surface (TPMS) based architected lattices embedded with a phase change material*. Reviewed October 5, 2026. [ResearchGate](https://www.researchgate.net/publication/355666466_On_the_effect_of_porosity_and_functional_grading_of_3D_printable_triply_periodic_minimal_surface_TPMS_based_architected_lattices_embedded_with_a_phase_change_material)
3. Abdullah, O. I., et al. *Study of heat transfer through functionally graded material fins using analytical and numerical investigations*. Reviewed October 6, 2026. [De Gruyter Brill](https://www.degruyterbrill.com/document/doi/10.1515/cls-2025-0027/html)
4. Celsia Inc. *Heat Sink Design Fundamentals*. Reviewed October 28, 2026. <https://www.celsiainc.com>
5. Pamula, G., & Ramachandran, A. *Thermal Management for Unmanned Aerial Vehicle Payloads: Mechanisms, Systems, and Applications*. Drones, 9(5), 350. Reviewed October 14, 2026. [MDPI](https://www.mdpi.com/2504-446X/9/5/350)