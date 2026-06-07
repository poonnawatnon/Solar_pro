# Literature Review

This section reviews the key methods, models, and data sources underpinning the platform's solar potential assessment methodology. Each subsection identifies the specific contribution to our system.

---

## 1. GIS-Based Rooftop Solar Potential Assessment

The integration of GIS with solar energy modeling has become the standard approach for large-scale rooftop PV potential assessment. Gassar and Cha (2021) provide a comprehensive review of trends in GIS-based PV potential calculation, identifying three generations of methods: (1) simple area-based estimates, (2) irradiance-map approaches using solar radiation models, and (3) advanced methods combining LiDAR, machine learning, and physics-based simulation [1].

Our platform falls into the third generation, combining ML-derived building footprints with physics-based PV simulation. The key methodological challenge identified across the literature is estimating the **usable roof fraction** — the percentage of total roof area suitable for panel installation. Studies report values of 40–60% for urban buildings after accounting for obstructions, setbacks, and shading [1][4].

**Contribution to our system:** We adopt a usable roof ratio of 50% (conservative mid-range) with a confidence-based adjustment factor that reduces the effective area for buildings with lower detection certainty.

> [1] Gassar, A.A.A. and Cha, S.H. (2021). "Trends and Evolution of the GIS-Based Photovoltaic Potential Calculation." *Energies*, 16(23), 7760. https://doi.org/10.3390/en16237760

---

## 2. pvlib-python: Physics-Based PV System Modeling

pvlib-python is a community-developed open-source library for simulating photovoltaic energy systems, originally developed at Sandia National Laboratories. Holmgren et al. (2018) describe its architecture and validation, noting that it provides "reference implementations of models relevant to solar energy, including algorithms for solar position, clear sky irradiance, irradiance transposition, DC power, and DC-to-AC power conversion" [2].

The library implements several key sub-models used in our platform:

- **Solar position**: Spencer's (1971) equation of time and declination, refined with the NREL Solar Position Algorithm (SPA) for sub-degree accuracy [2].
- **Clear sky irradiance**: The Ineichen-Perez model (Ineichen and Perez, 2002), which estimates GHI, DNI, and DHI under cloudless conditions using the Linke turbidity factor [3].
- **Irradiance transposition**: The Perez et al. (1990) model for converting horizontal irradiance components to plane-of-array (POA) irradiance on tilted surfaces [2].
- **Cell temperature**: The Sandia Array Performance Model (SAPM) by King et al. (2004), which models cell temperature as a function of POA irradiance, ambient temperature, and wind speed [2].
- **DC power output**: The PVWatts model (Dobos, 2014), which calculates DC power using a linear temperature coefficient (typically −0.4%/°C for monocrystalline silicon) [2].

**Contribution to our system:** We use pvlib as the primary calculation engine. For each building, we simulate hourly PV output over a full year using location-specific solar geometry, the Ineichen-Perez clear sky model, SAPM temperature correction, and PVWatts DC output. The system assumes south-facing orientation (azimuth = 180°) and latitude-optimal tilt, consistent with standard practice for Northern Hemisphere installations.

> [2] Holmgren, W.F., Hansen, C.W., and Mikofski, M.A. (2018). "pvlib python: a python package for modeling solar energy systems." *Journal of Open Source Software*, 3(29), 884. https://doi.org/10.21105/joss.00884

> [3] Ineichen, P. and Perez, R. (2002). "A new airmass independent formulation for the Linke turbidity coefficient." *Solar Energy*, 73(3), 151–157. https://doi.org/10.1016/S0038-092X(02)00045-2

---

## 3. NASA POWER: Satellite-Derived Solar Resource Data

The NASA Prediction Of Worldwide Energy Resources (POWER) project provides satellite-derived meteorological and solar energy data globally. The POWER data archive contains over 380 parameters at hourly, daily, monthly, and climatological temporal resolutions, derived from the GEWEX Surface Radiation Budget (SRB) and CERES SYN1deg products [4].

The key parameter used in our system is **ALLSKY_SFC_SW_DWN** (All-Sky Surface Shortwave Downward Irradiance), which represents the total solar radiation reaching the Earth's surface under actual atmospheric conditions. For Thailand, this parameter yields annual average values of 4.8–5.3 kWh/m²/day for the Bangkok region [4][5].

**Contribution to our system:** NASA POWER serves as the fallback irradiance data source when pvlib's clear sky model is unavailable. It provides location-specific monthly climatological averages at 0.5° × 0.625° spatial resolution (~50 km), covering the period 1984–present.

