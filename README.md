<div align="center">

<img src="public/waveguard-logo.png" alt="WAVEGUARD Logo" width="128" />

# WAVEGUARD
### Intelligent IoT Monitoring, Ocean Intelligence & Physics-Driven Tsunami Digital Twin for Wave Energy Converters

<p align="center">
  <img src="https://img.shields.io/badge/Frontend-React%2019%20%2B%20TypeScript%20%2B%20Vite%208-00E5FF?style=for-the-badge&logo=react&logoColor=030A14" alt="React 19" />
  <img src="https://img.shields.io/badge/3D%20Earth-CesiumJS%201.124%20%2B%20WebGL-0EA5E9?style=for-the-badge&logo=cesium&logoColor=white" alt="CesiumJS" />
  <img src="https://img.shields.io/badge/Digital%20Twin-Three.js%20r128-2DD4BF?style=for-the-badge&logo=threedotjs&logoColor=030A14" alt="Three.js" />
  <img src="https://img.shields.io/badge/Backend-FastAPI%20%2B%20Python%203.12-10B981?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Database-MySQL%208.0-F59E0B?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Edge%20IoT-ESP32%20%2B%20Wi--Fi%20Geo-F43F5E?style=for-the-badge&logo=espressif&logoColor=white" alt="ESP32" />
</p>

<p align="center">
  <strong>🌊 Monitor</strong> · <strong>🧲 Simulate</strong> · <strong>🌍 Track</strong> · <strong>⚠️ Protect</strong> · <strong>🔐 Verify</strong>
</p>

<p align="center">
  <a href="#-why-where--who-uses-waveguard">Why & Who</a> •
  <a href="#-system-architecture">Architecture</a> •
  <a href="#-specialized-platform-modules">Modules</a> •
  <a href="#-scientific-datasets--honest-provenance">Datasets</a> •
  <a href="#-api--database-reference">API & DB</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-future-scope">Future Scope</a>
</p>

</div>

---

## Visual Preview Gallery

<table>
  <tr>
    <td width="50%" align="center">
      <img src="public/images/ocean-map-bg.jpg" alt="WaveGuard Ocean Bathymetry Command Map" /><br/>
      <sub><strong>Global Ocean Command Map</strong> — Dark abyss bathymetry, 27 live ocean layers & global vessel corridors</sub>
    </td>
    <td width="50%" align="center">
      <img src="public/images/digital-twin-preview.jpg" alt="WaveGuard 3D Buoy Digital Twin" /><br/>
      <sub><strong>3D Buoy Digital Twin</strong> — White rectangular buoy & submerged linear induction generator</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="public/images/explorer-preview.jpg" alt="WaveGuard 3D Engineering Explorer" /><br/>
      <sub><strong>3D Engineering Explorer</strong> — Clickable component inspection across mechanical, power & IoT paths</sub>
    </td>
    <td width="50%" align="center">
      <img src="public/images/sensor-cutaway-preview.jpg" alt="WaveGuard Sensor Cutaway Architecture" /><br/>
      <sub><strong>Sensor & Electronics Cutaway</strong> — ESP32, HC-SR04, MPU6050, INA219, rectifier & test load</sub>
    </td>
  </tr>
</table>

---

## Executive Overview

**WAVEGUARD** is a full-stack **marine engineering digital twin, oceanographic intelligence platform, and IoT protection system** built around a **linear electromagnetic Wave Energy Converter (WEC)** prototype — featuring a **white rectangular floating buoy** coupled to a **submerged vertical induction coil & magnet assembly** (no rotating shafts, pulleys, belts, or DC motors).

It unifies **six major capabilities** inside a single cohesive Deep-Abyss & Bioluminescence interface:

1. **📡 Real-Time IoT Monitoring Dashboard** — Wave height, period, voltage/current/power, MPU6050 motion, HC-SR04 ultrasonic water level, INA219 diagnostics, cable health, alerts, and analytics charts.
2. **🧲 Interactive 3D Buoy Digital Twin & Explorer** — Three.js r128 engineering inspection (`SOLID`, `WIREFRAME`, `X-RAY`, `CABLE STRESS`, `ELECTROMAGNETIC`), immersive ocean showroom, multi-octave Gerstner waves, sea-state scenarios, and First-Person megatsunami wave-wall experience.
3. **🌍 CesiumJS 3D Ocean Earth** — Global animated ocean `Water` surface masked to real `1:10m` coastlines, **27 free scientific ocean data layers**, one-click **GEBCO 2026 `OCEAN DEPTH` bathymetry**, **15 maritime ports** with multi-port comparison graphs, and **global live AIS vessel tracking** (`Digitraffic Finland AIS` + `Open Waters AIS`).
4. **🌪️ `TSUNAMI SPACE` Physics Simulation Engine** — Dedicated Web Worker executing **Okada (1985)** finite rectangular fault dislocation + **2D Shallow-Water Equations (SWE)** on a staggered Arakawa C-grid with automatic CFL stability, coastal reflection, absorbing sponge edges, curved wavefront visualization, and real-time port ETA calculation.
5. **📍 GPS-Free ESP32 Wi-Fi Positioning** — Uses only the onboard ESP32 Wi-Fi scanner (`BSSID`, `RSSI`, `channel`) relayed over authenticated HTTPS to FastAPI → Google Geolocation API (with strict secret isolation and honest open-ocean unavailability states).
6. **🔐 Signed Lab Reports & OTP-Gated Mobile PWA** — HMAC-SHA256 digitally verified lab reports with custom SVG port-crest watermarks stored in MySQL 8.0, plus a 6-digit OTP-protected downloadable mobile web app with extreme-wave alarm signaling and remote account-delete wipe.

