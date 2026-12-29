# AEGIS-LEO (FDS-6.0)
**Real-Time Orbital Surveillance, Launch Commit Console & Health-Aware Collision Avoidance**

[![Live Demo](https://img.shields.io/badge/LIVE_DEMO-GitHub_Pages-0ea5e9?style=for-the-badge&logo=github)](https://tejasyadav963-boop.github.io/aegis-leo/)
[![Ephemeris Bot](https://img.shields.io/badge/EPHEMERIS-Auto--Sync_3h-22c55e?style=for-the-badge&logo=githubactions)](./.github/workflows/update-ephemeris.yml)
[![Track](https://img.shields.io/badge/Beyond_Tomorrow_Summit_Ch._02-SpaceTech-1e293b?style=for-the-badge)](https://beyondtomorrowsummit.com/)
[![License](https://img.shields.io/badge/License-MIT-64748b?style=for-the-badge)](#license)

> **Live Interactive Console:** [https://tejasyadav963-boop.github.io/aegis-leo/](https://tejasyadav963-boop.github.io/aegis-leo/)

---

## Why I Built This (From CubeSat Hardware to Flight Dynamics)

While building and prototyping compact **CubeSat and robotics systems** from scratch—working with tight power budgets, microcontrollers like ESP32/Arduino, sensors, and limited onboard compute—I noticed a gap that student teams and small-sat builders hit almost immediately.

Getting a satellite designed is hard enough, but **actually operating it in Low Earth Orbit (LEO)** requires expensive enterprise tools that live in separate silos:
* **Launch & Mission Planning** tools tell you weather and basic trajectories, but rarely factor in live space weather, orbital shell congestion, or 5-year de-orbit compliance in one place.
* **Space Domain Awareness (SDA)** trackers show dots in orbit, without letting you inspect an object, predict its next 90-minute path, or calculate a quick ground-station Doppler pass.
* **Collision Avoidance** systems often assume a spacecraft is 100% healthy—telling a tiny CubeSat to fire a burn even if its battery is browning out in Earth's shadow or its thruster is overheating.

I built **AEGIS-LEO** as a solo project to bridge those gaps in a single, zero-install browser console: powered by **live automated orbital data**, **real SGP4 physics**, and **health-aware decision logic** that anyone—from a student CubeSat team to an independent researcher—can open and run in seconds.

---

## Key Capabilities

### 1. Mission Design & Live Launch Commit (`MISSION`)
* **Custom Spacecraft Builder:** Configure presets (`3U SSO`, `6U LEO`, `ISS Rendezvous`, `GTO`) or design a custom satellite (mass, altitude, inclination, max wind limit) and immediately visualize its **3D target orbit ring** and **ascent arc**.
* **Live Meteorology & Space Weather:** Evaluates launch readiness (`GO / HOLD / NO-GO`) using real-time **Open-Meteo** wind/gust/cloud/precipitation data and **NOAA SWPC Kp-Index** geomagnetic telemetry.
* **Launch Physics:** Computes required launch azimuth ($\sin A_z = \cos i / \cos \phi$), orbital velocity, period, and Earth-rotation velocity boost.
* **Sustainability & Power Budget:** Calculates **Shell Congestion** (±25 km altitude, ±5° inclination), **5-Year De-Orbit Δv** (lowering perigee to 150 km), approximate natural decay, orbital sunlight/eclipse split, and recommended solar/battery sizing.
* **Shareable Mission Links:** Encodes coordinates and spacecraft profile directly into URL parameters.

### 2. Interactive Launch Ops Sequencer (`LAUNCH OPS`)
* Live `T-00:15 → SECO` ascent simulator tracking altitude, velocity, downrange distance, and axial G-load.
* Real-time **Altitude** and **G-Load / Max-Q** `Chart.js` telemetry plots.
* Optional **Voice Callouts** via the browser's Web Speech API and a persistent SpaceX-style bottom milestone strip (`T-0 ▸ MAX-Q ▸ MECO ▸ SECO`).

### 3. Real-Time Space Traffic & Surveillance (`SPACE TRAFFIC`)
* **Automated Live Catalog:** A GitHub Actions workflow (`update-ephemeris.yml`) fetches fresh TLE sets (stations, CubeSats, Starlink, and tracked debris) every 3 hours and commits them to `data/ephemeris.json`, avoiding browser CORS/rate-limit failures.
* **True 3D Raycasting (Click Any Dot):** Click any object directly on the 3D globe to inspect its live TLE metadata (NORAD ID, altitude, velocity, inclination, lat/lon, period, range to pad) and draw its **90-minute predicted orbit** plus **3D horizon visibility footprint**.
* **RF Link Budget & Doppler:** Computes live slant range, Free-Space Path Loss (UHF 435 MHz), and approximate Doppler shift over the selected ground station.
* **CCSDS-Style CDM Export:** Downloads a formatted Conjunction Data Message (`.txt`) for any selected encounter.
* **Debris Breakup Preview:** Simulates a local fragmentation cloud around any selected debris object to visualize Kessler-cascade shell risk.

### 4. Health-Aware Collision Avoidance (`FDIR`)
* Simulates 4 coupled spacecraft health scenarios and contrasts a **Naive Burn** against **AEGIS-LEO's Adapted Strategy**:
  1. **Nominal:** Standard single-impulse prograde burn.
  2. **Eclipse Brownout (Low SoC in Shadow):** Sheds payload power and delays burn until sunlight.
  3. **Thermal Spike (91°C Thruster):** Splits into pulsed micro-burns with radiative cooling gaps.
  4. **Thruster Failure (Zero Fuel):** Switches to **Differential Drag** attitude phasing to dodge debris without propulsion.

---

## Architecture & Data Flow

```text
GitHub Actions Cron (every 3 hrs)
   ├── CelesTrak GP/TLE API (+ backup TLE API) ──┐
   └── NOAA SWPC Planetary Kp-Index ─────────────┼──► data/ephemeris.json
                                                 ▼
Browser Client (index.html — GitHub Pages)
   ├── Three.js 3D Globe (NASA Blue Marble, Procedural Sun Corona & Cratered Moon)
   ├── satellite.js (Real-time SGP4 propagation & 90-min orbit prediction)
   ├── Open-Meteo API (Live surface wind, gusts, clouds & precipitation)
   └── Chart.js (Ascent, Max-Q & live FDIR telemetry sparklines)
