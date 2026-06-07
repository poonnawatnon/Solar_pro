# GIS-Based Rooftop Solar Photovoltaic Potential Assessment Platform for Thailand

**Course:** GIS Computing  
**Date:** May 2026  

---

## Executive Summary

This report presents a web-based Geographic Information System (GIS) platform for assessing rooftop solar photovoltaic (PV) potential across Thailand, with Bangkok Metropolitan Region as the pilot area. The system integrates 107 million building footprints from Google Open Buildings v3 with physics-based solar energy modeling (pvlib-python) and satellite-derived irradiance data (NASA POWER) to provide building-level estimates of system capacity, annual energy production, financial feasibility, and environmental impact.

The platform demonstrates how GIS technology enables spatial decision support for renewable energy planning — transforming raw geospatial data (building polygons, coordinates, confidence scores) into actionable insights for site selection, investment analysis, and policy planning.

**Key Capabilities:**
- Building-level solar potential estimation using physics-based modeling
- Interactive map visualization with confidence-based filtering
- Spatial querying (bounding box, proximity, area-of-interest)
- Multi-criteria site ranking for optimal solar installation candidates
- Customizable calculation parameters for scenario modeling

---

## 1. Introduction

### 1.1 Background and Significance

Thailand receives abundant solar radiation averaging 5.06 kWh/m²/day (World Bank Global Solar Atlas via RatedPower, 2022), positioning it as a high-potential market for distributed solar PV. The Thai government's Alternative Energy Development Plan (AEDP 2024) targets 14,864 MW of solar capacity by 2037, with rooftop solar identified as a key growth segment.

However, identifying optimal rooftop sites at scale remains challenging. Traditional site assessment requires physical surveys — expensive, time-consuming, and impractical for city-wide planning. GIS-based approaches offer a scalable alternative by combining remote sensing data with solar energy models to screen millions of buildings simultaneously.

### 1.2 Problem Statement

Current rooftop solar assessment in Thailand faces three key challenges:

1. **Scale**: With over 107 million building footprints nationwide, manual assessment is infeasible
2. **Data Integration**: Solar potential depends on multiple spatial factors (irradiance, roof area, orientation, shading) that require GIS integration
3. **Decision Support**: Stakeholders (investors, utilities, policymakers) need tools to rank and prioritize sites based on multiple criteria

### 1.3 Objectives

1. Develop a GIS platform that estimates rooftop solar PV potential for individual buildings using physics-based modeling
2. Enable spatial querying and filtering to identify high-potential areas
3. Provide multi-criteria ranking for site prioritization
4. Demonstrate the value of GIS computing in renewable energy planning

---

## 2. Literature Review

### 2.1 GIS-Based Solar Potential Assessment

GIS-based rooftop solar potential assessment has evolved from simple area-based estimates to sophisticated models incorporating LiDAR, machine learning, and physics-based simulation. The fundamental approach involves: (1) identifying suitable roof area, (2) estimating solar irradiance at the location, and (3) modeling PV system performance.

The usable roof fraction — the percentage of total roof area suitable for solar panels — is a critical parameter. Studies report values ranging from 40-60% depending on building type, with exclusions for HVAC equipment, structural constraints, shading, and access pathways (Evaluating Rooftop Solar PV Potential, DEDE 2022). This project adopts 50% as a conservative estimate for urban Thai buildings.

### 2.2 Solar Energy Modeling with pvlib-python

pvlib-python is a community-supported open-source library originally developed by Sandia National Laboratories for photovoltaic system modeling. It implements research-grade algorithms for:

- **Solar position**: Astronomical algorithms accounting for atmospheric refraction
- **Clear sky irradiance**: Ineichen-Perez model for location-specific clear sky GHI, DNI, and DHI
- **Transposition**: Converting horizontal irradiance to plane-of-array (POA) irradiance for tilted surfaces
- **Temperature effects**: Sandia Array Performance Model (SAPM) for cell temperature
- **System performance**: PVWatts DC model with temperature coefficient (-0.4%/°C for monocrystalline silicon)

The IEA PVPS National Survey Report for Thailand (2021) reports observed performance ratios of 75-82% for rooftop installations, consistent with the 80% system efficiency used in this platform.

### 2.3 Thailand Solar Market Context

Thailand's electricity tariff averaged 4.18 THB/kWh in 2024 (Energy Regulatory Commission), with the government capping rates at 3.99 THB/kWh through 2025. Commercial and industrial rooftop solar installation costs have decreased from 27.5 THB/Wp (2020) to approximately 25 THB/Wp (2024) for systems above 10 kWp (Krungsri Research, 2025).

