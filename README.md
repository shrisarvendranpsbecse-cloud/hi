
<div align="center">

# 🌊 WAVEGUARD
### INTELLIGENT MARINE IoT MONITORING & OCEANOGRAPHIC DIGITAL TWIN

**Explore the Ocean. Understand the Waves. Protect Marine Infrastructure.**

An integrated marine engineering platform combining IoT-based Wave Energy Converter monitoring, 3D oceanographic visualisation, real-world marine datasets, and physics-driven tsunami simulation.

<br/>

![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-7-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![CesiumJS](https://img.shields.io/badge/CesiumJS-3D%20Earth-6CADDF?style=for-the-badge)
![Three.js](https://img.shields.io/badge/Three.js-3D%20Digital%20Twin-black?style=for-the-badge&logo=threedotjs)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-IoT-E7352C?style=for-the-badge)

<br/>

**MONITOR · SIMULATE · ANALYSE · PROTECT · VERIFY**

</div>

---

# 🌐 01. About WAVEGUARD

WAVEGUARD is an integrated marine technology platform designed to monitor, simulate, and analyse ocean environments while protecting Wave Energy Converter (WEC) prototypes.

The project combines six major engineering domains:

- 🌊 Oceanographic data intelligence.
- ⚙️ Wave Energy Converter digital twin.
- 🌍 Global 3D Earth and bathymetry exploration.
- 🧮 Physics-driven tsunami simulation.
- 📡 ESP32-based IoT monitoring and positioning.
- 🔐 Secure laboratory reporting and mobile access.

Unlike conventional marine monitoring demonstrations, WAVEGUARD connects the physical engineering prototype with a geospatial digital environment and a numerical tsunami simulation engine.

Our goal is to create a unified workspace where marine engineers, researchers, embedded developers, and students can understand ocean conditions, inspect device behaviour, and explore potential marine hazards.

---

# 🚨 02. The Problem We Are Solving

Marine engineering and offshore energy development face several challenges.

| Real-world problem | Our solution |
|---|---|
| Offshore testing is expensive and risky. | Interactive 3D engineering digital twin. |
| Marine telemetry is disconnected from oceanographic information. | Unified monitoring and ocean intelligence dashboard. |
| Conventional tsunami animations lack physical modelling. | Okada-based fault displacement and 2D SWE solver. |
| Low-cost marine devices may lack dedicated GPS. | Wi-Fi access-point positioning workflow. |
| Marine data is difficult to interpret spatially. | CesiumJS global 3D ocean environment. |
| Laboratory reports need traceability. | HMAC-SHA256 verified reporting workflow. |
| Offshore connectivity is unreliable. | Offline buffering and synchronisation concepts. |

### 💡 Our Engineering Approach

Instead of treating these problems independently, WAVEGUARD connects hardware, software, scientific datasets, and numerical simulation into one platform.

---

# 👥 03. Who Will Use WAVEGUARD?

<table>
<tr>
<td width="50%">

### ⚙️ Marine Engineers

- Inspect floating buoy movement.
- Analyse mechanical assemblies.
- Monitor simulated cable stress.
- Study wave-energy conversion.
- Test protection behaviour.

</td>
<td width="50%">

### 📡 IoT & Embedded Engineers

- ESP32 sensor integration.
- Device telemetry.
- Wi-Fi positioning.
- Offline data synchronisation.
- Hardware diagnostics.

</td>
</tr>
<tr>
<td>

### 🌊 Oceanographers & Researchers

- Bathymetry exploration.
- Ocean data analysis.
- Tsunami propagation research.
- Maritime port comparison.
- Geospatial visualisation.

</td>
<td>

### 🎓 Students & Educators

- Learn marine engineering.
- Explore interactive 3D systems.
- Understand electromagnetic induction.
- Study tsunami physics.
- Demonstrate IoT applications.

</td>
</tr>
</table>

### 📍 Where Can It Be Used?

- Coastal research laboratories.
- Marine engineering institutions.
- Wave-energy research facilities.
- Port monitoring and educational environments.
- Oceanographic research demonstrations.
- University laboratories and engineering hackathons.

**Primary study region:** Bay of Bengal, Chennai coastal corridor and Indian Ocean.

**Extended capability:** Global oceanographic and geospatial visualisation.

---

# 🏗️ 04. Complete System Architecture

WAVEGUARD follows a modular architecture that separates physical hardware, frontend visualisation, numerical computation, backend services, and database storage.

```mermaid
flowchart TB

    subgraph HARDWARE["⚙️ HARDWARE LAYER"]
        WEC["Wave Energy Converter"]
        ESP["ESP32 Controller"]
        SENSORS["HC-SR04 | MPU6050 | INA219"]
        WIFI["Wi-Fi Access Point Scanner"]

        WEC --> SENSORS
        SENSORS --> ESP
        ESP --> WIFI
    end

    subgraph FRONTEND["🌐 FRONTEND LAYER"]
        DASH["React Mission Control"]
        TWIN["Three.js Digital Twin"]
        EARTH["CesiumJS 3D Ocean Earth"]
        TSU["TSUNAMI SPACE"]
        PWA["Mobile PWA"]
    end

    subgraph COMPUTE["🧮 COMPUTATION LAYER"]
        WORKER["Web Worker"]
        OKADA["Okada Fault Model"]
        SWE["2D Shallow Water Equations"]
        API["FastAPI Backend"]
        GEO["Wi-Fi Geolocation"]
        OCEAN["Ocean Data & AIS Services"]
        REPORT["Report & OTP Services"]
    end

    subgraph DATABASE["🗄️ STORAGE LAYER"]
        MYSQL[("MySQL 8")]
        CACHE[("Data Cache")]
    end

    ESP --> API
    WIFI --> GEO
    DASH --> API
    EARTH --> OCEAN
    TSU --> WORKER
    WORKER --> OKADA
    OKADA --> SWE
    TWIN --> DASH
    PWA --> API
    API --> MYSQL
    GEO --> MYSQL
    REPORT --> MYSQL
    OCEAN --> CACHE
```

### Architecture Principles

- Independent 3D engines for their respective responsibilities.
- Background numerical computation through Web Workers.
- Backend-controlled sensitive operations.
- Centralised data provenance.
- Modular extensions without rewriting working subsystems.
- Separate simulated data from real observations.

---

# ⚙️ 05. Wave Energy Converter — Physical Prototype

WAVEGUARD preserves a specific linear electromagnetic generator architecture.

<details>
<summary><b>🔍 Physical prototype design</b></summary>

The prototype consists of:

1. White rectangular floating buoy.
2. Vertical connecting rod.
3. Moving magnet assembly.
4. Submerged linear induction coil.
5. Spring and damping arrangement.
6. Rectifier and electrical measurement stage.
7. ESP32 monitoring controller.

**Reference tank dimensions:** 90 cm × 50 cm.

</details>

### How Does It Work?

```mermaid
flowchart TD

    A["🌊 Ocean Wave Motion"]
    B["⬜ Floating Rectangular Buoy"]
    C["↕️ Vertical Connecting Rod"]
    D["🧲 Moving Magnet Assembly"]
    E["🌀 Submerged Induction Coil"]
    F["〰️ Generated AC"]
    G["Bridge Rectifier"]
    H["DC Measurement"]
    I["INA219 Sensor"]
    J["ESP32 Controller"]
    K["WAVEGUARD Dashboard"]

    A --> B --> C --> D --> E --> F
    F --> G --> H --> I --> J --> K
```

### Electromagnetic Induction

The relative vertical movement between the magnet assembly and coil produces an induced electromotive force.

\[
\varepsilon(t)\approx k_{em}(v_{buoy}-v_{coil})
\]

Electrical power:

\[
P=V\times I
\]

### Hardware Components

| Component | Function |
|---|---|
| ESP32 | Main controller |
| HC-SR04 | Distance / water-clearance measurement |
| MPU6050 | Pitch, roll and movement |
| INA219 | Voltage, current and power measurement |
| Bridge Rectifier | AC to DC conversion |
| Magnet Assembly | Magnetic field generation |
| Induction Coil | Electrical energy generation |
| Spring Assembly | Mechanical damping |

---

# 🌍 06. CesiumJS — Global 3D Ocean Earth

The WAVEGUARD Earth interface provides a global geospatial environment for exploring oceanographic datasets, maritime ports, vessels, bathymetry, and tsunami scenarios.

### Major Features

| Feature | Function |
|---|---|
| 🛰️ SAT | Satellite imagery |
| 🌑 DARK | Dark basemap |
| 🗺️ MAP | Street map |
| 🌊 OCEAN LAYERS | Scientific oceanographic overlays |
| 🌐 OCEAN DEPTH | GEBCO bathymetry |
| 🌊 OCEAN MODES | Animated global ocean surface |
| 🚨 TSUNAMIS | Historical tsunami visualisations |
| 🧮 TSUNAMI SPACE | Numerical tsunami simulation |
| ⚓ PORTS | Maritime port comparison |
| 🚢 GLOBAL SHIPS | AIS vessel tracking |

### Oceanographic Data

- GEBCO bathymetry.
- Natural Earth coastline mask.
- Open-Meteo Marine forecasts.
- Maritime AIS feeds.
- Historical tsunami references.
- Oceanographic map layers.

### Global Water Visualisation

The global ocean surface uses Cesium's Water material with a Natural Earth coastline mask.

Available sea-state modes:

`LIVE` · `CALM` · `MOD` · `ROUGH` · `EXTREME` · `SURGE`

Additional controls include intensity, animation cycle, and play/pause.

---

# 🧮 07. TSUNAMI SPACE — Physics-Driven Simulation

One of the major engineering modules in WAVEGUARD is its independent tsunami numerical simulation engine.

Instead of simply expanding circular wave rings, the system models initial seabed displacement and evolves the resulting surface disturbance through a reduced shallow-water numerical solver.

### Numerical Workflow

```mermaid
flowchart TD

    A["Historical Event / Custom Fault"]
    B["Fault Geometry"]
    C["Okada (1985) Dislocation Model"]
    D["Initial Seabed Displacement"]
    E["2D Shallow Water Equations"]
    F["Arakawa C-Grid"]
    G["CFL Stability Calculation"]
    H["Web Worker Computation"]
    I["Wavefront Visualisation"]
    J["Port ETA Estimates"]
    K["CesiumJS Space View"]

    A --> B --> C --> D --> E
    E --> F --> G --> H
    H --> I
    H --> J
    I --> K
    J --> K
```

### Scientific Model

**Okada Fault Model**

Calculates vertical seabed displacement from finite rectangular fault parameters.

**2D Shallow Water Equations**

\[
\frac{\partial\eta}{\partial t}
=
-\left(
\frac{\partial(Hu)}{\partial x}
+
\frac{\partial(Hv)}{\partial y}
\right)
\]

\[
\frac{\partial u}{\partial t}
=
-g\frac{\partial\eta}{\partial x}-\gamma u
\]

\[
\frac{\partial v}{\partial t}
=
-g\frac{\partial\eta}{\partial y}-\gamma v
\]

### Current Solver Configuration

| Parameter | Configuration |
|---|---|
| Fault model | Okada (1985)-style |
| Poisson ratio | 0.25 |
| Shear modulus | 4 × 10¹⁰ Pa |
| Numerical grid | 160 × 128 |
| Grid arrangement | Arakawa C-grid |
| Computation | Web Worker |
| Stability | CFL-based timestep |
| Boundary | Reflective land walls |
| Edge handling | Absorbing sponge borders |

### Historical Simulation Presets

- 2004 Sumatra–Andaman.
- 1945 Makran.
- 2011 Tōhoku.
- 1960 Valdivia.
- Custom fault configuration.

### Why Is This Important?

It allows researchers and students to explore how source characteristics, water depth, and numerical boundary conditions influence simulated tsunami propagation.

**Scientific limitation:** The current implementation uses a reduced-resolution model and parametric bathymetry in parts of its domain. It is not a validated operational tsunami forecast.

---

# 🎮 08. Three.js — Interactive 3D Digital Twin

The digital twin provides an interactive engineering representation of the physical Wave Energy Converter.

### Engineering Inspection Modes

| Mode | Purpose |
|---|---|
| SOLID | Complete assembly |
| WIREFRAME | Structural geometry |
| X-RAY | Internal component inspection |
| CABLE STRESS | Simulated cable stress |
| ELECTROMAGNETIC | Magnetic and energy-flow visualisation |
| MECHANICAL INSPECTION | Component-level inspection |

### Ocean Environment

- Gerstner-style animated ocean waves.
- Underwater lighting.
- Particle-based crest spray.
- Fish schools.
- Ship proximity visualisation.
- Wave-driven buoy motion.

### First-Person Tsunami Experience

The FPV mode includes:

- Waterline camera perspective.
- Curling tsunami bore visualisation.
- Interactive camera movement.
- Heave and roll effects.
- Underwater fog transition.
- Procedural ocean audio and low-frequency rumble.

### Component Explorer

An additional 3D explorer provides:

- Searchable component catalogue.
- Individual component inspection.
- Energy and signal flow.
- Multiple camera presets.
- Engineering explanations.

---

# 📡 09. ESP32 — IoT & GPS-Free Positioning

WAVEGUARD includes a Wi-Fi-based positioning workflow for low-cost marine devices.

### Workflow

```mermaid
flowchart TD

    A["ESP32"]
    B["Nearby Wi-Fi AP Scan"]
    C["BSSID + RSSI + Channel"]
    D["FastAPI HTTPS Request"]
    E["Google Geolocation API"]
    F["Coordinate Estimation"]
    G["MySQL Location History"]
    H["Dashboard"]

    A --> B --> C --> D --> E --> F --> G --> H
```

### Positioning Reliability

| State | Meaning |
|---|---|
| HIGH | Stronger positioning evidence |
| MEDIUM | Moderate positioning evidence |
| LOW | Weak positioning evidence |
| UNAVAILABLE | Insufficient positioning information |

**Important:** Wi-Fi positioning depends on nearby mapped access points. It is not a replacement for marine GPS and may be unavailable in open-ocean environments.

---

# 🔐 10. Secure Laboratory Reports & Mobile PWA

### Signed Laboratory Reports

- Technician identity.
- Engineer approval.
- Time-bounded report generation.
- Custom port-crest SVG watermark.
- HMAC-SHA256 signature verification.
- Server-side approval validation.

### Mobile PWA

- OTP-protected access.
- Installable mobile bundle.
- Extreme-wave alarm workflow.
- Emergency report generation.
- Account lifecycle management.

### Security Architecture

Sensitive credentials remain on the backend.

- No API keys in frontend code.
- Server-side HMAC verification.
- OTP-based restricted access.
- MySQL audit records.
- API rate limiting and caching.
- Explicit verification states.

---

# 📊 11. Data Sources & Data Honesty

WAVEGUARD distinguishes between actual observations, scientific models, historical references, numerical simulations, and demonstration values.

| Data label | Meaning |
|---|---|
| 🟢 LIVE | Live connected device or service |
| 🔵 MODEL_ANALYSIS | Scientific model or analysis dataset |
| 🟡 HISTORICAL_REFERENCE | Published historical information |
| 🟣 SIMULATED_SWE | Numerical simulation output |
| ⚪ MOCK | Demonstration or placeholder values |

### Dataset Matrix

| Dataset | Purpose |
|---|---|
| GEBCO | Ocean depth and bathymetry |
| Natural Earth | Global coastline masking |
| Open-Meteo Marine | Marine forecast |
| Digitraffic AIS | Vessel information |
| Open Waters AIS | Additional vessel feed |
| Google Geolocation | Wi-Fi positioning |
| Historical event records | Tsunami scenario references |
| Local SWE solver | Numerical wave propagation |

**Our principle: Never present simulated information as real-world sensor data.**

---

# 🛠️ 12. Technology Stack

<div align="center">

| Technology | Application |
|---|---|
| ⚛️ React 19 | Frontend application |
| 🔷 TypeScript | Application logic |
| ⚡ Vite 8 | Development and build |
| 🌍 CesiumJS 1.124 | 3D Earth |
| 🎮 Three.js r128 | Digital twin |
| 🐍 Python | Backend and scientific services |
| 🚀 FastAPI | REST API |
| 🗄️ MySQL 8 | Relational database |
| 🔌 ESP32 | Embedded IoT |
| 📈 Recharts | Analytics and charts |
| 🔐 HMAC-SHA256 | Report verification |
| 📱 PWA | Mobile access |

</div>

---

# 📁 13. Project Structure

```text
WAVEGUARD/
│
├── src/
│   ├── components/
│   │   ├── CesiumGodEyeMap.tsx
│   │   ├── fx/
│   │   └── ui/
│   │
│   ├── pages/
│   ├── lib/
│   │
│   └── tsunami/
│       ├── okadaSource.ts
│       └── tsunamiWorker.ts
│
├── public/
│   ├── digital-twin.html
│   ├── explorer.html
│   ├── digital-twin/
│   └── ocean/
│
├── backend/
│   ├── mysql_db.py
│   ├── reports_router.py
│   ├── mobile_router.py
│   ├── wifi_geolocation_service.py
│   └── tests/
│
├── esp32/
│   └── waveguard_esp32/
│       ├── waveguard_esp32.ino
│       └── wifi_positioning.h
│
├── package.json
├── vercel.json
└── README.md
```

---

# 🚀 14. Installation & Getting Started

### Prerequisites

- Node.js and npm.
- Python 3.10+ compatible with backend dependencies.
- MySQL 8.0.
- Modern browser with WebGL support.
- ESP32 hardware for physical telemetry testing.

### Step 1 — Clone Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd <YOUR_PROJECT_FOLDER>
```

### Step 2 — Install Frontend Dependencies

```bash
npm install
```

### Step 3 — Configure Backend

```bash
cd backend
python -m venv .venv
```

Windows:

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the required environment variables using the backend's expected names.

### Step 4 — Start Backend

If the backend entry point is `main.py`:

```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8008
```

### Step 5 — Start Frontend

Open another terminal at the project root:

```bash
npm run dev
```

### Step 6 — Production Build

```bash
npm run build
```

Backend tests:

```bash
pytest
```

**Note:** Confirm the actual backend entry point, environment variables, and database setup from your repository before executing these commands.

---

# 🧪 15. Testing & Verification

The following checks were reported at checkpoint `4273c2e`.

| Verification | Reported result |
|---|---|
| TypeScript production build | PASSED |
| Vite production bundle | PASSED |
| Selected Oxlint checks | 0 errors |
| Digital Twin JavaScript syntax | PASSED |
| Global water-mask samples | 16/16 |
| Frontend development server | HTTP 200 |
| Water-mask asset | HTTP 200 |
| Ocean bathymetry API | `ok: true` |
| Browser WebGL verification | Manual verification required |
| ESP32 hardware verification | Hardware required |
| Google Geolocation | API configuration required |

### Numerical Sanity Checks

| Historical preset | Derived magnitude |
|---|---:|
| 2004 Sumatra–Andaman | Mw 9.24 |
| 2011 Tōhoku | Mw 9.14 |
| 1960 Valdivia | Mw 9.35 |
| 1945 Makran | Mw 8.33 |

These are checkpoint-reported model calculations, not independent validation of the simulation's predictive accuracy.

---

# 🛣️ 16. Future Scope & Development Roadmap

WAVEGUARD is designed as an evolving marine engineering platform.

```mermaid
flowchart TD

    A["CURRENT PLATFORM"]
    B["Real Scientific Data Integration"]
    C["Advanced Tsunami Physics"]
    D["Live IoT Hardware Integration"]
    E["Field Testing & Validation"]
    F["Production Deployment"]

    A --> B --> C --> D --> E --> F

    B --> B1["Regional GEBCO NetCDF / GeoTIFF"]
    C --> C1["Nonlinear SWE"]
    C --> C2["Coastal Wetting & Drying"]
    C --> C3["Inundation Depth"]
    D --> D1["TLS MQTT"]
    D --> D2["Offline Telemetry Sync"]
    E --> E1["NOAA DART Comparison"]
    E --> E2["Calibrated Buoy Measurements"]
    F --> F1["Security Hardening"]
    F --> F2["Mobile Notifications"]
```

### Planned Engineering Updates

| Priority | Future development | Expected benefit |
|---|---|---|
| 01 | Regional GEBCO NetCDF ingestion | Improved bathymetry inputs |
| 02 | Nonlinear SWE | More advanced wave modelling |
| 03 | Coastal wetting/drying | Shoreline inundation research |
| 04 | Copernicus elevation integration | Land elevation-aware modelling |
| 05 | NOAA DART data assimilation | Model comparison with observations |
| 06 | TLS MQTT integration | Live ESP32 telemetry |
| 07 | LoRaWAN / satellite communication | Offshore connectivity |
| 08 | Capacitor mobile integration | Native mobile capabilities |
| 09 | Production security hardening | Safer operational deployment |

### Recommended Development Workflow

1. Create a Git checkpoint before changing working modules.
2. Inspect existing architecture and dependencies.
3. Extend existing functionality instead of rewriting it.
4. Keep CesiumJS, Three.js, and the numerical solver independent.
5. Validate every new data source.
6. Run lint, tests, and production build.
7. Verify changes in the actual browser.
8. Commit only after successful verification.

---

# 🔒 17. Safety, Security & Scientific Limitations

WAVEGUARD is a research and engineering demonstration platform.

It is not:

- An official tsunami early-warning system.
- A certified offshore structural analysis tool.
- A replacement for national disaster-management authorities.
- A validated coastal inundation forecasting system.
- A guarantee of Wi-Fi positioning in open-ocean environments.

All model-generated results must be interpreted within their numerical and scientific limitations.

Production deployment requires independent scientific validation, hardware calibration, security review, and operational approval.

---

# 🤝 18. Contribution

We welcome contributions from developers, researchers, embedded engineers, oceanographers, and students.

Potential contribution areas:

- Oceanographic datasets.
- Numerical tsunami modelling.
- CesiumJS geospatial visualisation.
- Three.js engineering simulation.
- ESP32 hardware integration.
- Backend API development.
- Testing and scientific validation.
- Documentation and accessibility.

Before contributing:

- Preserve existing working functionality.
- Include reproducible testing steps.
- Document data provenance.
- Avoid committing credentials or private information.
- Add tests for modified numerical or backend functionality.

---

# 📌 19. Project Information

| Metadata | Details |
|---|---|
| Project | WAVEGUARD |
| Previous Identity | PELAGIC-01 |
| Branch | `tsunami-space-sim` |
| Latest Checkpoint | `4273c2e` |
| Version | `version-41-tsunami-space-swe-okada` |
| Frontend | React + TypeScript |
| 3D Earth | CesiumJS |
| Digital Twin | Three.js |
| Backend | FastAPI |
| Database | MySQL 8 |
| Embedded | ESP32 |
| Primary Region | Bay of Bengal / Chennai Corridor |
| Report Date | December 28, 2026 |

---

<div align="center">

# 🌊 WAVEGUARD

### UNDERSTANDING THE OCEAN. ENGINEERING A SAFER MARINE FUTURE.

**Monitor the Waves. Understand the Physics. Protect the Prototype.**

*An integrated marine engineering, IoT and oceanographic digital twin platform.*

</div>
