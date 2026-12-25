<div align="center">
  <img src="./assets/banner.svg" width="100%" alt="Electronics Lab Breadboard Simulator" />
</div>

<br />

<div align="center">
  <a href="https://rshn-23.github.io/electronics_lab_breadboard_simulator/">
    <img src="https://img.shields.io/badge/LAUNCH_LIVE_SIMULATOR-38bdf8?style=for-the-badge&logo=googlechrome&logoColor=09090b" height="32" />
  </a>
  &nbsp;
  <img src="https://img.shields.io/badge/HTML5-09090b?style=for-the-badge&logo=html5&logoColor=38bdf8" height="32" />
  &nbsp;
  <img src="https://img.shields.io/badge/SHOCKLEY_SOLVER-09090b?style=for-the-badge" height="32" />
  &nbsp;
  <img src="https://img.shields.io/badge/DUAL--CH_CRO-09090b?style=for-the-badge" height="32" />
</div>

<br />

---

## Faculty Feedback
> "I had a chance to look at the Electronics Lab Breadboard Simulator, and I found it very useful for students to learn circuit fundamentals and prepare for lab sessions. It helps them understand connections and practice safely before handling hardware."
> — **Dr. Ramya Vijay**, Department of ECE, SASTRA Deemed University


# Electronics Breadboard Simulator

A single-file, zero-dependency HTML/SVG/Canvas electronics lab simulator (`electronics_breadboard_simulator_v2.html`) built for interactive breadboard prototyping, DC/transient circuit analysis, characteristic plotting, and real-time dual-channel oscilloscope inspection.

## Features

* **Breadboard & Wiring**
  * 40-column solderless breadboard geometry with power rails (`T+`, `T-`, `B+`, `B-`) and terminal strips (`A–E`, `F–J`)
  * Magnetic elastic wire routing with color selection, hover net highlighting, click/right-click unplugging, and tactile Web Audio feedback
  * Drag-to-pan viewport, unified zoom limits (`0.6`–`2.2`) across buttons and mouse wheel, rotation (`R`), and deletion (`Delete`/`Backspace`)
* **Components & Instruments**
  * Power & AC sources: Regulated Power Supply (`0–30 V`), Function Generator (`sine`, `square`, `triangular`), Center-Tapped Transformer
  * Passives & sensors: Resistor (with color bands), Decade Resistance Box, Capacitor, Inductor, Light Dependent Resistor (lamp distance + dark mode)
  * Semiconductors: P-N Junction Diode, Zener Diode, NPN BJT (`BC107`), N-Channel JFET (`BFW10`), Op-Amp (`741`)
  * Benchtop meters: Ammeter, Voltmeter, and Digital Storage Oscilloscope (DSO)
* **Guided Experiments & Auto-Build**
  * Custom Free Build plus 8 lab experiments:
    1. V-I Characteristics of P-N Junction Diode (Forward / Reverse)
    2. V-I Characteristics of Zener Diode (Forward / Reverse)
    3. Zener Diode as a Voltage Regulator (Line / Load)
    4. Half Wave and Full Wave Rectifier
    5. Biased Clippers using P-N Junction Diode (Positive / Negative)
    6. Common Emitter BJT Characteristics (Input / Output)
    7. JFET Characteristics (Drain / Transfer)
    8. Light Dependent Resistor Characteristics
  * One-click **Auto-Build Circuit** placement and wiring for each experiment
* **Solver & Circuit Verification**
  * Iterative DC operating-point and transient nodal solver with energized-island checks so high-impedance meters/DSO probes do not bridge isolated nodes
  * **Check Circuit** validation for missing apparatus, unseated breadboard pins, half-wired meters, DSO `GND`/channel wiring, open loops, and `exp6`/`exp7` common-reference rails
* **Readings, Plotting & Digital Storage Oscilloscope**
  * Observation table with manual recording, auto-sweep curves, interactive characteristic graphs, and CSV export
  * 60 FPS DSO drawer featuring a 400-sample capture buffer, `AUTO`/`NORMAL`/`SINGLE` edge triggering, `AUTOSET`, `DC`/`AC`/`GND` coupling, `Y-T`/`X-Y` modes, math traces (`CH1 - CH2`, `CH1 + CH2`), and draggable voltage/time cursors

## Usage

1. Open `electronics_breadboard_simulator_v2.html` in any modern desktop browser (no build step or server required).
2. Active open source project
3. Choose an experiment from the top dropdown and click **Auto-Build Circuit**, or place components from the left palette and wire them manually.
4. Click **Check Circuit** to validate connections, then click **Run Simulation** to view live meters, characteristic plots, and DSO waveforms.

## Known Limitations

* `autoBuildCircuit()` ties both supplies in `exp6` and `exp7` to the shared `RAIL_BOT_NEG` (`B-6` / `B-34`), so disconnecting one active rail may not trigger as a separate fault in `hasClosedPath`.
* Transformer `verifyCircuit()` polarity checks focus on `top` to `ct`, so full-wave layouts relying mainly on `bot` can still report an open supply rail.
* Changing `subModeSelect` updates the active sub-mode without automatically re-running `verifyCircuit()` or clearing prior `tableRows` / `graphSeries`.

