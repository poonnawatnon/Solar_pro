# Results

This section presents the outputs of the GIS-based solar potential assessment platform, demonstrated on the Bangkok Metropolitan Region pilot area.

---

## 1. Platform Overview

The deployed platform provides an interactive web-based GIS interface for exploring rooftop solar PV potential across Bangkok's 50 administrative districts (เขต). Users can:

1. Select an Area of Interest (AOI) by district or custom polygon
2. View building-level solar potential estimates with color-coded payback periods
3. Rank buildings within an AOI by production, payback, or system capacity
4. Inspect individual buildings for detailed financial and environmental metrics

**[Screenshot: Full platform view showing Bangkok map with color-coded buildings]**

---

## 2. Spatial Coverage

| Metric | Value |
|--------|-------|
| Total buildings in database | 107M+ (Thailand nationwide) |
| Bangkok Metropolitan Region | ~1.88M buildings |
| Administrative boundaries | 50 districts (GADM 4.1) |
| Spatial resolution | Individual building footprints |
| Minimum confidence threshold | 0.70 |

---

## 3. Solar Potential Calculation Results

### 3.1 Example Calculation (Typical Commercial Building)

For a 250 m² commercial building in central Bangkok (13.756°N, 100.523°E) with confidence score 0.95:

| Step | Formula | Result |
|------|---------|--------|
| Usable roof area | 250 × 0.50 × 0.95 | 118.75 m² |
| System size | 118.75 × 0.20 | 23.75 kWp |
| Annual production (pvlib) | Hourly simulation, 8760 hours | ~35,100 kWh/yr |
| Installation cost | 23.75 × 1000 × 25 | 593,750 THB |
| Annual savings | 35,100 × 4.18 | 146,718 THB/yr |
| Simple payback | 593,750 / 146,718 | 4.0 years |
| CO₂ reduction | 35,100 × 0.40 | 14,040 kg/yr |

**[Screenshot: Building detail panel showing these metrics for a selected building]**

### 3.2 Payback Period Differentiation

With the size-dependent cost model, payback periods vary meaningfully across building sizes:

| Building Category | Roof Area | System Size | Cost/Wp | Payback (Expected) | Payback Range |
|-------------------|-----------|-------------|---------|---------------------|---------------|
| Residential | 50 m² | 3 kWp | 35 THB/Wp | 5.6 years | 4.3–7.5 yrs |
| Small Commercial | 200 m² | 12 kWp | 30 THB/Wp | 4.8 years | 3.7–6.4 yrs |
| Medium Commercial | 500 m² | 30 kWp | 26 THB/Wp | 4.2 years | 3.2–5.5 yrs |
| Large C&I | 2000 m² | 120 kWp | 20 THB/Wp | 3.2 years | 2.5–4.3 yrs |

The uncertainty ranges (±15% irradiance, ±10% cost) provide stakeholders with best-case and worst-case scenarios for investment decisions.

**[Screenshot: Map view showing color-coded buildings — green (≤3.5 yr), blue (3.5–4.5), yellow (4.5–5.5), red (>5.5)]**

### 3.3 Location-Specific Irradiance Variation

The platform accounts for intra-urban irradiance variation within Bangkok:

| Zone | Daily Irradiance | Rationale |
|------|-----------------|-----------|
| Central Bangkok (dense urban) | 4.8 kWh/m²/day | Urban heat island, pollution, shading |
| Mid-ring districts | 5.0 kWh/m²/day | Moderate density |
| Outer Bangkok (suburban) | 5.3 kWh/m²/day | Less pollution, fewer obstructions |

This variation is modeled as a function of distance from the urban core (13.75°N, 100.52°E), consistent with observed urban-rural irradiance gradients in tropical cities [RatedPower, 2022].

---

## 4. AOI Analysis Results

### 4.1 District-Level Analysis Example

When a user selects a district (e.g., Chatuchak), the platform:
1. Queries all buildings within the district boundary (up to 5,000)
2. Computes aggregate statistics (total buildings, total area, average confidence)
3. Ranks buildings by solar potential