The grid emission factor stands at 0.399 kgCO₂/kWh (2024), down from 0.438 kgCO₂/kWh (2023), reflecting Thailand's gradual shift toward cleaner generation (EPPO/CEIC, 2024).

---

## 3. System Overview and Methodology

### 3.1 System Architecture

The platform consists of three main components:

```
┌─────────────────────────────────────────────────────────┐
│                    Frontend (React)                       │
│  Leaflet Map │ Filter Panel │ Solar Calculator │ Stats   │
└──────────────────────────┬──────────────────────────────┘
                           │ REST API
┌──────────────────────────┴──────────────────────────────┐
│                  Backend (FastAPI)                        │
│  BigQuery Client │ pvlib Engine │ Ranking Algorithm      │
└──────────────────────────┬──────────────────────────────┘
                           │
┌──────────────────────────┴──────────────────────────────┐
│              Data Layer                                   │
│  Google BigQuery (107M buildings) │ NASA POWER API       │
└─────────────────────────────────────────────────────────┘
```

**Frontend**: React 18 with Leaflet for interactive mapping, supporting GeoJSON polygon rendering with confidence-based color coding.

**Backend**: FastAPI (Python) serving RESTful endpoints for spatial queries, solar calculations, and site rankings. Integrates pvlib-python for physics-based modeling.

**Data Layer**: Google BigQuery stores 107M+ building footprints (Google Open Buildings v3). NASA POWER API provides satellite-derived solar irradiance data.

### 3.2 Data Sources

| Source | Data | Coverage | Resolution |
|--------|------|----------|------------|
| Google Open Buildings v3 | Building footprints (polygon, area, confidence) | Thailand nationwide | Individual buildings |
| NASA POWER | Solar irradiance (ALLSKY_SFC_SW_DWN) | Global | 0.5° × 0.625° (~50 km) |
| pvlib Clear Sky Model | Hourly irradiance decomposition | Any location | Hourly |

### 3.3 Solar Potential Calculation Methodology

The calculation follows a five-step pipeline:

**Step 1: Usable Roof Area Estimation**

$$A_{usable} = A_{building} \times R_{roof} \times C_{adj}$$

Where:
- $A_{building}$ = building footprint area (m²) from satellite detection
- $R_{roof}$ = usable roof ratio (default: 0.50, range: 0.30-0.70)
- $C_{adj}$ = confidence adjustment = max(confidence, 0.70)

The confidence adjustment accounts for uncertainty in building detection — lower confidence buildings receive a proportionally smaller usable area estimate.

**Step 2: System Sizing**

$$P_{system} = A_{usable} \times \eta_{panel}$$

Where $\eta_{panel}$ = panel efficiency (default: 0.20 for standard monocrystalline silicon under STC: 1 kW/m² irradiance, 25°C cell temperature).

**Step 3: Annual Energy Production**

*Primary method (pvlib):*

For each hour $t$ in a typical meteorological year:
1. Calculate solar position (azimuth, zenith) using astronomical algorithms
2. Compute clear sky irradiance using Ineichen-Perez model
3. Transpose to plane-of-array: $G_{POA}(t) = f(GHI, DNI, DHI, tilt, azimuth)$
4. Model cell temperature: $T_{cell}(t) = SAPM(G_{POA}, T_{amb}, v_{wind})$
5. Calculate DC power: $P_{DC}(t) = PVWatts(G_{POA}, T_{cell}, P_{system})$
6. Apply inverter efficiency: $P_{AC}(t) = P_{DC}(t) \times \eta_{inv}$ (0.96)

$$E_{annual} = \sum_{t=1}^{8760} P_{AC}(t) / 1000 \text{ [kWh]}$$

*Fallback method (simplified):*

$$E_{annual} = P_{system} \times H_{avg} \times 365 \times \eta_{system}$$

Where $H_{avg}$ = average daily irradiance (5.06 kWh/m²/day for Thailand) and $\eta_{system}$ = system performance ratio (0.80).

**Step 4: Financial Analysis**

$$C_{install} = P_{system} \times 1000 \times c_{Wp}$$
$$S_{annual} = E_{annual} \times r_{elec}$$
$$T_{payback} = C_{install} / S_{annual}$$

Default parameters:
- $c_{Wp}$ = 25 THB/Wp (Krungsri Research, 2025)
- $r_{elec}$ = 4.18 THB/kWh (ERC, 2024)

**Step 5: Environmental Impact**

$$CO_2 = E_{annual} \times EF_{grid}$$