---

## 🎯 Why, Where & Who Uses WAVEGUARD

### Why This Project Exists
| Challenge in Marine Wave Energy | How WAVEGUARD Solves It |
|---|---|
| Physical buoys are expensive and risky to test repeatedly in storm/extreme sea states | Interactive 3D Digital Twin + multi-octave wave/surge/emergency simulations validate motion, stress & cutoff logic safely before sea trials |
| Offshore prototypes often lack dedicated GPS hardware due to cost/power/enclosure limits | GPS-free **ESP32 Wi-Fi BSSID positioning** resolves coordinates server-side with uncertainty radius & honest offline handling |
| Engineers need ocean bathymetry, live wave forecasts, vessel traffic & hardware health in one view | Unified **CesiumJS 3D Earth** merges 27 free ocean layers, 15 ports, global AIS ships & hardware diagnostics |
| Tsunami demonstrations are often fake expanding circles unrelated to physics or coastlines | Dedicated **Okada (1985) + 2D Shallow-Water Equation Web Worker** propagates waves across real `1:10m` coastlines with bathymetry-dependent speed & ETA |
| Lab reports and emergency alerts lack auditability and tamper resistance | MySQL-backed **Lab Engineer ID + HMAC-SHA256 signature verification** stamps green-tick verification + port emblem watermarks on every page |

### Where It Can Be Deployed
- **Coastal Wave-Energy Testbeds** (e.g., Chennai Marina / Ennore / Kattupalli / Puducherry / Bay of Bengal corridors)
- **University Marine Engineering, Renewable Energy & IoT Research Labs**
- **Port & Harbor Safety Monitoring Centers** (multi-port wave/current comparison & vessel proximity awareness)
- **Disaster-Preparedness & Tsunami Education Exhibits** (interactive space-to-ocean SWE propagation & historical megatsunami visualization)
- **Hackathons, Technical Exhibitions & Engineering Showcases** (zero-setup mock/demo mode alongside real hardware/API hooks)

### Who Will Use It
| User Role | Primary Workflow |
|---|---|
| **Marine / Mechanical Engineers** | Inspect buoy buoyancy, rod/coil relative velocity, electromagnetic flux, cable tension, and fault thresholds |
| **IoT / Embedded Developers** | Flash ESP32 firmware, monitor HC-SR04/MPU6050/INA219 sensors, run Wi-Fi positioning & offline buffers |
| **Oceanographers & Researchers** | Layer GEBCO bathymetry, NOAA/NASA/EMODnet data, compare 15 maritime ports, and run SWE tsunami propagation |
| **Lab Technicians & Safety Officers** | Generate time-bounded diagnostic reports, apply port-crest watermarks, verify digital signatures & audit logs |
| **Students & Educators** | Explore every component interactively in 3D, visualize energy/sensor/cloud workflows, and experience tsunami physics |

---

## 🏗️ System Architecture

```mermaid
flowchart TB
    subgraph EDGE["⚡ EDGE HARDWARE LAYER (WEC PROTOTYPE)"]
        direction LR
        BUOY["⬜ White Rectangular\nFloating Buoy"]
        GEN["🧲 Submerged Linear\nInduction Coil + Magnet"]
        SENS["📏 HC-SR04 · 📐 MPU6050\n⚡ INA219 · 🔌 Rectifier"]
        ESP["📟 ESP32 MCU\nWi-Fi Scanner & Telemetry"]
        BUOY --> GEN --> SENS --> ESP
    end

    subgraph BACKEND["🐍 FASTAPI BACKEND (Port 8008)"]
        direction TB
        AUTH["🔐 auth_router.py\nSignup / Login / Token Auth"]
        LOC["📍 location_router.py\nWi-Fi Scan → Google Geo"]
        OCEAN["🌊 ocean_api_router.py\nGEBCO · Open-Meteo · NOAA"]
        AIS["🚢 ais_service.py\nDigitraffic + Open Waters AIS"]
        REP["📜 reports_router.py\nHMAC-SHA256 Signed Reports"]
        MOB["📱 mobile_router.py\n6-Digit OTP PWA Bundle"]
        TSU["🌪️ tsunami_router.py\nLab Engineer OTP & Audit"]
    end

    subgraph DB["🗄️ MYSQL 8.0 DATABASE"]
        TABLES["users · devices · device_locations\nlocate_requests · lab_engineers\nsigned_reports · mobile_download_otps\nmobile_installs · tsunami_otps · tsunami_audit_log"]
    end

    subgraph FRONTEND["💻 REACT 19 + VITE 8 FRONTEND (Port 5173)"]
        direction LR
        DASH["📊 Mission Control\nDashboard & Charts"]
        CESIUM["🌍 CesiumJS 1.124 Earth\n27 Layers · Depth · Ships"]
        SWE["🧠 Tsunami Space Worker\nOkada + 2D SWE C-Grid"]
        TWIN["🧊 Three.js r128\nDigital Twin & FPV"]
        EXP["🔎 3D Engineering\nExplorer"]
        PWA["📲 Mobile PWA\nAlarm & Emergency Report"]
    end

    ESP -- "HTTPS BSSID + RSSI + Telemetry" --> LOC
    BACKEND <--> TABLES
    BACKEND -- "REST / JSON (Cached & Rate-Limited)" --> FRONTEND
    SWE -- "Zero-copy Float32Array" --> CESIUM
    DASH <--> CESIUM
    DASH <--> TWIN
    DASH <--> EXP
```