**[Screenshot: Left panel showing "Chatuchak" selected with AOI Summary statistics]**

### 4.2 Ranking Output

The ranking system identifies top candidates within an AOI:

| Rank | Roof Area | System Size | Annual Production | Payback | Category |
|------|-----------|-------------|-------------------|---------|----------|
| 1 | 1,850 m² | 111 kWp | 163,000 kWh/yr | 3.2 yrs | Large C&I |
| 2 | 1,200 m² | 72 kWp | 106,000 kWh/yr | 3.5 yrs | Medium Commercial |
| 3 | 980 m² | 59 kWp | 86,000 kWh/yr | 3.6 yrs | Medium Commercial |

**[Screenshot: Ranking panel showing top buildings with "Fly to" buttons]**

---

## 5. GIS Capabilities Demonstrated

### 5.1 Spatial Querying

The platform demonstrates three spatial query modes:

1. **Viewport-based**: Buildings loaded dynamically as the user pans/zooms (bounding box query)
2. **District-based**: All buildings within an administrative boundary (polygon containment test)
3. **Custom AOI**: User-drawn polygon with point-in-polygon filtering

### 5.2 Multi-Criteria Spatial Decision Support

The ranking algorithm combines spatial attributes (location, area) with derived metrics (production, payback) to support site selection decisions. This demonstrates GIS's role in transforming raw geospatial data into actionable decision support.

### 5.3 Thematic Mapping

Buildings are color-coded by payback period, providing immediate visual identification of high-potential areas:

- **Green** (≤3.5 years): Excellent investment — typically large commercial/industrial buildings
- **Blue** (3.5–4.5 years): Good investment — medium commercial buildings
- **Yellow** (4.5–5.5 years): Moderate — smaller commercial buildings
- **Red** (>5.5 years): Longer payback — residential buildings

**[Screenshot: Zoomed-in view showing color variation across different building sizes]**

---

## 6. Validation

### 6.1 Consistency with Industry Benchmarks

| Metric | Our Platform | Industry Reference | Source |
|--------|-------------|-------------------|--------|
| Solar yield (Bangkok) | 1,400–1,600 kWh/kWp/yr | 1,400–1,650 kWh/kWp/yr | IEA PVPS Thailand 2021 |
| Simple payback (C&I) | 3.2–4.5 years | 3–5 years | Krungsri Research 2025 |
| Performance ratio | 0.80 | 0.75–0.82 observed | IEA PVPS Thailand 2021 |
| Installation cost (C&I) | 25 THB/Wp | 25 THB/Wp | Krungsri Research 2025 |

### 6.2 Limitations of Current Results

1. **Clear sky assumption**: pvlib's clear sky model represents theoretical maximum. Actual annual production is typically 15–25% lower due to cloud cover, particularly during monsoon season (June–October).
2. **No inter-building shading**: Dense urban areas may experience significant mutual shading not captured in the model.
3. **Uniform orientation**: All buildings assumed south-facing (azimuth 180°). Actual roof orientations vary.
4. **No building type data**: Classification is size-based only; actual building use (residential/commercial/industrial) is not available in the dataset.

---

## 7. Key Findings

1. **Large commercial/industrial buildings** (>500 m²) in outer Bangkok districts offer the shortest payback periods (3.0–3.5 years) due to economies of scale in installation costs and higher suburban irradiance.

2. **The size-dependent cost model** is essential for meaningful differentiation — without it, all buildings produce identical payback periods (~4.06 years) regardless of size.

3. **GIS-based AOI selection** enables targeted analysis that would be impossible with tabular data alone — stakeholders can identify high-potential clusters within specific administrative boundaries.

4. **Uncertainty quantification** (±15% irradiance, ±10% cost) reveals that even worst-case scenarios for large buildings (4.3 years) remain financially attractive compared to Thailand's typical 25-year system lifetime.