Where $EF_{grid}$ = 0.40 kgCO₂/kWh (EPPO Thailand, 2024).

### 3.4 Multi-Criteria Site Ranking

The ranking algorithm scores buildings using weighted criteria:

| Criterion | Weight | Rationale |
|-----------|--------|-----------|
| Solar Potential | 40% | Primary value metric |
| Roof Area | 20% | Larger systems = economies of scale |
| Confidence Score | 20% | Data quality assurance |
| Payback Period | 15% | Financial attractiveness (inverse) |
| Permitting Status | 5% | Implementation readiness |

Scores are normalized to 0-100 scale, enabling comparison across heterogeneous building stocks.

### 3.5 Spatial Query Capabilities

The platform supports three spatial query modes:

1. **Bounding Box**: Query all buildings within a geographic rectangle (map viewport)
2. **Proximity**: Find buildings within a specified radius of a point
3. **Area of Interest**: Analyze buildings within a user-defined polygon or administrative boundary

---

## 4. Results

### 4.1 Platform Demonstration (Bangkok Pilot)

The platform successfully processes and visualizes building-level solar potential for the Bangkok Metropolitan Region. Key metrics from the pilot area:

- **Buildings analyzed**: 1.88M+ in the Bangkok dataset
- **Average building area**: Varies by district (50-500 m²)
- **Typical system size**: 5-50 kWp for residential/commercial buildings
- **Average payback period**: 4-5 years at current electricity rates
- **Confidence distribution**: Majority of buildings at 0.85+ confidence

### 4.2 Calculation Validation

The simplified calculation method produces results consistent with industry benchmarks:
- A 250 m² commercial building (0.95 confidence) yields approximately 23.75 kWp system capacity
- Annual production estimate: ~35,000 kWh (consistent with Thailand solar yield of 1,400-1,600 kWh/kWp/year)
- Payback period: ~4.1 years (consistent with Krungsri Research 2025 market analysis)

### 4.3 GIS Value Demonstration

The platform demonstrates GIS value through:

1. **Spatial filtering**: Users can zoom to specific areas and filter buildings by confidence, area, and capacity
2. **Visual analytics**: Color-coded polygons immediately communicate data quality and potential
3. **Location-aware calculations**: Solar irradiance varies by latitude; pvlib accounts for this automatically
4. **Scalability**: BigQuery enables querying millions of buildings with sub-second response times

---

## 5. Discussion

### 5.1 Strengths

- **Physics-based modeling**: pvlib provides research-grade accuracy compared to simple rule-of-thumb estimates
- **Scalability**: BigQuery + Cloud Run architecture handles 107M+ buildings without infrastructure management
- **Transparency**: Full calculation breakdown with step-by-step formulas and customizable parameters
- **Referenced parameters**: All default values sourced from published data (IEA, Krungsri, NASA, EPPO)

### 5.2 Limitations

1. **Uniform payback period**: The current simple payback formula ($C_{install}/S_{annual}$) produces identical payback periods regardless of building size because both cost and savings scale linearly with system size. This is mathematically correct for simple payback but does not reflect real-world economies of scale (larger systems have lower per-Wp costs).

2. **No building type classification**: The system treats all buildings identically. In reality, commercial/industrial buildings have different electricity tariffs (TOU rates), usage patterns, and installation cost structures.

3. **Clear sky assumption**: pvlib's clear sky model represents theoretical maximum irradiance. Actual production is reduced by cloud cover, which varies seasonally (monsoon season: June-October).

4. **Static confidence score**: The confidence adjustment is a proxy for roof suitability but does not account for actual roof condition, material, or orientation.

5. **No shading analysis**: The model does not account for inter-building shading, which is significant in dense urban areas like Bangkok.

### 5.3 Payback Period Analysis

The observation that "all buildings have the same payback" is mathematically expected given the current model:

$$T_{payback} = \frac{P_{system} \times 1000 \times c_{Wp}}{P_{system} \times H \times 365 \times \eta_{sys} \times r_{elec}}$$

The $P_{system}$ term cancels:

$$T_{payback} = \frac{1000 \times c_{Wp}}{H \times 365 \times \eta_{sys} \times r_{elec}}$$

With default values: $T_{payback} = \frac{1000 \times 25}{5.06 \times 365 \times 0.80 \times 4.18} \approx 4.06$ years

This is a known characteristic of simple payback analysis. To differentiate buildings, the model should incorporate:
- **Size-dependent cost curves** (larger systems have lower $/Wp)
- **Location-specific irradiance** (pvlib already provides this when used)
- **Building-type-specific tariffs** (commercial TOU vs residential flat rate)