### Physical Prototype Energy & Signal Workflow

```mermaid
flowchart LR
    W["🌊 Ocean Waves"] --> B["⬜ White Rectangular Buoy"]
    B --> R["↕ Vertical Connecting Rod"]
    R --> G["🧲 Coil ↔ Magnet\nLinear Induction (AC)"]
    G --> REC["🔄 Bridge Rectifier (DC)"]
    REC --> INA["⚡ INA219\nVoltage / Current / Power"]
    INA --> LOAD["💡 Test Load"]
    INA --> ESP["📟 ESP32"]
    US["📏 HC-SR04 Ultrasonic"] --> ESP
    IMU["📐 MPU6050 Motion/Tilt"] --> ESP
    ESP -- "Wi-Fi / HTTPS" --> API["⚙️ FastAPI Backend"] --> DB[("🗄️ MySQL 8.0")] --> UI["💻 WAVEGUARD Dashboard"]
```

### `TSUNAMI SPACE` Numerical Solver Pipeline

```mermaid
flowchart LR
    SRC["🌋 Earthquake Parameters\nLat · Lon · Mw · Depth\nLength · Width · Slip · Strike · Dip"] --> OKADA["📐 Okada (1985)\nElastic Fault Dislocation\nu_z(x, y) Dipole Field"]
    MASK["🗺️ Local 1:10m Coastline Mask\n+ Chamfer Shelf Bathymetry H(x, y)"] --> WORKER["🧵 Web Worker (160×128)\nStaggered Arakawa C-Grid SWE\nAuto CFL Δt · Sponge Edges"]
    OKADA --> WORKER
    WORKER -- "Transferable Float32Array" --> RENDER["🌍 Cesium Curved Globe Renderer\nAmplitude Ramp + |∇η| Wavefront\nFault Plane + Live Port ETA"]
```

---

## 🧩 Specialized Platform Modules

### 1. 📊 Mission Control React Dashboard (`src/pages/DashboardPage.tsx`)
- **Theme:** Deep Abyss & Bioluminescence fusion palette (`#00E5FF` cyan, `#0EA5E9` ocean blue, `#2DD4BF` kelp teal, dark obsidian glass panels).
- **Dynamic Canvas Visuals (`src/components/fx/`):**
  - `ParticleMorphCanvas.tsx` — Interactive particle morphing canvas
  - `AmbientStarfieldCanvas.tsx` — Deep-space atmospheric backdrop
  - `EnergyFlowCanvas.tsx` — Live animated power/signal conduits
  - `LiveWaveCanvas.tsx` — Real-time waveform surface banner
  - `useGlassInteraction.ts` — Tactile glass specular hover & tilt physics
- **Complete Multi-Page Navigation:** `Dashboard`, `History`, `Analytics`, `Alerts`, `Device Location`, `Ocean Data`, `Reports` (renamed from Notes), `Mobile App`, `Settings`, `About`, and `Login`.
- **Custom Multi-Tone Flat Icon System (`src/components/ui/FlatIcons.tsx`, `FlatNavIcons.tsx`):** Every toolbar and navigation icon is a crisp, colorful, custom layered SVG emblem — zero generic icon clutter.