> [4] Stackhouse, P.W. et al. (2018). "NASA POWER: Prediction Of Worldwide Energy Resources." NASA Langley Research Center. https://power.larc.nasa.gov/docs/methodology/

> [5] RatedPower (2022). "Solar Energy in Thailand: Market Overview and Potential." https://ratedpower.com/blog/solar-energy-thailand/

---

## 4. Google Open Buildings: ML-Derived Building Footprints

Google Open Buildings v3 (2023) provides 1.8 billion building footprint polygons across Africa, South Asia, Southeast Asia, Latin America, and the Caribbean, derived from 50 cm resolution satellite imagery using a semantic segmentation model [6]. Each building polygon includes:

- **Geometry**: Simplified polygon outline
- **Area**: Computed footprint area in m²
- **Confidence score**: Model prediction certainty (0.0–1.0), reflecting the likelihood that the detected shape is indeed a building

For Thailand, the dataset contains approximately 107 million building detections. The confidence score is critical for our application: it serves both as a data quality filter (minimum threshold of 0.7) and as a scaling factor in the usable roof area calculation.

**Contribution to our system:** Google Open Buildings provides the foundational geospatial layer — building locations, footprint areas, and detection confidence. We use the confidence score as a proxy for geometric accuracy: higher confidence implies more reliable area measurement, which directly affects system sizing and energy production estimates.

> [6] Sirko, W. et al. (2023). "Continental-Scale Building Detection from High Resolution Satellite Imagery." *arXiv:2107.12283v3*. Dataset: https://sites.research.google/open-buildings/

---

## 5. Thailand Solar Market Parameters

Our financial model relies on Thailand-specific parameters sourced from government and industry reports:

**Installation cost (25 THB/Wp):** Krungsri Research (2025) reports that commercial/industrial rooftop solar installation costs in Thailand decreased from 27.5 THB/Wp in 2020 to approximately 25 THB/Wp in 2024 for systems above 10 kWp. Residential systems remain higher at ~35–39 THB/Wp due to smaller scale [7].

**Electricity tariff (4.18 THB/kWh):** The Energy Regulatory Commission (ERC) reported an actual average electricity rate of 4.18 THB/kWh for 2024, with the government capping rates at 3.99 THB/kWh through end of 2025 [7][8].

**System performance ratio (0.80):** The IEA PVPS National Survey Report for Thailand (2021) documents observed performance ratios of 75–82% for rooftop installations in tropical climates, accounting for inverter losses (2–5%), temperature derating (5–8%), soiling (3%), and wiring losses (2%) [9].

**Grid emission factor (0.40 kgCO₂/kWh):** Thailand's grid emission factor was 0.399 kgCO₂/kWh in 2024, down from 0.438 in 2023, reflecting gradual decarbonization of the generation mix (EPPO/CEIC, 2024) [10].

**Contribution to our system:** These parameters define the financial and environmental outputs. We implement a size-dependent cost curve (35→28→25→20 THB/Wp) to differentiate payback periods across building sizes, reflecting real-world economies of scale documented in [7].

> [7] Krungsri Research (2025). "Rooftop Solar Business Models Thailand." Bank of Ayudhya PCL. https://www.krungsri.com/en/research/research-intelligence/solar-rooftop-2-2025

> [8] Global Petrol Prices (2024). "Thailand Electricity Prices." https://www.globalpetrolprices.com/Thailand/electricity_prices/

> [9] IEA PVPS (2021). "National Survey Report of PV Power Applications in Thailand 2021." https://iea-pvps.org/wp-content/uploads/2022/09/NSR-of-PV-Power-Applications-in-Thailand-2021.pdf

> [10] CEIC Data (2024). "Thailand Carbon Dioxide Emissions Statistics." EPPO, Ministry of Energy. https://www.ceicdata.com/en/thailand/carbon-dioxide-emissions-statistics

---

## Summary of Literature Contributions to System Design

| System Component | Method/Data | Primary Reference |
|-----------------|-------------|-------------------|
| Building footprints | ML segmentation from satellite imagery | Sirko et al. (2023) [6] |
| Solar position & clear sky | Ineichen-Perez model via pvlib | Holmgren et al. (2018) [2]; Ineichen & Perez (2002) [3] |
| Irradiance data (fallback) | Satellite-derived climatology | NASA POWER [4] |
| System performance | PVWatts + SAPM temperature model | Holmgren et al. (2018) [2] |
| Usable roof fraction | GIS-based rooftop studies | Gassar & Cha (2021) [1] |
| Financial parameters | Thailand market data | Krungsri (2025) [7]; IEA PVPS (2021) [9] |
| Environmental impact | Grid emission factor | EPPO/CEIC (2024) [10] |
