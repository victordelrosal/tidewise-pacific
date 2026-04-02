# Prototype & Design Specs

## TideWise: System Architecture & Prototype Definition

---

## 1. Tide Post (Physical Device)

### Description
A solar-powered LED pole installed at key community locations (markets, boat launches, taro pit clusters) that displays the current flood risk level for the surrounding micro-zone.

### Design Specs

| Spec | Value |
|------|-------|
| Height | 2.4m (visible above head height) |
| Diameter | 12cm (main pole), 20cm (LED ring) |
| Material | Marine-grade anodised aluminium + UV-resistant polycarbonate LED housing |
| LED Ring | 360-degree visibility, 4 colour states (green/yellow/orange/red) |
| Power | 15W solar panel (top-mounted), 12V 20Ah LiFePO4 battery (3 days autonomy) |
| Connectivity | LoRaWAN (868 MHz) to nearest gateway; fallback: SMS via GSM modem |
| Mounting | Concrete footing (60cm deep) or bolt-to-existing-structure bracket |
| Weather rating | IP67, rated for Category 3 cyclone winds (180 km/h) |
| Unit cost target | $850 USD (at 100-unit production run) |
| Colour | White pole, dark teal base ring (brand colour) |

### LED Behaviour

| Risk Level | Colour | Pattern |
|------------|--------|---------|
| Low (safe) | Green | Steady |
| Elevated | Yellow | Steady |
| High | Orange | Slow pulse (2s cycle) |
| Critical (flood imminent) | Red | Fast pulse (0.5s cycle) |

---

## 2. SMS Interface

### User Flow

```
User sends: TIDE
System replies:
  TIDEWISE Majuro-East
  Now: GREEN (safe)
  +24h: YELLOW (elevated)
  +48h: ORANGE (high risk)
  +72h: YELLOW (elevated)
  Move livestock to Zone A3
  before Thursday 6AM.
  Reply HELP for options.
```

### Specs

| Spec | Value |
|------|-------|
| Language | Marshallese (primary), English (secondary) |
| Input method | SMS keyword (TIDE, HELP, REPORT) or voice note (Twilio) |
| Response time | < 30 seconds |
| Character limit | 160 chars per message (multi-part if needed) |
| Cost to user | Free (reverse-billed to TideWise) |

---

## 3. Web Dashboard (Planning Office)

### Wireframe Description

**Header:** TideWise logo + current date/time + atoll selector dropdown

**Main panel (70% width):** Interactive map of atoll showing:
- Colour-coded micro-zones (50m grid)
- Tide post locations (pin icons)
- Toggle: current / +24h / +48h / +72h forecast
- Click zone for detail panel

**Side panel (30% width):**
- Risk summary table (zones at each level)
- Recent indigenous observations feed (last 24h)
- Satellite data status indicators
- Export button (PDF report for funding agencies)

**Bottom bar:** 7-day trend chart (sea level + risk score overlay)

### Tech Stack

| Component | Technology |
|-----------|------------|
| Frontend | Next.js + Mapbox GL JS |
| Backend API | Python (FastAPI) |
| ML Model | PyTorch (Bayesian neural network) |
| Database | PostgreSQL + PostGIS + TimescaleDB |
| Message bus | Redis Streams |
| SMS gateway | Twilio |
| Satellite data | Copernicus Marine API + NOAA CO-OPS API |
| Hosting | AWS GovCloud (Pacific region compliance) |
| LoRaWAN | The Things Network (community gateways) |

---

## 4. Fusion Algorithm (MVP)

### Input Variables

| Source | Variables | Update Frequency |
|--------|-----------|-----------------|
| Satellite | Sea surface height anomaly, significant wave height, wind speed/direction, atmospheric pressure | 6-hourly |
| Tide model | Predicted astronomical tide (harmonic constituents) | Hourly |
| Indigenous | Wave observation score (1-5), bird behaviour flag, reef sound flag, cloud pattern flag | As reported |
| Historical | Zone-level flood history (binary: flooded/not per tide cycle) | Static training data |

### Output

- Per-zone flood probability (0-1) for each 6-hour window over next 72 hours
- Mapped to 4-tier risk level: Green (< 0.15), Yellow (0.15-0.40), Orange (0.40-0.70), Red (> 0.70)

### Model Architecture (MVP)

```
Indigenous Obs. ──┐
                  ├──▶ Bayesian Neural Net ──▶ Zone Flood Probability
Satellite Data ───┤     (2 hidden layers,      (72h forecast,
                  │      64 units each,          6h intervals)
Tide Harmonics ───┤      MC Dropout for
                  │      uncertainty)
Flood History ────┘
```

---

## 5. Prototype Roadmap

| Phase | Duration | Deliverable |
|-------|----------|-------------|
| Phase 0: Data Collection | Months 1-3 | Deploy 5 tide gauges + recruit 10 tide readers on Majuro. Collect training data. |
| Phase 1: Algorithm MVP | Months 4-6 | Trained model on historical + new data. SMS-only forecasts to 50 households. |
| Phase 2: Tide Posts | Months 7-9 | Install 10 tide posts across Majuro. Web dashboard beta for RMI EPA. |
| Phase 3: Expansion | Months 10-12 | Scale to 500 households. Begin Kwajalein pilot. Open-source algorithm. |