### 2. 🌍 CesiumJS 3D Ocean Earth (`src/components/CesiumGodEyeMap.tsx`)
Built on a **single persistent CesiumJS 1.124 Viewer** with **fixed-center nadir (`-90°`) camera flights**, **vertical zoom bar**, and **multi-touch support (`2F Zoom · 3F Rotate`)**:
- **Base Imagery Switcher:** `SAT` (Esri World Imagery) · `DARK` (CARTO Dark Matter) · `MAP` (OpenStreetMap).
- **`OCEAN LAYERS (27 Verified Free Layers)`** (`src/components/oceanLayerCatalog.ts`): Bathymetry, Navigation, Satellite Sea, and Waves & Currents — each independently toggleable with opacity slider & legend.
- **`OCEAN DEPTH` (Dedicated GEBCO 2026 Bathymetry Tool):** One-click switch between `GEBCO Relief`, `Depth Color`, `Esri Bathymetry`, `Trench Labels`, and `Sub-Ice Floor`, plus a `0m Shelf → -5km+ Trench` legend and quick jumps to **Mariana Trench (`-11 km`)** and **Bay of Bengal**.
- **`OCEAN MODES` (Global Animated Water Surface)** (`src/components/CesiumWaterSurface.ts`):
  - Powered by Cesium's native `Water` material over **100% of Earth's oceans** (`-180°..+180°`, `-85°..+85°`) masked to **Natural Earth `1:10m` coastlines** (`public/ocean/world-water-mask.png`, `4096×2048`, `312 KB`).
  - Dynamic sea-state modes: **`LIVE`** (driven by Open-Meteo `Hs`/`Tp`), **`CALM`**, **`MOD`**, **`ROUGH`**, **`EXTREME`**, **`SURGE`**, **`CYCLE`**, **`PLAY/PAUSE`**, **`ON/OFF`**, and live **`INTENSITY` slider (`0.4×–2.0×`)**.
  - Tuned per-mode `fadeFactor`, `frequency`, `amplitude`, `animationSpeed`, `specularIntensity`, and low-alpha map-matched tint so waves gel cleanly with `SAT`, `DARK`, and `MAP`.
- **`TSUNAMIS (7)` (Top 7 Historical Megatsunamis)** (`src/components/megatsunamisCatalog.ts`):
  - **#1** Lituya Bay, Alaska (1958) — `~520–524.6 m`
  - **#2** Tracy Arm, Alaska (2025) — `~481 m`
  - **#3** Mount St. Helens / Spirit Lake, WA (1980) — `~260 m`
  - **#4** Vajont Dam, Italy (1963) — `~235–250 m`
  - **#5** Taan Fiord / Icy Bay, Alaska (2015) — `~184–193 m`
  - **#6** Ambon Island / Banda Sea, Indonesia (1674) — `Up to ~100 m`
  - **#7** Storfjorden, Norway (1731) — `Up to ~100 m`
  - Features **radial-feathered local Cesium `Water`** (zero box seams) + smooth expanding hydrodynamic wave rings + one-click launch into **1st-Person 3D View** inside the Digital Twin.
- **`TSUNAMI SPACE` (Physics-Based 2D SWE + Okada Web Worker Engine)** (`src/tsunami/`):
  - Historical presets: **2004 Sumatra–Andaman (`Mw 9.1`)**, **1945 Makran (`Mw 8.1`)**, **2011 Tōhoku (`Mw 9.0`)**, **1960 Valdivia (`Mw 9.5`)**, plus **editable Okada fault parameters**.
  - Dedicated background **Web Worker (`160×128` Arakawa C-grid)** with real-time `Mw`, `Max |η|`, `Wave Speed`, `Distance`, `CFL dt`, `Max Depth`, and **live Port ETA table**.
  - Space-to-Ocean camera buttons: `SPACE`, `REGIONAL`, `SOURCE`, `FOLLOW`, `OCEAN`, `RESET`.
- **`PORTS (15)` & Multi-Port Comparison (`src/components/portsCatalog.ts`, `MultiPortComparison.tsx`):**
  - 15 verified harbor breakwater coordinates across Bay of Bengal, Arabian Sea, Andaman Sea, and Indian Ocean (`INMAA`, `INENR`, `INKAT`, `INPNY`, `INNPT`, `INTUT`, `INVTZ`, `INPRT`, `INHAL`, `INIXZ`, `INCOK`, `INNML`, `INMRM`, `INNSA`, `LKCMB`).
  - Individual spring-animated ON/OFF switches drive side-by-side live wave/current comparison charts.
- **`GLOBAL SHIPS` (Live AIS Tracking)** (`src/components/GlobalAisVessels.ts`, `backend/ocean/ais_service.py`):
  - Dual live feeds (**Digitraffic Finland AIS** + **Open Waters AIS**) with HTTP `429 Retry-After` backoff, `Semaphore(2)` throttling, disk snapshot caching, and marine-vessel filtering (`_is_valid_marine_vessel`) removing SAR aircraft/AtoN/inland spoof beacons.
  - Blue-box reticles strictly highlight **moving vessels**, with heading vectors, course arcs, vessel-type filters, and 21 worldwide jump regions.

