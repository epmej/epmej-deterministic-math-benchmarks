 # EPMEJ Deterministic Arithmetic Engines (`sqrt`, `cbq_epmej`, `ln`)

**High-speed, zero-RAM deterministic numerical libraries designed for FPU-less microcontrollers (ARM Cortex-M0/M0+, RISC-V RV32I) and energy-constrained IoT devices.**

---

## Key Performance Indicators (KPIs)

Compared to standard `libm` / `CMSIS-DSP` floating-point software emulation on FPU-less architectures:
* **Execution Speed:** **3.3× to 3.65× faster** (`O(1)` strictly bounded execution time)
* **CPU Energy Reduction:** **-70% to -73%** per operation (immediate *Race-to-Sleep*)
* **Memory Footprint:** **0 Bytes RAM / 0 Lookup Tables (LUT)**
* **Binary Code Size:** Ultra-compact (`< 80 Bytes` ROM)

---

## Core Modules

1. **`sqrt_epmej` (Square Root Engine):** Deterministic arithmetic decomposition for real-time RMS metering and signal processing.
2. **`cbq_epmej` (Cube Root Engine):** Single-step arithmetic approximation under the optimality condition $x^2 \ge 3|m|$ ($|x| \ge 1$), guaranteeing universal correction bounds ($\le 1/9$) and quadratic relative error control ($\varepsilon_{\text{rel}} \le \frac{1}{81x^2}$).
3. **`ln_epmej` (Natural Logarithm Engine):** Lightweight arithmetic approximation for sensor calibration and scientific computing.

---

## Industrial Applications & BOM Savings
* **Smart Grids & Metering:** Enables migration from costly FPU-equipped MCUs (e.g., Cortex-M4F) to low-cost FPU-less MCUs (Cortex-M0+), saving **€1.15 to €2.90 per unit** in mass production.
* **Embedded Colorimetry (CIELAB):** Real-time pixel conversion without hardware bottlenecks.
* **Battery-Powered IoT & Humanitarian Sensors:** Extends battery life by years on off-grid monitoring devices.

---

## Evaluation & Commercial Licensing

All source codes and internal mathematical implementations are **strictly proprietary and protected under Trade Secret & Copyright laws**.

* **Non-Confidential Technical White Papers:** Available in the repository files (English & French v3.0).
* **R&D Evaluation Kit:** Pre-compiled static libraries (`.a` / `.lib`) + C/C++ header (`epmej_math.h`) are available for hardware benchmarking upon signature of a **Mutual Non-Disclosure Agreement (NDA)**.

### Contact & Consulting
**James Djempe (EPMEJ)** — *Principal Researcher & Algorithm Architect*  
* **Email:** epmejd@gmail.com  
* **WhatsApp:** +237 697 778 96  
* **LinkedIn:** [James Djempe](https://linkedin.com)  

*© 2026 James Djempe (EPMEJ). All Rights Reserved.*
