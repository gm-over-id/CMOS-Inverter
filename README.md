# ⚡ Static-CMOS-Inverter-90nm ⚡

> **Schematic-level design, DC Voltage Transfer Characteristics (VTC), transient switching dynamics, and power characterization of a Static CMOS Inverter implemented in 90 nm CMOS technology (`gpdk090`) using Cadence Virtuoso and Spectre.**

![EDA](https://img.shields.io/badge/EDA-Cadence%20Virtuoso-blue?style=flat-square)
![Simulator](https://img.shields.io/badge/Simulator-Spectre-orange?style=flat-square)
![PDK](https://img.shields.io/badge/PDK-gpdk090%20(90nm)-green?style=flat-square)
![Status](https://img.shields.io/badge/Project-Simulation%20Completed-brightgreen?style=flat-square)

---

## 📌 Table of Contents

1. [Project Overview](#1-project-overview)
2. [Tools & Technology](#2-tools--technology)
3. [Circuit Topology & Sizing Parameters](#3-circuit-topology--sizing-parameters)
4. [Theoretical and Mathematical Background](#4-theoretical-and-mathematical-background)
5. [DC Voltage Transfer Characteristics (VTC) & Noise Margins](#5-dc-voltage-transfer-characteristics-vtc--noise-margins)
6. [Transient Switching & Dynamic Delays](#6-transient-switching--dynamic-delays)
7. [Power Analysis](#7-power-analysis)
8. [Consolidated Performance Summary](#8-consolidated-performance-summary)
9. [Repository Contents](#9-repository-contents)
10. [Limitations and Future Scope](#10-limitations-and-future-scope)
11. [Project Documentation & Downloads](#11-project-documentation--downloads)
12. [Conclusion](#12-conclusion)

---

## 1. Project Overview

This repository presents the schematic-level design, simulation, and performance characterization of a **Static CMOS Inverter** implemented in **90 nm CMOS technology (`gpdk090`)** using **Cadence Virtuoso** and the **Spectre Circuit Simulator**.

The project investigates the fundamental static and dynamic behavior of a 1:1 sized CMOS inverter driving a $20\text{ fF}$ capacitive load under a $1.00\text{ V}$ supply.

### 🔬 Main Areas of Investigation

* Rail-to-rail DC Voltage Transfer Characteristics (VTC)
* Switching threshold ($V_M$) shift under 1:1 transistor sizing
* Unity-gain points ($V_{IL}$, $V_{IH}$) and static noise margins ($NM_L$, $NM_H$)
* Transient switching dynamics at $50\text{ MHz}$
* Propagation delays ($t_{pHL}$, $t_{pLH}$, $t_p$) and rise/fall times ($t_{r,\text{out}}$, $t_{f,\text{out}}$)
* First-order RC delay modeling and effective resistance extraction
* Switching energy per cycle ($E_{\text{cycle}}$) and dynamic power ($P_{\text{dyn}}$)

---

## 2. Tools & Technology

| Category | Specification |
| :--- | :--- |
| **EDA Suite** | Cadence Virtuoso (Schematic Editor, ADE L) |
| **Simulator** | Spectre Circuit Simulator |
| **PDK** | `gpdk090` (90 nm Generic Process Design Kit) |
| **Devices** | `gpdk090_nmos1v`, `gpdk090_pmos1v` |

---

## 3. Circuit Topology & Sizing Parameters

The inverter is designed using $1\text{ V}$ nominal devices (`gpdk090_pmos1v` and `gpdk090_nmos1v`) with an equal-width ($1:1$) sizing ratio driving a $20\text{ fF}$ capacitive load.

### 3.1 Device and Stimulus Parameters

| Parameter | Symbol | Value | Unit |
| :--- | :---: | :---: | :---: |
| Technology Process | PDK | `gpdk090` | — |
| Supply Voltage | $V_{DD}$ | $1.00$ | $\text{V}$ |
| NMOS Gate Length / Width | $L_n / W_n$ | $100 / 120$ | $\text{nm}$ |
| PMOS Gate Length / Width | $L_p / W_p$ | $100 / 120$ | $\text{nm}$ |
| Sizing Ratio | $W_p / W_n$ | $1$ | — |
| Output Load Capacitance | $C_L$ | $20$ | $\text{fF}$ |

**Testbench Stimulus (`VPULSE`):** $V_1 = 1\text{ V}$, $V_2 = 0\text{ V}$, $t_r = t_f = 50\text{ ps}$, Period $T = 20\text{ ns}$ ($f = 50\text{ MHz}$).

### 🖼️ Schematic, Symbol & Testbench

| Inverter Schematic | Cellview Symbol | Simulation Testbench |
| :---: | :---: | :---: |
| ![Inverter Schematic](images/schematic.jpg) | ![Cellview Symbol](images/symbol.jpg) | ![Simulation Testbench](images/testbench.jpg) |

---

## 4. Theoretical and Mathematical Background

### 4.1 Static Noise Margins

$$
NM_L = V_{IL} - V_{OL}, \qquad NM_H = V_{OH} - V_{IH}
$$

where $V_{IL}$ and $V_{IH}$ are extracted at the unity-gain points $\frac{dV_{\text{out}}}{dV_{\text{in}}} = -1$.

### 4.2 Propagation Delay & RC Model

$$
t_p = \frac{t_{pHL} + t_{pLH}}{2}, \qquad t_p \approx 0.693 R_{eq} C_L
$$

### 4.3 Dynamic Switching Power & Energy

$$
E_{\text{cycle}} = C_L V_{DD}^2, \qquad P_{\text{dyn}} = \alpha C_L V_{DD}^2 f
$$

---

## 5. DC Voltage Transfer Characteristics (VTC) & Noise Margins

Sweeping $V_{\text{in}}$ from $0\text{ V}$ to $1.0\text{ V}$ yields clean rail-to-rail logic levels and robust static noise margins:

| DC Metric | Criterion / Formula | Simulated Value | Status |
| :--- | :--- | :---: | :---: |
| Output High ($V_{OH}$) | $V_{\text{out}}$ at $V_{\text{in}} = 0\text{ V}$ | $\approx 1.000\text{ V}$ | PASS |
| Output Low ($V_{OL}$) | $V_{\text{out}}$ at $V_{\text{in}} = 1\text{ V}$ | $\approx 0.000\text{ V}$ | PASS |
| Input Low ($V_{IL}$) | $dV_{\text{out}}/dV_{\text{in}} = -1$ | $\approx 0.281\text{ V}$ | PASS |
| Input High ($V_{IH}$) | $dV_{\text{out}}/dV_{\text{in}} = -1$ | $\approx 0.511\text{ V}$ | PASS |
| Switching Threshold ($V_M$) | $V_{\text{in}} = V_{\text{out}}$ | **$\approx 0.42\text{ V}$** | PASS |
| Low Noise Margin ($NM_L$) | $V_{IL} - V_{OL}$ | **$0.281\text{ V}$** | Robust |
| High Noise Margin ($NM_H$) | $V_{OH} - V_{IH}$ | **$0.489\text{ V}$** | Robust |

### 🖼️ DC VTC & Noise Margin Screenshots

| DC VTC Curve | $V_{IL}$ Extraction ($\approx 281.31\text{ mV}$) | $V_{IH}$ Extraction ($\approx 510.95\text{ mV}$) |
| :---: | :---: | :---: |
| ![DC VTC Curve](images/vtc.jpeg) | ![VIL Extraction](images/vil_plot.png) | ![VIH Extraction](images/vih_plot.jpeg) |

---

## 6. Transient Switching & Dynamic Delays

| Dynamic Parameter | Criterion | Result | Unit |
| :--- | :--- | :---: | :---: |
| Pulse Frequency ($f$) | $1 / T$ | $50.00$ | $\text{MHz}$ |
| Input Edge Times ($t_{r,\text{in}}, t_{f,\text{in}}$) | $10\% \leftrightarrow 90\%$ | $50.00$ | $\text{ps}$ |
| Output Rise Time ($t_{r,\text{out}}$) | $0.1\text{ V} \to 0.9\text{ V}$ | $696.434$ | $\text{ps}$ |
| Output Fall Time ($t_{f,\text{out}}$) | $0.9\text{ V} \to 0.1\text{ V}$ | $294.0$ | $\text{ps}$ |
| High-to-Low Delay ($t_{pHL}$) | $50\%\ V_{\text{in}} \to 50\%\ V_{\text{out}}$ | $143.2$ | $\text{ps}$ |
| Low-to-High Delay ($t_{pLH}$) | $50\%\ V_{\text{in}} \to 50\%\ V_{\text{out}}$ | $349.0$ | $\text{ps}$ |
| **Average Propagation Delay ($t_p$)** | $(t_{pHL} + t_{pLH}) / 2$ | **$246.1$** | **$\text{ps}$** |

### 🖼️ Transient & DC Response Waveforms

![Transient and DC Waveforms](images/waveforms.jpg)

> **Design Observation:** Because $W_p = W_n = 120\text{ nm}$ ($1:1$ ratio) and electron mobility is higher than hole mobility ($\mu_n \approx 2.5\text{--}3.0\times \mu_p$), the pull-up PMOS is comparatively weaker than the pull-down NMOS. This directly explains why $V_M$ shifts below $V_{DD}/2$ ($0.42\text{ V} < 0.50\text{ V}$) and why $t_{pLH} > t_{pHL}$.

---

## 7. Power Analysis

For $C_L = 20\text{ fF}$, $V_{DD} = 1.00\text{ V}$, and $f = 50\text{ MHz}$:

| Quantity | Formula / Condition | Value |
| :--- | :--- | :---: |
| Energy per Cycle ($E_{\text{cycle}}$) | $C_L \cdot V_{DD}^2$ | $20\text{ fJ}$ |
| **Dynamic Power ($P_{\text{dyn}}$)** | $\alpha \cdot C_L \cdot V_{DD}^2 \cdot f \quad (\alpha = 1.0)$ | **$1.00\ \mu\text{W}$** |
| Ideal Static Power ($P_{\text{static}}$) | Leakage neglected | $0\ \mu\text{W}$ |

---

## 8. Consolidated Performance Summary

| Parameter | Simulated / Calculated Result |
| :--- | :---: |
| Supply Voltage ($V_{DD}$) | $1.00\text{ V}$ |
| Load Capacitance ($C_L$) | $20\text{ fF}$ |
| Switching Threshold ($V_M$) | $\approx 0.42\text{ V}$ |
| Low / High Noise Margins ($NM_L$ / $NM_H$) | $0.281\text{ V}$ / $0.489\text{ V}$ |
| Propagation Delays ($t_{pHL}$ / $t_{pLH}$) | $143.2\text{ ps}$ / $349.0\text{ ps}$ |
| Average Propagation Delay ($t_p$) | $246.1\text{ ps}$ |
| Output Rise / Fall Time ($t_{r,\text{out}}$ / $t_{f,\text{out}}$) | $696.434\text{ ps}$ / $294.0\text{ ps}$ |
| Energy per Cycle ($E_{\text{cycle}}$) | $20\text{ fJ}$ |
| Dynamic Power ($P_{\text{dyn}}$ at $50\text{ MHz}$) | $1.00\ \mu\text{W}$ |

---

## 9. Repository Contents

```text
Static-CMOS-Inverter-90nm/
│
├── README.md
├── CMOS_Inverter_Project_Paper.pdf
├── CMOS_Inverter_Presentation.pptx
├── Static CMOS Inverter Design Calculations.pdf
│
└── images/
    ├── schematic.jpg
    ├── symbol.jpg
    ├── testbench.jpg
    ├── vtc.jpeg
    ├── vil_plot.png
    ├── vih_plot.jpeg
    └── waveforms.jpg
```

---

## 10. Limitations and Future Scope

* Optimize PMOS-to-NMOS sizing ratio ($W_p / W_n \approx 2.5\text{--}3.0$) to achieve symmetric $V_M \approx V_{DD}/2$ and balanced $t_{pLH} \approx t_{pHL}$.
* Perform layout design, DRC/LVS verification, and post-layout parasitic extraction (PEX).
* Evaluate subthreshold leakage, short-circuit power, and PVT corner variations.

---

## 11. Project Documentation & Downloads

| Document | Format | Link |
| :--- | :---: | :--- |
| **IEEE-Style Technical Report** | PDF | [View / Download Paper](CMOS_Inverter_Project_Paper.pdf) |
| **Project Presentation Slides** | PPTX | [Download Presentation](CMOS_Inverter_Presentation.pptx) |
| **Hand Design Calculations** | PDF | [View / Download Calculations](Static%20CMOS%20Inverter%20Design%20Calculations.pdf) |

---

## 12. Conclusion

This project demonstrates the schematic-level design and Spectre characterization of a $90\text{ nm}$ Static CMOS Inverter using `gpdk090`. The inverter achieves rail-to-rail output swing, static noise margins of $NM_L = 0.281\text{ V}$ and $NM_H = 0.489\text{ V}$, an average propagation delay of $246.1\text{ ps}$, and a dynamic power consumption of $1.00\ \mu\text{W}$ at $50\text{ MHz}$.

---

## 👥 Authors

* **Ankit Ghosh**
* **Debapriya Dey**  
Department of Electronics & Telecommunication Engineering (ETCE)  
Indian Institute of Engineering Science and Technology (IIEST), Shibpur

> **Project Scope:** This repository is intended for academic learning, circuit simulation, and technical reference. The reported values are based on the stated Cadence Virtuoso / Spectre simulation configurations.