### 3. 🧊 3D Digital Twin & 1st-Person Megatsunami Experience (`public/digital-twin.html`)
- **Exact Prototype Geometry:** White rectangular floating buoy, vertical connecting rod, upper/lower submerged mechanical assemblies, induction coil, magnet assembly, ESP32 enclosure, HC-SR04, MPU6050, INA219, rectifier, test load, and umbilical power cable.
- **Render Modes:** `SOLID`, `WIREFRAME`, `X-RAY`, `CABLE STRESS`, `ELECTROMAGNETIC`, `MECHANICAL INSPECTION`.
- **Dual Environments:** Engineering Tank Lab **and** Immersive Ocean Showroom (multi-octave trochoidal Gerstner waves, 360-particle crest spray, underwater rays, fish schools, distant ship proximity alert).
- **1st-Person Tsunami View (`FPV`):** Drops camera to waterline eye level looking up at the curling solitary bore wall — mouse-drag look-around, wave heave/roll, impact shake, underwater engulfment wash, geography-matched palettes, and synthesized **Web Audio surf + sub-bass rumble** (muffles underwater).
- **Lab-Engineer OTP Gate:** Built in MySQL (`tsunami_router.py`); temporarily toggleable via `TSUNAMI_OTP_REQUIRED` in `public/digital-twin/simulation.js` (`false` for testing on current branch).
- **Simulated Subsystems:** Battery/BMS SoC, offline microSD buffer & burst sync, simulated GPS drift & geofence, remote ESP32 commands, sensor/cable fault injection, biofouling drag, and audible alarms.

### 4. 🔎 3D Engineering Explorer (`public/explorer.html`)
- Standalone 360° interactive showroom with **searchable component explorer**, individual clickable 3D parts, animated color-coded connection flows (**Mechanical**, **Electrical**, **Sensor Signals**, **Wireless/Cloud**), 10 camera presets, and step-by-step system workflow explanations.

### 5. 📍 GPS-Free ESP32 Wi-Fi Positioning (`esp32/`, `backend/wifi_geolocation_service.py`)
- Scans nearby Wi-Fi APs (`BSSID`, `RSSI`, `channel`), filters broadcast/reserved/locally administered MACs, deduplicates, sorts by signal strength, and posts over authenticated HTTPS to `POST /api/v1/device/location/wifi-scan`.
- Backend invokes **Google Geolocation API** (`considerIp: false`) — the Google API key **never** touches ESP32 firmware or frontend JavaScript.
- Classifies accuracy (`HIGH`, `MEDIUM`, `LOW`, `UNAVAILABLE`) and refuses to fabricate coordinates when open-ocean Wi-Fi APs are absent.

### 6. 📜 Signed Lab Reports & Port Watermarks (`src/pages/NotesPage.tsx`, `backend/reports_router.py`)
- Lab technicians export diagnostic reports filtered by custom time range with their **Account Name & Technician ID**.
- Every page stamps the selected port's **custom circular SVG emblem crest watermark** (`src/lib/portSymbols.ts`).
- Authorized Lab Engineers verify reports using their ID → **HMAC-SHA256 signature** recorded in MySQL `signed_reports`; **green verified tick appears ONLY after verified approval**.

### 7. 📱 OTP-Gated Downloadable Mobile PWA (`src/pages/MobileDownloadPage.tsx`, `backend/mobile_router.py`)
- Generates a refreshable **6-digit MySQL OTP** required to download/activate the mobile bundle (`manifest.webmanifest` + `sw.js`).
- Mirrors the full dashboard on mobile with **extreme/rough wave surge alarm signaling**, emergency report export (port watermarked, **no** green verification tick in emergency mode), and **automatic account-delete wipe**.

---

## 🛠️ Complete Technology Stack

| Layer | Technologies & Exact Packages |
|---|---|
| **Frontend Core** | React `19.3.1`, TypeScript `~7.0.2`, Vite `8.4.3`, React Router `7.18.8`, Tailwind CSS `3.4.19`, Recharts `3.11.3`, Supabase JS client `2.120.1` |
| **3D & Geospatial** | CesiumJS `1.124` (CDN), Three.js `r128`, WebGL, Native Cesium `Water` Material, Web Workers (`Float32Array` Transferable) |
| **Physics & Numerics** | Okada (1985) fault dislocation, 2D linearized/shoaling Shallow-Water Equations (Arakawa C-grid, CFL stability), Gerstner trochoidal waves |
| **Backend API** | FastAPI `>=0.115.0`, Uvicorn `>=0.30.0`, Pydantic `>=2.7.0`, HTTPX `>=0.27.0`, python-dotenv `>=1.0.1`, PyMySQL `>=1.1.0`, Pytest `>=8.0.0` |
| **Database** | MySQL `8.0` (10 relational tables) + optional Supabase auth integration |
| **Edge Firmware** | Arduino-ESP32 (`waveguard_esp32.ino`, `wifi_positioning.h`), HC-SR04, MPU6050, INA219 |
| **Audio & PWA** | Browser Web Audio API (procedural ocean surf & alarms), Service Worker (`sw.js`), Web App Manifest |
| **Tooling & Hosting** | `oxlint 1.97.0`, `tsc -b`, Git checkpoint tags, Vercel-ready SPA routing (`vercel.json`) |