---

## 6. Future Improvements

### 6.1 Priority Enhancements

1. **Administrative boundary integration**: Enable AOI selection by district/sub-district using GADM or government boundary data from Google Earth Engine
2. **Size-dependent cost model**: Implement tiered installation costs (e.g., <10 kWp: 35 THB/Wp, 10-100 kWp: 25 THB/Wp, >100 kWp: 20 THB/Wp)
3. **Location-specific irradiance**: Always use pvlib or NASA POWER for per-building irradiance rather than national average
4. **Uncertainty quantification**: Provide min/max/expected ranges based on irradiance variability (±15% for cloud cover) and parameter uncertainty

### 6.2 Advanced Features

5. **Building type classification**: Integrate land use zoning data or ML-based classification from satellite imagery
6. **Shading analysis**: Use building height data (where available) to model inter-building shadows
7. **Time-of-use tariff modeling**: Apply MEA/PEA TOU rates based on solar generation profile
8. **Freeform AOI drawing**: Allow users to draw custom polygons for analysis
9. **Geocoding search**: Enable place name and coordinate-based navigation

### 6.3 Research Extensions

10. **Validation against measured data**: Compare estimates with actual production from installed systems
11. **Seasonal analysis**: Provide monthly production profiles accounting for monsoon effects
12. **Grid capacity assessment**: Integrate distribution network data to identify hosting capacity constraints

---

## 7. References

1. IEA PVPS (2021). *National Survey Report of PV Power Applications in Thailand 2021*. International Energy Agency Photovoltaic Power Systems Programme. https://iea-pvps.org/wp-content/uploads/2022/09/NSR-of-PV-Power-Applications-in-Thailand-2021.pdf

2. Krungsri Research (2025). *Rooftop Solar Business Models Thailand*. Bank of Ayudhya PCL. https://www.krungsri.com/en/research/research-intelligence/solar-rooftop-2-2025

3. RatedPower (2022). *Solar Energy in Thailand: Market Overview and Potential*. https://ratedpower.com/blog/solar-energy-thailand/

4. CEIC Data (2024). *Thailand Carbon Dioxide Emissions Statistics*. Energy Policy and Planning Office (EPPO), Ministry of Energy Thailand. https://www.ceicdata.com/en/thailand/carbon-dioxide-emissions-statistics

5. NASA POWER Project. *Prediction Of Worldwide Energy Resources*. NASA Langley Research Center. https://power.larc.nasa.gov/

6. Google Research (2023). *Open Buildings v3*. https://sites.research.google/open-buildings/

7. Holmgren, W.F., Hansen, C.W., and Mikofski, M.A. (2018). *pvlib python: a python package for modeling solar energy systems*. Journal of Open Source Software, 3(29), 884.

8. Global Petrol Prices (2024). *Thailand Electricity Prices*. https://www.globalpetrolprices.com/Thailand/electricity_prices/

---

## Appendix A: Calculation Parameters Reference

| Parameter | Symbol | Default | Range | Unit | Source |
|-----------|--------|---------|-------|------|--------|
| Panel Efficiency | η_panel | 0.20 | 0.15-0.25 | ratio | Industry standard (monocrystalline) |
| System Performance Ratio | η_system | 0.80 | 0.70-0.90 | ratio | IEA PVPS Thailand 2021 |
| Usable Roof Ratio | R_roof | 0.50 | 0.30-0.70 | ratio | GIS-based rooftop studies |
| Installation Cost | c_Wp | 25 | 20-50 | THB/Wp | Krungsri Research 2025 |
| Electricity Rate | r_elec | 4.18 | 3.0-6.0 | THB/kWh | ERC/MEA 2024 |
| CO₂ Emission Factor | EF_grid | 0.40 | 0.30-0.50 | kgCO₂/kWh | EPPO Thailand 2024 |
| Solar Irradiance (Thailand avg) | H_avg | 5.06 | 4.5-6.0 | kWh/m²/day | World Bank/RatedPower 2022 |
| Inverter Efficiency | η_inv | 0.96 | 0.94-0.98 | ratio | Industry standard |
| Temperature Coefficient | γ | -0.004 | - | %/°C | Monocrystalline silicon |

## Appendix B: System Deployment

The platform is deployed as:
- **Frontend**: Vite + React, served via static hosting
- **Backend**: FastAPI on Google Cloud Run (auto-scaling)
- **Database**: Google BigQuery (serverless, 107M+ records)
- **Source Code**: https://github.com/EayonTinthai/gis-solar-potential-cpe
