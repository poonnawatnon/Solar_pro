# Solar Potential Calculation Methodology

## Overview

This document details every calculation performed by the platform, including formulas, parameters, sources, and known limitations.

---

## Calculation Pipeline

```
Input: Building footprint (area_m2, confidence, latitude, longitude)
  ↓
Step 1: Usable Roof Area → A_usable (m²)
  ↓
Step 2: System Sizing → P_system (kWp)
  ↓
Step 3: Annual Energy Production → E_annual (kWh/year)
  ↓
Step 4: Financial Metrics → Cost, Savings, Payback
  ↓
Step 5: Environmental Impact → CO₂ reduction (kg/year)
```

---

## Step 1: Usable Roof Area

**Formula:**
```
A_usable = A_building × R_roof × C_adj
```

**Parameters:**
| Variable | Description | Default | Source |
|----------|-------------|---------|--------|
| A_building | Building footprint area | From data | Google Open Buildings v3 |
| R_roof | Usable roof ratio | 0.50 | DEDE 2022; GIS-based studies report 40-60% |
| C_adj | Confidence adjustment | max(confidence, 0.70) | Quality floor for ML detection |

**Rationale for R_roof = 0.50:**
- HVAC equipment and water tanks: -10-15%
- Roof edge setbacks (safety/wind): -5-10%
- Shading from parapets/adjacent structures: -5-10%
- Access pathways and maintenance: -5-10%
- Structural unsuitability: -5-10%

---

## Step 2: System Sizing

**Formula:**
```
P_system (kWp) = A_usable (m²) × η_panel
```

**Basis:** Under Standard Test Conditions (STC: 1 kW/m² irradiance, 25°C), a panel with 20% efficiency converts 1 m² of sunlight into 0.20 kW. Therefore 1 m² of 20%-efficient panel = 0.20 kWp nameplate capacity.

**Panel efficiency = 0.20 (20%):**
- Technology: Standard commercial monocrystalline silicon
- Industry range: 18-22% (IRENA, IEA PVPS 2021)
- Conservative choice representing widely available modules

---

## Step 3: Annual Energy Production

### Method A: pvlib (Primary)

Uses pvlib-python library (Holmgren et al., 2018) for hourly simulation:

1. **Solar position** — Astronomical algorithms for each hour of typical year
2. **Clear sky irradiance** — Ineichen-Perez model → GHI, DNI, DHI
3. **POA transposition** — Convert horizontal to tilted surface irradiance
4. **Cell temperature** — SAPM model: T_cell = f(G_POA, T_amb=30°C, v_wind=2 m/s)
5. **DC power** — PVWatts model with temperature coefficient γ = -0.004 /°C
6. **AC power** — DC × inverter efficiency (0.96)

```
E_annual = Σ(P_AC(t)) / 1000  for t = 1 to 8760 hours
```

**pvlib parameters for Thailand:**
- Timezone: Asia/Bangkok
- Altitude: 10 m (Bangkok average)
- Tilt: latitude (optimal for annual yield)
- Azimuth: 180° (south-facing)
- Ambient temperature: 30°C (Thailand annual average)
- Wind speed: 2 m/s (light breeze, urban)
- Temperature model: SAPM open_rack_glass_glass

### Method B: Simplified (Fallback)

```
E_annual = P_system × H_avg × 365 × η_system
```

| Variable | Value | Source |
|----------|-------|--------|
| H_avg | 5.06 kWh/m²/day | World Bank Global Solar Atlas (RatedPower, 2022) |
| η_system | 0.80 | IEA PVPS Thailand 2021 (observed: 75-82%) |

**System losses breakdown (η_system = 0.80):**
- Inverter: 2-5%
- Wiring: 2%
- Soiling/dust: 3%
- Temperature derating: 5-8% (tropical climate)
- Mismatch: 2%
- Total losses: ~20% → Performance ratio = 0.80

---

## Step 4: Financial Metrics

### Installation Cost
```
C_install = P_system × 1000 × c_Wp
```

| Parameter | Value | Source |
|-----------|-------|--------|
| c_Wp | 25 THB/Wp | Krungsri Research 2025 (C&I segment) |

**Cost includes:** Panels, inverters, mounting, wiring, labor, permits, grid connection.

**Note:** This is a flat rate. Real-world costs vary:
- Residential (<10 kWp): ~35-39 THB/Wp
- Commercial (10-100 kWp): ~25 THB/Wp
- Industrial (>100 kWp): ~20 THB/Wp

### Annual Savings
```
S_annual = E_annual × r_elec
```

| Parameter | Value | Source |
|-----------|-------|--------|
| r_elec | 4.18 THB/kWh | ERC 2024 actual average |

### Payback Period
```
T_payback = C_install / S_annual
```

**Known limitation:** Simple payback produces identical results for all buildings when using flat-rate cost and national-average irradiance, because system size cancels out:

```
T_payback = (1000 × c_Wp) / (H × 365 × η_sys × r_elec)
         = (1000 × 25) / (5.06 × 365 × 0.80 × 4.18)
         = 4.06 years (constant)
```

**To differentiate buildings, use:**
- Location-specific irradiance (pvlib method)
- Size-dependent cost curves
- Building-type-specific tariffs

---

## Step 5: Environmental Impact

```
CO₂_reduction = E_annual × EF_grid
```

| Parameter | Value | Source |
|-----------|-------|--------|
| EF_grid | 0.40 kgCO₂/kWh | EPPO Thailand 2024 (exact: 0.399) |

Thailand grid mix (2024): Natural gas 70%, Coal 15%, Hydro 5%, Renewables 10%.

---

## Ranking Algorithm

Multi-criteria weighted scoring (0-100 scale):

| Criterion | Weight | Normalization |
|-----------|--------|---------------|
| Solar Potential (kWh/year) | 40% | Linear: 0 to max_production |
| Roof Area (m²) | 20% | Linear: 0 to max_area |
| Confidence Score | 20% | Direct (already 0-1) |
| Payback Period | 15% | Inverse (shorter = better) |
| Permitting Status | 5% | Categorical |

```
Score = 0.40×norm(production) + 0.20×norm(area) + 0.20×confidence 
      + 0.15×norm(1/payback) + 0.05×permitting_weight
```

---

## References

1. Holmgren, W.F., Hansen, C.W., Mikofski, M.A. (2018). pvlib python: a python package for modeling solar energy systems. JOSS, 3(29), 884.
2. IEA PVPS (2021). National Survey Report of PV Power Applications in Thailand.
3. Krungsri Research (2025). Rooftop Solar Business Models Thailand.
4. RatedPower (2022). Solar Energy in Thailand.
5. EPPO/CEIC (2024). Thailand CO₂ Emission Factor.
6. NASA POWER. Prediction Of Worldwide Energy Resources.
7. Google Research (2023). Open Buildings v3.