### Key Architectural Advantages
- **Zero Main-Thread Stutter:** Heavy 2D SWE tsunami calculations execute off-thread inside a dedicated Web Worker with zero-copy `Float32Array` transfers.
- **Zero Duplicate 3D Engines:** Every ocean layer, vessel, port, depth grid, and tsunami wave attaches cleanly onto **one single CesiumJS `Viewer`**.
- **Built-In Security Separation:** API keys (`GOOGLE_GEOLOCATION_API_KEY`, `AUTH_TOKEN_SECRET`, `DEVICE_API_KEY`, MySQL credentials) live strictly on the backend — never bundled into client JS or ESP32 firmware.
- **Graceful Resilience:** HTTP `429 Retry-After` cooldowns, disk snapshot caching for AIS traffic, offline ESP32 scan buffering, and rollback-tagged Git checkpoints.
- **Radical Data Honesty:** Every metric clearly distinguishes **`LIVE`**, **`MODEL ANALYSIS`**, **`HISTORICAL_REFERENCE`**, **`SIMULATED_SWE`**, and **`MOCK SIMULATION`**.

---

## 📊 Scientific Datasets & Honest Data Provenance

| Source / Dataset | Access Method | Usage in WAVEGUARD | Provenance Status |
|---|---|---|---|
| **GEBCO 2026 Global Bathymetry** | Live WMS (`wms.gebco.net/mapserv`) | `OCEAN DEPTH` shaded relief, color depth map, sub-ice floor, TID | `MODEL_ANALYSIS` (Live WMS) |
| **Natural Earth `1:10m` Land Mask** | Local `public/ocean/world-water-mask.png` | Global Cesium `Water` coastline mask & SWE land reflection | `REAL GEOGRAPHY` (Offline) |
| **Open-Meteo Marine API** | Live HTTP via FastAPI `/api/ocean/waves` | Live `Hs`, `Tp`, wave direction, swell & current for all 15 ports | `LIVE FORECAST` |
| **Digitraffic Finland AIS** | Live HTTPS (cached & throttled) | Real-time Baltic/North Europe vessel positions, SOG, COG | `LIVE AIS` |
| **Open Waters AIS** | Live HTTPS (`Semaphore(2)` + `429` backoff) | Global maritime vessel positions (with marine spoof filtering) | `LIVE AIS` (rate-limit safe) |
| **Esri World Imagery / Ocean Base** | Free XYZ tiles | `SAT` basemap & ocean bathymetry reference tiles | `SATELLITE IMAGERY` |
| **CARTO Dark / OpenStreetMap / OpenSeaMap** | Free XYZ tiles | `DARK`, `MAP`, and nautical buoy/seamark overlays | `PUBLIC CARTOGRAPHY` |
| **NASA GIBS / EMODnet Bathymetry** | Free WMTS / XYZ tiles | Blue Marble seafloor & European rainbow bathymetry | `SATELLITE / MODEL` |
| **Google Geolocation API** | Backend HTTPS POST (key required) | GPS-free ESP32 Wi-Fi BSSID → lat/lng/accuracy | `LIVE` (when key configured) |
| **USGS / Historical Megatsunami Refs** | Curated static presets | 4 earthquake sources + 7 megatsunami run-up incidents | `HISTORICAL_REFERENCE` |
| **SWE Depth Grid & Buoy Physics** | Parametric shelf model + Okada + SWE | Tsunami wave propagation & WEC telemetry when hardware offline | `SIMULATED_SWE` / `MOCK` |

> **Honesty Disclaimer:** Local GEBCO NetCDF/GeoTIFF seabed rasters are not bundled in the repository (`local_mesh_available: false`); the SWE solver uses the real `1:10m` coastline mask paired with a parametric coastal-distance shelf/slope/abyss depth profile. All simulated tsunami waves, port ETAs, and mock WEC sensor streams are **educational/engineering visualizations — never operational warnings or sea-trial measurements**.

---

## 🗄️ API & Database Reference

### FastAPI Endpoints (`http://localhost:8008`)
| Router | Method & Path | Purpose |
|---|---|---|
| **Auth** | `POST /api/v1/auth/signup` · `/login` · `GET /me` · `POST /logout` | Account authentication (MySQL) |
| **Location** | `POST /api/v1/device/location/wifi-scan` | ESP32 BSSID/RSSI → Google Geolocation API |
| | `GET /api/v1/device/{id}/location/latest` · `/history` · `GET /devices/locations` | Latest fix, trail & multi-device pins |
| | `POST /api/v1/device/{id}/location/locate-request` · `/device/location/manual` | On-demand locate & manual reference pin |
| **Ocean** | `GET /api/ocean/bathymetry` · `/waves` · `/status` · `/datasets` · (plus AIS routes) | Scientific ocean layers, forecasts & live AIS |
| **Reports** | `GET/POST /api/v1/reports/engineers` · `POST /register` · `POST /{id}/verify` | HMAC-SHA256 lab report registry & verification |
| **Mobile PWA** | `GET /api/v1/mobile/info` · `POST /otp/refresh` · `/verify-otp` · `DELETE /account/{id}` · `GET /download-bundle` | OTP-gated downloadable app & remote wipe |
| **Tsunami OTP** | `POST /api/v1/tsunami/request-otp` · `/verify-otp` · `GET /audit` | Lab Engineer OTP authorization & audit log |

### MySQL 8.0 Tables (`backend/mysql_db.py`)
`users` · `devices` · `device_locations` · `locate_requests` · `lab_engineers` · `signed_reports` · `mobile_download_otps` · `mobile_installs` · `tsunami_otps` · `tsunami_audit_log`

