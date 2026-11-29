# Design and Simulation of a Static CMOS Inverter (90 nm)

Schematic-level design, DC Voltage Transfer Characteristics (VTC), transient switching dynamics, and power characterization of a **Static CMOS Inverter** implemented in **90 nm CMOS technology (`gpdk090`)** using **Cadence Virtuoso** and **Spectre**.

---

## 🛠️ Tools & Technology
* **EDA Suite:** Cadence Virtuoso (Schematic Editor, ADE L)
* **Simulator:** Spectre Circuit Simulator
* **PDK:** `gpdk090` (90 nm Generic Process Design Kit)

---

## 📐 Circuit Topology & Sizing Parameters

The inverter is designed using 1V nominal devices (`gpdk090_pmos1v` and `gpdk090_nmos1v`) with an equal-width (1:1) sizing ratio driving a 20 fF capacitive load.

| Parameter | Symbol | Value | Unit |
| :--- | :---: | :---: | :---: |
| Technology Process | PDK | `gpdk090` | — |
| Supply Voltage | V<sub>DD</sub> | 1.00 | V |
| NMOS Gate Length / Width | L<sub>n</sub> / W<sub>n</sub> | 100 / 120 | nm |
| PMOS Gate Length / Width | L<sub>p</sub> / W<sub>p</sub> | 100 / 120 | nm |
| Sizing Ratio | W<sub>p</sub> / W<sub>n</sub> | 1 | — |
| Output Load Capacitance | C<sub>L</sub> | 20 | fF |

### Schematic, Symbol & Testbench

**Inverter Schematic**  
![Inverter Schematic](images/schematic.jpg)

**Cellview Symbol**  
![Cellview Symbol](images/symbol.jpg)

**Simulation Testbench**  
![Simulation Testbench](images/testbench.jpg)

**Testbench Stimulus (`VPULSE`):** V<sub>1</sub> = 1 V, V<sub>2</sub> = 0 V, t<sub>r</sub> = t<sub>f</sub> = 50 ps, Period T = 20 ns (f = 50 MHz).

---

## 📊 Simulation Results

### 1. DC Voltage Transfer Characteristics (VTC) & Noise Margins
Sweeping V<sub>in</sub> from 0 V to 1.0 V yields clean rail-to-rail logic levels and robust static noise margins:

| DC Metric | Criterion / Formula | Simulated Value | Status |
| :--- | :--- | :---: | :---: |
| Output High (V<sub>OH</sub>) | V<sub>out</sub> at V<sub>in</sub> = 0 V | ~1.000 V | PASS |
| Output Low (V<sub>OL</sub>) | V<sub>out</sub> at V<sub>in</sub> = 1 V | ~0.000 V | PASS |
| Input Low (V<sub>IL</sub>) | dV<sub>out</sub>/dV<sub>in</sub> = −1 | ~0.281 V | PASS |
| Input High (V<sub>IH</sub>) | dV<sub>out</sub>/dV<sub>in</sub> = −1 | ~0.511 V | PASS |
| Switching Threshold (V<sub>M</sub>) | V<sub>in</sub> = V<sub>out</sub> | **~0.42 V** | PASS |
| Low Noise Margin (NM<sub>L</sub>) | V<sub>IL</sub> − V<sub>OL</sub> | **0.281 V** | Robust |
| High Noise Margin (NM<sub>H</sub>) | V<sub>OH</sub> − V<sub>IH</sub> | **0.489 V** | Robust |

**DC VTC Curve**  
![DC VTC Curve](images/vtc.jpeg)

**Noise Margin Extraction (dV<sub>out</sub>/dV<sub>in</sub> = −1)**  
* **V<sub>IL</sub> (~281.31 mV):**  
  ![VIL Extraction](images/vil_plot.png)
* **V<sub>IH</sub> (~510.95 mV):**  
  ![VIH Extraction](images/vih_plot.jpeg)

---

### 2. Transient Switching & Dynamic Delays (50 MHz)

| Dynamic Parameter | Criterion | Result | Unit |
| :--- | :--- | :---: | :---: |
| Pulse Frequency (f) | 1 / T | 50.00 | MHz |
| Input Edge Times (t<sub>r,in</sub>, t<sub>f,in</sub>) | 10% ↔ 90% | 50.00 | ps |
| Output Rise Time (t<sub>r,out</sub>) | 0.1 V → 0.9 V | 696.434 | ps |
| Output Fall Time (t<sub>f,out</sub>) | 0.9 V → 0.1 V | 294.0 | ps |
| High-to-Low Delay (t<sub>pHL</sub>) | 50% V<sub>in</sub> → 50% V<sub>out</sub> | 143.2 | ps |
| Low-to-High Delay (t<sub>pLH</sub>) | 50% V<sub>in</sub> → 50% V<sub>out</sub> | 349.0 | ps |
| **Average Propagation Delay (t<sub>p</sub>)** | (t<sub>pHL</sub> + t<sub>pLH</sub>) / 2 | **246.1** | **ps** |

**Transient & DC Response Waveforms**  
![Transient and DC Waveforms](images/waveforms.jpg)

> **Design Observation:** Because W<sub>p</sub> = W<sub>n</sub> = 120 nm (1:1 ratio) and electron mobility is higher than hole mobility (μ<sub>n</sub> ≈ 2.5–3.0× μ<sub>p</sub>), the pull-up PMOS is comparatively weaker than the pull-down NMOS. This directly explains why V<sub>M</sub> shifts below V<sub>DD</sub>/2 (0.42 V < 0.50 V) and why t<sub>pLH</sub> > t<sub>pHL</sub>.

---

### 3. Power Analysis (C<sub>L</sub> = 20 fF, f = 50 MHz)

| Quantity | Formula / Condition | Value |
| :--- | :--- | :---: |
| Energy per Cycle (E<sub>cycle</sub>) | C<sub>L</sub> · V<sub>DD</sub><sup>2</sup> | 20 fJ |
| **Dynamic Power (P<sub>dyn</sub>)** | α · C<sub>L</sub> · V<sub>DD</sub><sup>2</sup> · f (α = 1.0) | **1.00 µW** |
| Ideal Static Power (P<sub>static</sub>) | Leakage neglected | 0 µW |

---

## 📁 Repository Contents
* `images/` — Cadence Virtuoso schematics, symbol, testbench, VTC, noise margin derivative plots, and transient waveforms.
* [`CMOS_Inverter_Project_Paper.pdf`](CMOS_Inverter_Project_Paper.pdf) — Complete IEEE-format technical report.
* [`CMOS_Inverter_Presentation.pptx`](CMOS_Inverter_Presentation.pptx) — Full project presentation covering analytical formulation, simulations, and RC modeling.

---

## 👥 Authors
* **Ankit Ghosh**
* **Debapriya Dey**  
*Department of Electronics & Telecommunication Engineering (ETCE), IIEST Shibpur*
```[cite: 17, 18, 19, 20, 21, 22, 23]
