# Jal Prarambh — Smart Water Supply & El Niño Resilience Command Center

> **TGPCET Research & Innovations Cell Hackathon** — **PS-1.2**: *Smart Water Supply System for a City (Focus on Butibori Nagar Parishad)*

## What It Does
**Jal Prarambh** is an offline-safe, real-time hydraulic digital twin, El Niño demand forecaster, equitable valve allocation optimizer, and Non-Revenue Water (NRW) leak/theft detection platform tailored specifically to **Butibori Nagar Parishad (Nagpur, Maharashtra)**.

### Core Modules
1. **Hydraulic Digital Twin (`Command Center`)** — Interactive SCADA map of Butibori (Vena River corridor, NH-44, Central Railway, MIDC belt, Central WTP, 3 ESRs, and 8 supply zones totaling ~48,200 residents) with live animated water flow, ESR tank liquid gauges, click-to-inspect ward drawers, and manual valve overrides.
2. **El Niño Demand Forecasting Engine (`Demand Forecast`)** — Multi-factor climate demand model incorporating diurnal curves, Vidarbha heat elasticity (+2.4%/°C above 32°C), humidity/evaporation losses, 7-day reservoir drawdown outlook with 95% confidence band, and simulated backtest metrics (MAE, RMSE, MAPE, R²).
3. **Equitable Allocation Optimizer (`Allocation Optimizer`)** — Priority-weighted water-filling solver enforcing a **55 LPCD emergency lifeline floor** for domestic/tail-end wards while guaranteeing hospital/civic priority, computing **1 − Gini Equity Score**, and generating a **24-hour staggered solenoid valve schedule** (Gantt matrix) to preserve pressure at tail-end elevations.
4. **Leak, Burst & Theft Detection (`Leak & NRW Monitor`)** — Real-time WTP inflow vs. summed ward-meter mass balance monitor with Z-score anomaly flagging, one-click **Live Fault Injection** for demos, estimated `kL/hr` and `₹/day` loss tracking, and valve isolation with ESR-2↔ESR-3 bypass rerouting.
5. **IoT Edge & Pilot Blueprint (`IoT & Research`)** — 4-layer edge-to-SCADA architecture, ready-to-flash ESP32 firmware (`hardware/esp32_flow_node.ino`), and an indicative starter pilot BOM for Butibori Nagar Parishad.

## Quick Start
```powershell
npm.cmd install
npm.cmd run dev
```
Open `http://localhost:5173` in your browser. (Works 100% offline during the hackathon pitch — no external map tile API required!)

## 3-Minute Winning Judge Demo Flow
1. **Start on Command Center** (`Moderate El Niño` preset active): point out Butibori's real Vena River / NH-44 / MIDC layout and click **W-08 Railway West (Tail-End)** to show how AI scheduling rescues starved tail-end wards.
2. **Drag the El Niño Temperature / Inflow Deficit sliders** in the header: watch supply drop, stress shift amber/red, and LPCD equity automatically rebalance.
3. **Click `Allocation Optimizer`**: show Before vs. After (Fixed rotation leaves tail-end wards below 55 LPCD; Jal Prarambh lifts Equity Index and staggers MIDC loads off-peak in the 24-hour Gantt chart).
4. **Click `Demo: Trigger Pipe Burst`** on **Old Town CI Pipe (W-03)**: show the pulsing red burst ripple on the map, alert banner, spiking NRW % & ₹/day loss counter, then click **Isolate Valve & Reroute via Bypass** to resolve it live.
5. **Open `IoT & Research`**: show the starter pilot cost, ESP32 code, and honest **Data Provenance** note separating real Butibori civic context from simulated prototype telemetry.

## Data Provenance
- **Grounded Real Context:** Butibori Nagar Parishad (`20.9336° N, 79.0022° E`, PIN 441108 / 441122 MIDC), ~40k–49.5k municipal population, ~55 km network, Vena River & Wadgaon Dam raw water linkage, historical ~34–45 LPCD supply vs. 135 LPCD CPHEEO urban norm.
- **Simulated Telemetry:** Live flow, pressure, tank levels, and 30-day backtest metrics are driven by a transparent client-side hydraulic simulation engine ready to bind to MQTT/REST streams from field ESP32/LoRaWAN nodes.