---

## 📁 Project Structure

```text
Wavegaurd/
├── esp32/
│   └── waveguard_esp32/
│       ├── waveguard_esp32.ino        # Main ESP32 firmware
│       └── wifi_positioning.h         # BSSID/RSSI Wi-Fi scanning & upload module
├── backend/
│   ├── main.py                        # FastAPI app entry (port 8008)
│   ├── mysql_db.py & mysql_schema.sql # MySQL 8.0 pool & 10-table schema
│   ├── auth_router.py                 # User auth API
│   ├── location_router.py             # Wi-Fi positioning endpoints
│   ├── wifi_geolocation_service.py    # Google Geolocation API integration
│   ├── reports_router.py              # HMAC-SHA256 signed lab reports
│   ├── mobile_router.py               # 6-digit OTP PWA download & account wipe
│   ├── tsunami_router.py              # Lab Engineer OTP audit gate
│   ├── ocean/
│   │   ├── ocean_api_router.py        # Ocean data & metadata endpoints
│   │   ├── ocean_adapters.py          # Open-Meteo / GEBCO / NOAA adapters
│   │   ├── ais_service.py             # Dual live AIS feeds + 429 cache protection
│   │   ├── ingest_gebco.py            # Optional local GEBCO GeoTIFF/NetCDF ingest
│   │   └── ocean_cache.py             # Server-side response cache
│   └── tests/                         # Pytest backend & Wi-Fi geo test suites
├── public/
│   ├── digital-twin.html              # Three.js r128 Digital Twin & FPV Tsunami host
│   ├── digital-twin/                  # simulation.js · scene.js · ui.js
│   ├── explorer.html & explorer/      # 360° interactive component explorer
│   ├── globe.html & globe/            # Standalone globe viewer
│   ├── ocean/world-water-mask.png     # 4096×2048 Natural Earth 1:10m ocean mask
│   ├── images/                        # Custom dark-ocean preview artwork
│   ├── manifest.webmanifest & sw.js   # Downloadable PWA manifest & service worker
│   └── waveguard-logo.png             # Brand shield emblem & favicon source
└── src/
    ├── pages/                         # 11 React pages (Dashboard, OceanData, Location, etc.)
    ├── components/
    │   ├── CesiumGodEyeMap.tsx        # Core CesiumJS 1.124 3D Ocean Earth
    │   ├── CesiumWaterSurface.ts      # Global Water shader + feathered tsunami patch
    │   ├── oceanLayerCatalog.ts       # 27 verified free ocean data layers
    │   ├── portsCatalog.ts            # 15 verified maritime port breakwaters
    │   ├── megatsunamisCatalog.ts     # Top 7 historical megatsunami incidents
    │   ├── GlobalAisVessels.ts        # Blue-box live ship tracking UI helpers
    │   ├── MultiPortComparison.tsx    # ON/OFF switches & live comparison charts
    │   ├── fx/                        # Particle morph, wave & glass interaction canvases
    │   └── ui/                        # Multi-tone FlatIcons & industrial glass cards
    ├── tsunami/
    │   ├── tsunamiModels.ts           # Earthquake presets & provenance types
    │   ├── okadaSource.ts             # Okada (1985) fault dislocation model
    │   ├── bathymetryAdapter.ts       # 1:10m coastline + shelf depth builder
    │   ├── tsunamiWorker.ts           # 2D SWE Arakawa C-grid Web Worker
    │   ├── CesiumTsunamiSpaceRenderer.ts # Curved wavefront & Port ETA renderer
    │   └── TsunamiSpacePanel.tsx      # Tactical space-to-ocean control panel
    ├── lib/                           # portSymbols.ts · reportGenerator.ts
    └── services/                      # dataService.ts · mockEngine.ts · thresholdChecker.ts
```

---

## ⚡ Quick Start

### 1. Prerequisites
- **Node.js** `20+` (`npm`)
- **Python** `3.11+` (`pip`)
- **MySQL** `8.0` running locally on `127.0.0.1:3306`

### 2. Configure Environment Files (Never Commit `.env`!)
Copy `backend/.env.example` → `backend/.env` and fill in your local values:

```env
DB_ENGINE=mysql
MYSQL_HOST=127.0.0.1
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=YOUR_MYSQL_PASSWORD
MYSQL_DATABASE=waveguard
AUTH_TOKEN_SECRET=YOUR_RANDOM_SECRET
DEVICE_API_KEY=YOUR_DEVICE_API_KEY
GOOGLE_GEOLOCATION_API_KEY=YOUR_OPTIONAL_GOOGLE_GEO_KEY
ALLOWED_ORIGINS=http://localhost:5173
```

### 3. Install & Launch Backend (Port `8008`)
```bash
python -m pip install -r backend/requirements.txt
python -m uvicorn backend.main:app --host 0.0.0.0 --port 8008
```

