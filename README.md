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

### `01 //` OVERVIEW

An interactive, browser-based solderless breadboard and electronics laboratory simulator built for hands-on circuit prototyping, real-time topological verification, and waveform analysis—requiring zero installation or physical lab hardware.

<!-- Optional: Upload a 16:9 screenshot of a built circuit + CRO waveform to assets/demo.png and uncomment below -->
<!-- <p align="center"><img src="./assets/demo.png" width="100%" alt="Breadboard Simulator Preview" /></p> -->

---

### `02 //` MATHEMATICAL ENGINE

Nonlinear semiconductor behavior is modeled using the **Shockley Diode Equation**, enabling accurate forward-bias knee voltage analysis and dynamic V–I curve plotting:

$$I_D = I_S \left( e^{\frac{V_D}{n V_T}} - 1 \right)$$

> Where $I_D$ is the diode current, $I_S$ is the reverse saturation current, $V_D$ is the voltage across the diode, $n$ is the ideality factor, and $V_T \approx 25.85\text{ mV}$ is the thermal voltage at room temperature ($300\text{ K}$).

---

### `03 //` SYSTEM ARCHITECTURE

| Module | Specification |
| :--- | :--- |
| **Solderless Breadboard** | Interactive tie-point grid with real-time node mapping and circuit verification |
| **Shockley Diode Solver** | Numerical solver for nonlinear semiconductor voltage–current response |
| **V–I Characteristic Plotter** | Real-time graphical plotting of diode and circuit characteristics |
| **Dual-Channel CRO** | Built-in oscilloscope interface for inspecting simultaneous input/output waveforms |

---

### `04 //` LOCAL EXECUTION

```bash
git clone [https://github.com/rshn-23/electronics_lab_breadboard_simulator.git](https://github.com/rshn-23/electronics_lab_breadboard_simulator.git)
cd electronics_lab_breadboard_simulator
# Open index.html directly in any modern browser