### 4. Install & Launch Frontend (Port `5173`)
```bash
npm install
npm run dev
```
*(Windows PowerShell users with script execution restrictions: use `npm.cmd install` and `npm.cmd run dev`.)*

### 5. Build, Lint & Run Backend Tests
```bash
npm run lint
npm run build
pytest backend/tests
```

### 6. Key Local Routes
- **Main Dashboard:** `http://localhost:5173/`
- **3D Ocean Earth & Tsunami Space Sim:** `http://localhost:5173/ocean-data`
- **3D Buoy Digital Twin & FPV Tsunami:** `http://localhost:5173/digital-twin.html`
- **3D Engineering Explorer:** `http://localhost:5173/explorer.html`
- **Mobile PWA Download (OTP-Gated):** `http://localhost:5173/mobile-download`
- **FastAPI Docs (Swagger):** `http://localhost:8008/docs`

---

## 🔄 Git Checkpoints & Rollback Guide

| Tag / Branch | Description |
|---|---|
| **`version-41-tsunami-space-swe-okada`** *(branch `tsunami-space-sim`)* | Independent Okada (1985) + 2D SWE Web Worker Tsunami Space View integrated non-destructively |
| **`version-40-ocean-depth-clean-tsunami-icons`** *(branch `hologram`)* | Real GEBCO 2026 `OCEAN DEPTH`, feathered tsunami water, multi-tone toolbar Flat Icons (Hologram removed) |
| **`version-39-tsunami-unlocked-local-water`** | Temporarily unlocked Tsunami OTP gate + local water patches for testing |
| **`version-38-hologram-3d-buildings`** | Optional GPU `CustomShader` OSM 3D Hologram Buildings (requires free Cesium Ion token) |
| **`version-37-megatsunamis-fpv`** *(branch `simulation`)* | Top 7 historical megatsunamis + First-Person 3D wave-wall ride & Web Audio rumble |
| **`version-36-separate-ocean-modes-buoy-sim`** | Separated global `OCEAN MODES` from `BUOY SIM` with dynamic `fadeFactor` & intensity slider |
| **`version-32-verified-port-coordinates`** *(branch `feat/waveguard-3d-explorer`)* | Verified official harbor breakwater coordinates for all 15 maritime ports |

```bash
# Safely inspect or roll back to any checkpoint:
git checkout version-40-ocean-depth-clean-tsunami-icons
git checkout version-32-verified-port-coordinates
```

---

## 🚀 Future Scope & Roadmap

- [ ] **Local GEBCO 2026 GeoTIFF / NetCDF Ingestion** — Feed real 15 arc-second seabed elevation directly into the 2D SWE solver via `backend/ocean/ingest_gebco.py` for true seafloor trench refraction & coastal inundation mapping.
- [ ] **Nonlinear SWE + Wetting/Drying Run-Up** — Upgrade the solver with wetting/drying coastal cells and Copernicus DEM land elevation for true inland flooding estimates.
- [ ] **Live Hardware Field Deployment** — Stream real ESP32 + HC-SR04 + MPU6050 + INA219 telemetry over TLS MQTT into MySQL & compare live sea-trial power against Digital Twin predictions.
- [ ] **NOAA DART Buoy Assimilation** — Overlay live deep-ocean tsunami buoy pressure anomalies alongside SWE forecast wavefronts.
- [ ] **Optional Satellite / LoRaWAN Backhaul** — Enable true open-ocean location tracking beyond coastal Wi-Fi range.
- [ ] **Cloud Deployment** — Host the React SPA on Vercel (`vercel.json` preconfigured), paired with a managed FastAPI + MySQL cloud backend.
- [ ] **Re-enable Production OTP Gate** — Flip `TSUNAMI_OTP_REQUIRED = true` in `public/digital-twin/simulation.js` for locked production deployments.
- [ ] **Native Android / iOS Packaging** — Wrap the existing OTP-gated PWA with Capacitor for native push notifications during extreme wave surge alarms.

---

## ⚠️ Important Safety & Attribution Notes

- **Simulated vs. Real Data:** Always check each panel's provenance badge (`LIVE`, `MODEL_ANALYSIS`, `HISTORICAL_REFERENCE`, `SIMULATED_SWE`, `MOCK`). Do not use simulated tsunami ETAs, wave heights, or power figures for real maritime safety or structural engineering decisions.
- **Secrets Hygiene:** Never commit `.env`, `backend/.env`, database passwords, `GOOGLE_GEOLOCATION_API_KEY`, `AUTH_TOKEN_SECRET`, or `DEVICE_API_KEY`.
- **Credits & Open Data:** GEBCO Compilation Group · Copernicus Marine Service · NOAA · NASA GIBS · EMODnet · Open-Meteo Marine · Digitraffic Finland AIS · Open Waters AIS · Natural Earth · Esri · OpenStreetMap · OpenSeaMap · CesiumJS · Three.js.

---

<div align="center">
  <sub>Built with engineering precision for ocean energy monitoring, maritime situational awareness, and tsunami physics education.</sub><br/>
  <strong>WAVEGUARD — Protect the Buoy. Understand the Ocean.</strong>
</div>
