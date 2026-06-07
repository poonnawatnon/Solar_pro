# Backend API Documentation

## Overview

The Solar Potential API is a RESTful service that provides comprehensive solar photovoltaic potential analysis for buildings across Thailand. The system integrates Google Open Buildings dataset (107M+ building footprints), real-time weather forecasting, and physics-based solar modeling to deliver accurate energy generation estimates.

**Base URL**: `https://solar-weather-api-715107904640.asia-southeast1.run.app`

**Version**: 2.2.0

**Technology Stack**:
- Framework: FastAPI 0.109.0 (Python 3.11)
- Database: Google Cloud BigQuery
- Solar Modeling: pvlib-python 0.10.3
- Weather Data: WxTech 5km Global Weather Forecast API
- Deployment: Google Cloud Run (serverless containers)

**What's New in v2.2.0**:
- Site ranking system for identifying optimal solar opportunities
- Custom polygon analysis for evaluating specific regions
- Enhanced filtering (area, capacity, payback period, permitting status, accuracy level)
- Pagination support for large result sets
- Data quality monitoring endpoints
- Customizable solar calculation parameters
- Detailed calculation breakdowns
- Enhanced data transparency with provenance and accuracy levels

---

## Architecture

### Data Sources

1. **Building Footprints**
   - Source: Google Open Buildings Dataset v3
   - Records: 107,682,789 building footprints
   - Coverage: Thailand nationwide
   - Attributes: Geometry (WKT polygon), area, confidence score, coordinates
   - Storage: BigQuery `trim-descent-452802-t2.openbuildings.thailand_raw`

2. **Weather Forecasting**
   - Provider: WxTech (Weathernews Inc.)
   - Resolution: 5km mesh grid
   - Temporal Coverage: 72-hour hourly + 14-day daily forecasts
   - Update Frequency: 4 times per day
   - Parameters: Solar radiation, temperature, precipitation, humidity, wind, pressure

3. **Solar Irradiance**
   - Primary: pvlib-python clear sky models (Ineichen-Perez)
   - Fallback: NASA POWER API (ALLSKY_SFC_SW_DWN)
   - Resolution: Hourly calculations over full calendar year

### Calculation Methodology

The API employs a two-tier calculation approach:

**Primary Method: pvlib-python Physics-Based Modeling**

The system uses pvlib-python, a community-supported library developed by Sandia National Laboratories, providing research-grade accuracy through:

1. **Solar Position Calculation**
   - Astronomical algorithms for sun position (azimuth, zenith)
   - Accounts for atmospheric refraction and equation of time
   - Hourly resolution over full calendar year

2. **Irradiance Modeling**
   - Clear sky irradiance model (Ineichen-Perez)
   - Decomposition of GHI into DNI and DHI
   - Transposition to tilted plane-of-array (POA) irradiance
   - Ground reflection (albedo) consideration

3. **Temperature Effects**
   - Sandia Array Performance Model (SAPM) for cell temperature
   - Ambient temperature, wind speed, and mounting configuration
   - Temperature coefficient: -0.4%/°C (monocrystalline silicon)

4. **System Performance**
   - PVWatts DC model for module power output
   - Inverter efficiency: 96% nominal
   - System losses: soiling, wiring, mismatch

**Fallback Method: Simplified Empirical Calculation**

Used when pvlib calculation fails or for rapid estimates:
```
annual_production_kWh = system_size_kWp × avg_irradiance × 365 × system_efficiency
```

---

## API Endpoints

### 1. Root Endpoint

**GET /**

Returns API information and available endpoints.

**Rate Limit**: 10 requests/second

**Response**:
```json
{
  "name": "Solar Potential API",
  "version": "2.2.0",
  "source": "BigQuery + WxTech Weather",
  "buildings": "107M+ in Thailand",
  "endpoints": {
    "/stats": "Get database statistics",
    "/buildings/bbox": "Get buildings in bounding box",
    "/buildings/nearby": "Get buildings near a point",
    "/weather/forecast": "Get weather forecast for location",
    "/solar/calculate": "Calculate solar potential",
    "/solar/forecast": "Get weather-enhanced solar forecast",
    "/rankings": "Get top-ranked solar sites",
    "/polygon/analyze": "Analyze solar potential for custom polygon",
    "/admin/data-quality": "Get data quality metrics (requires API key)",
    "/health": "Health check endpoint for monitoring",
    "/docs/methodology": "Get calculation methodology documentation"
  }
}
```

---

### 2. Health Check

**GET /health**

Returns the health status of the API and its dependencies.

**Rate Limit**: 10 requests/second

**Response**:
```json
{
  "status": "healthy",
  "version": "2.2.0",
  "timestamp": "2026-04-17T15:30:00+07:00",
  "checks": {
    "bigquery": "ok",
    "weather_api": "ok",
    "cache": {
      "status": "ok",
      "entries": 42,
      "max_size": 1000
    }
  },
  "uptime_seconds": 123456
}
```

**Status Values**:
- `healthy`: All checks passed
- `degraded`: Some non-critical checks failed
- `unhealthy`: Critical checks failed

---

### 3. Database Statistics

**GET /stats**

Retrieves comprehensive statistics about the building footprint database.

**NEW in v2.2.0**: Added median values, standard deviations, and dataset metadata.

**Cache**: 24 hours

**Rate Limit**: 10 requests/second

**Response**:
```json
{
  "total_buildings": 107682789,
  "confidence": {
    "average": 0.787,
    "median": 0.812,
    "std_dev": 0.123,
    "min": 0.65,
    "max": 0.987
  },
  "area_m2": {
    "average": 96.1,
    "median": 78.5,
    "std_dev": 145.2,
    "min": 2.5,
    "max": 49979.0
  },
  "extent": {
    "latitude": [4.92366889, 22.35084353],
    "longitude": [95.06391105, 106.53483782]
  },
  "dataset_metadata": {
    "source": "Google Open Buildings v3",
    "version": "3.0",
    "collection_date": "2023-06-15T00:00:00Z",
    "ingestion_date": "2024-01-10T00:00:00Z",
    "update_frequency": "quarterly",
    "license": "CC BY 4.0",
    "license_url": "https://creativecommons.org/licenses/by/4.0/"
  }
}
```

**Field Descriptions**:
- `total_buildings`: Total number of building footprints in database
- `confidence.median`: Median detection confidence score (NEW)
- `confidence.std_dev`: Standard deviation of confidence scores (NEW)
- `area_m2.median`: Median building area (NEW)
- `area_m2.std_dev`: Standard deviation of building areas (NEW)
- `dataset_metadata`: Source information and licensing (NEW)

---

### 4. Statistics Distribution

**GET /stats/distribution**

Returns distribution statistics for confidence scores and building areas.

**NEW in v2.2.0**: Added standard deviation calculations.

**Cache**: 24 hours

**Rate Limit**: 10 requests/second

**Response**:
```json
{
  "confidence_buckets": {
    "0.5-0.6": 5234567,
    "0.6-0.7": 12456789,
    "0.7-0.8": 34567890,
    "0.8-0.9": 45678901,
    "0.9-1.0": 9744642
  },
  "cumulative_by_threshold": {
    "0.5": 107682789,
    "0.6": 102448222,
    "0.7": 89991433,
    "0.8": 55423543,
    "0.9": 9744642
  },
  "confidence_std_dev": 0.123,
  "area_std_dev": 145.2,
  "sample_size": 107823,
  "estimated_total": 107682789,
  "note": "Values are estimated from a random sample for performance"
}
```

---

### 5. Buildings by Bounding Box

**GET /buildings/bbox**

Queries building footprints within a specified geographic bounding box with advanced filtering.

**NEW in v2.2.0**: Added area filters, capacity filters, financial filters, permitting status filter, accuracy level filter, pagination, and enhanced building data.

**Cache**: 1 hour

**Rate Limit**: 10 requests/second

**Query Parameters**:
| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| min_lat | float | Yes | - | Minimum latitude (decimal degrees) |
| max_lat | float | Yes | - | Maximum latitude (decimal degrees) |
| min_lon | float | Yes | - | Minimum longitude (decimal degrees) |
| max_lon | float | Yes | - | Maximum longitude (decimal degrees) |
| limit | integer | No | 1000 | Maximum results (max: 5000) |
| offset | integer | No | 0 | Offset for pagination (NEW) |
| min_confidence | float | No | 0.7 | Minimum confidence threshold (0.5-1.0) |
| min_area_m2 | float | No | - | Minimum roof area in m² (NEW) |
| max_area_m2 | float | No | - | Maximum roof area in m² (NEW) |
| min_system_kwp | float | No | - | Minimum solar capacity in kWp (NEW) |
| max_system_kwp | float | No | - | Maximum solar capacity in kWp (NEW) |
| max_payback_years | float | No | - | Maximum payback period in years (NEW) |
| permitting_status | string | No | - | Comma-separated statuses (NEW) |
| min_accuracy_level | string | No | - | Minimum accuracy level: high, medium, low (NEW) |

**Example Request**:
```
GET /buildings/bbox?min_lat=13.7&max_lat=13.8&min_lon=100.5&max_lon=100.6&limit=10&min_confidence=0.8&min_area_m2=100&max_payback_years=5
```

**Response**:
```json
{
  "total": 254709,
  "offset": 0,
  "limit": 10,
  "has_more": true,
  "next_offset": 10,
  "buildings": [
    {
      "id": 338792,
      "open_buildings_id": "7P52PHF5+MGJR",
      "latitude": 13.72422327,
      "longitude": 100.55875705,
      "area_m2": 43690.3299,
      "confidence": 0.976,
      "geometry": {
        "type": "Polygon",
        "coordinates": [[[100.5575567, 13.7236898], ...]]
      },
      "data_provenance": {
        "data_source": "Google Open Buildings v3",
        "collection_method": "ML detection from satellite imagery",
        "last_updated": "2023-06-15T00:00:00Z"
      },
      "confidence_warning": false,
      "accuracy_level": "high",
      "accuracy_factors": {
        "confidence_score": 0.976,
        "data_age_days": 1007,
        "validation_status": "unvalidated"
      },
      "permitting_status": "unknown",
      "data_source": "Google Open Buildings v3",
      "data_collection_date": "2023-06-15T00:00:00Z",
      "data_source_url": "https://sites.research.google/open-buildings/",
      "data_quality_flag": "high"
    }
  ]
}
```

**New Response Fields**:
- `offset`, `has_more`, `next_offset`: Pagination metadata
- `data_provenance`: Data source and collection information
- `confidence_warning`: True if confidence < 0.7
- `accuracy_level`: High/Medium/Low based on confidence and data age
- `accuracy_factors`: Breakdown of accuracy rating
- `permitting_status`: Regulatory approval status
- `data_quality_flag`: Quality indicator based on confidence

---

### 6. Buildings Near Point

**GET /buildings/nearby**

Retrieves buildings within a specified radius of a geographic point.

**NEW in v2.2.0**: Same advanced filters as `/buildings/bbox`, pagination, and enhanced building data.

**Rate Limit**: 10 requests/second

**Query Parameters**:
| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| lat | float | Yes | - | Center point latitude |
| lon | float | Yes | - | Center point longitude |
| radius_m | float | No | 500 | Search radius in meters |
| limit | integer | No | 100 | Maximum results (max: 1000) |
| offset | integer | No | 0 | Offset for pagination (NEW) |
| min_confidence | float | No | 0.7 | Minimum confidence threshold |
| min_area_m2 | float | No | - | Minimum roof area in m² (NEW) |
| max_area_m2 | float | No | - | Maximum roof area in m² (NEW) |
| min_system_kwp | float | No | - | Minimum solar capacity in kWp (NEW) |
| max_system_kwp | float | No | - | Maximum solar capacity in kWp (NEW) |
| max_payback_years | float | No | - | Maximum payback period in years (NEW) |
| permitting_status | string | No | - | Comma-separated statuses (NEW) |
| min_accuracy_level | string | No | - | Minimum accuracy level (NEW) |

**Example Request**:
```
GET /buildings/nearby?lat=13.7563&lon=100.5018&radius_m=1000&limit=5&min_area_m2=100
```

**Response**: Same structure as `/buildings/bbox` with additional `distance_m` field for each building showing distance from query point.

---

### 7. Site Rankings

**GET /rankings**

**NEW in v2.2.0**: Retrieve top-ranked buildings based on multi-factor scoring algorithm.

**Cache**: 24 hours (rankings are pre-calculated daily)

**Rate Limit**: 10 requests/second

**Query Parameters**:
| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| scope | string | No | country | Geographic scope: global, country, region, province |
| scope_value | string | No | TH | Scope identifier (e.g., 'TH', 'Bangkok') |
| limit | integer | No | 100 | Number of results (max: 1000) |
| min_confidence | float | No | 0.7 | Minimum confidence threshold (0.5-1.0) |

**Ranking Algorithm**:
- Solar potential (40% weight): Annual production kWh
- Roof area (20% weight): Larger roofs preferred
- Confidence score (20% weight): Higher confidence preferred
- Payback period (15% weight): Shorter payback preferred
- Permitting status (5% weight): Approved > Pending > Unknown

**Example Request**:
```
GET /rankings?scope=country&scope_value=TH&limit=100&min_confidence=0.8
```

**Response**:
```json
{
  "scope": {"type": "country", "value": "TH"},
  "total_evaluated": 107682789,
  "rankings": [
    {
      "id": 123456,
      "open_buildings_id": "OB_12345",
      "latitude": 13.756,
      "longitude": 100.523,
      "area_m2": 850.5,
      "confidence": 0.95,
      "ranking_score": 87.5,
      "ranking_position": 1,
      "ranking_factors": {
        "solar_potential_score": 35.0,
        "roof_area_score": 18.0,
        "confidence_score": 19.0,
        "payback_score": 13.5,
        "permitting_score": 2.0
      },
      ...
    }
  ],
  "cache_expires_at": "2026-04-18T15:30:00+07:00"
}
```

**Note**: Rankings must be pre-calculated using `calculate_rankings.py` script. If no rankings are available, the endpoint returns an empty result with a message.

---

### 8. Polygon Analysis

**POST /polygon/analyze**

**NEW in v2.2.0**: Calculate aggregated solar potential for custom geographic areas.

**Rate Limit**: 10 requests/second

**Limitations**:
- Maximum 1000 vertices in polygon
- Maximum 1000 km² area
- Maximum 10,000 buildings if `include_buildings=true`

**Request Body**:
```json
{
  "geometry": {
    "type": "Polygon",
    "coordinates": [[[lon, lat], [lon, lat], ...]]
  },
  "min_confidence": 0.7,
  "include_buildings": false,
  "limit": 1000
}
```

**Parameters**:
- `geometry`: GeoJSON Polygon or MultiPolygon
- `min_confidence`: Minimum confidence threshold (default: 0.7)
- `include_buildings`: Include individual building data (default: false)
- `limit`: Max buildings to return if include_buildings=true (default: 1000, max: 10000)

**Example Response**:
```json
{
  "polygon_area_km2": 25.5,
  "total_buildings": 15234,
  "aggregated_stats": {
    "total_area_m2": 1456789.5,
    "total_system_kwp": 291357.9,
    "total_annual_production_kwh": 601234567.0,
    "total_installation_cost_thb": 7283947500.0,
    "avg_confidence": 0.823,
    "avg_payback_years": 3.2
  },
  "buildings": null,
  "processing_time_ms": 1234.5
}
```

**Use Cases**:
- Evaluate solar potential for industrial parks
- Assess opportunities in specific neighborhoods
- Analyze custom development zones
- Calculate regional solar capacity

---

### 9. Data Quality Metrics (Admin)

**GET /admin/data-quality**

**NEW in v2.2.0**: Monitor dataset health and quality metrics.

**Authentication**: Requires API key via `X-API-Key` header

**Cache**: 1 hour

**Rate Limit**: 50 requests/second (authenticated)

**Example Request**:
```
GET /admin/data-quality
Headers:
  X-API-Key: your-api-key-here
```

**Response**:
```json
{
  "total_buildings": 107682789,
  "low_confidence_count": 12456789,
  "low_confidence_percentage": 11.6,
  "data_freshness_days": 45,
  "validation_status": "healthy",
  "quality_by_region": [
    {
      "region": "Bangkok Metropolitan",
      "total": 2345678,
      "avg_confidence": 0.856,
      "quality_flag": "high"
    }
  ],
  "generated_at": "2026-04-17T15:30:00+07:00"
}
```

**Validation Status**:
- `healthy`: Low confidence < 10% and data age < 180 days
- `acceptable`: Low confidence < 20% and data age < 365 days
- `needs_attention`: Above thresholds

**Quality Flags**:
- `high`: Average confidence >= 0.8
- `medium`: Average confidence 0.7-0.8
- `low`: Average confidence < 0.7

---

### 10. Calculation Methodology

**GET /docs/methodology**

**NEW in v2.2.0**: Comprehensive documentation of calculation formulas and parameters.

**Rate Limit**: 10 requests/second

**Response**: Returns detailed JSON documentation including:
- **Formulas**: All calculation formulas with descriptions and examples
- **Parameters**: Defaults, ranges, units, and customizability
- **Calculation Methods**: pvlib vs simplified approaches
- **Data Sources**: Building footprints, solar irradiance, weather data
- **References**: Academic papers and standards
- **Assumptions**: System lifetime, degradation, maintenance
- **Limitations**: Known constraints and accuracy bounds
- **Validation**: Real-world validation results

**Example Response Structure**:
```json
{
  "version": "2.2.0",
  "last_updated": "2026-04-17",
  "formulas": {
    "usable_roof_area": {
      "formula": "building_area × usable_roof_ratio × confidence_adjustment",
      "description": "Calculate the usable roof area...",
      "parameters": {...},
      "example": "250 m² × 0.50 × 0.95 = 118.75 m²"
    },
    ...
  },
  "parameters": {...},
  "calculation_methods": {...},
  "data_sources": {...},
  "references": [...],
  "assumptions": {...},
  "limitations": {...},
  "validation": {...}
}
```

---

### 11. Weather Forecast

**GET /weather/forecast**

Retrieves real-time weather forecast data for a specified location.

**Cache**: 1 hour

**Rate Limit**: 10 requests/second

**Query Parameters**:
| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| lat | float | Yes | - | Latitude (decimal degrees) |
| lon | float | Yes | - | Longitude (decimal degrees) |
| timezone | string | No | Asia/Bangkok | IANA timezone identifier |

**Example Request**:
```
GET /weather/forecast?lat=13.7563&lon=100.5018
```

**Response**:
```json
{
  "location": {
    "lat": 13.7563,
    "lon": 100.5018,
    "timezone": "Asia/Bangkok"
  },
  "impact_summary": {
    "impact_level": "good",
    "total_rain_24h": 0,
    "rainy_hours": 0,
    "max_temperature": 36,
    "avg_temperature": 31.1,
    "peak_solar_radiation": 1165,
    "avg_solar_radiation": 380,
    "summary": "Weather impact: Good"
  },
  "hourly_count": 73,
  "daily_count": 15,
  "fetched_at": "2026-03-30T15:30:00+07:00",
  "next_24h_preview": [
    {
      "time": "2026-03-30T16:00:00+07:00",
      "weather": "sunny",
      "temp": 34,
      "solar_radiation": 1079,
      "rain": 0.0
    }
  ]
}
```

**Weather Impact Levels**:
- `excellent`: No rain, high solar radiation (>800 W/m²)
- `good`: Minimal rain (<5mm), moderate radiation (400-800 W/m²)
- `fair`: Light rain (5-20mm), reduced radiation (200-400 W/m²)
- `poor`: Heavy rain (>20mm), low radiation (<200 W/m²)

---

### 12. Solar Generation Forecast

**GET /solar/forecast**

Generates weather-enhanced solar generation forecast for a PV system.

**Rate Limit**: 10 requests/second

**Query Parameters**:
| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| lat | float | Yes | - | System latitude |
| lon | float | Yes | - | System longitude |
| system_kwp | float | Yes | - | System size in kWp |
| timezone | string | No | Asia/Bangkok | IANA timezone identifier |

**Example Request**:
```
GET /solar/forecast?lat=13.7563&lon=100.5018&system_kwp=5
```

**Response**:
```json
{
  "location": {
    "lat": 13.7563,
    "lon": 100.5018
  },
  "system_kwp": 5.0,
  "next_24h_generation_kwh": 37.0,
  "weather_quality_score": 44,
  "avg_solar_radiation_24h": 380,
  "hourly_forecast": [
    {
      "time": "2026-03-30T16:00:00+07:00",
      "solar_radiation": 1079,
      "temperature": 34,
      "weather": "sunny",
      "generation_kwh": 4.2,
      "generation_factor": 0.85
    }
  ],
  "weekly_outlook": [
    {
      "date": "2026-03-30",
      "solar_radiation": 28.86,
      "max_temp": 34,
      "rain_probability": 0,
      "estimated_generation": 25.8
    }
  ],
  "analysis_time": "2026-03-30T15:30:00+07:00"
}
```

**Calculation Method**:
```
generation_kwh = system_kwp × (solar_radiation / 1000) × generation_factor
```

Where:
- `generation_factor`: Accounts for temperature derating, system losses, and inverter efficiency
- Typical range: 0.75-0.90 depending on conditions

---

### 13. Solar Potential Calculation

**POST /solar/calculate**

Calculates comprehensive solar photovoltaic potential for a building.

**NEW in v2.2.0**: Custom parameters support, detailed calculation breakdown, custom parameters tracking.

**Rate Limit**: 10 requests/second

**Request Body**:
```json
{
  "latitude": 13.7563,
  "longitude": 100.5018,
  "area_m2": 250.0,
  "confidence": 0.95,
  "tilt": null,
  "azimuth": 180,
  "custom_params": {
    "panel_efficiency": 0.22,
    "system_efficiency": 0.85,
    "usable_roof_ratio": 0.60,
    "cost_per_wp": 23.0,
    "electricity_rate": 4.50,
    "co2_factor": 0.35
  }
}
```

**Parameters**:
| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| latitude | float | Yes | - | Building latitude |
| longitude | float | Yes | - | Building longitude |
| area_m2 | float | Yes | - | Building roof area (m²) |
| confidence | float | Yes | - | Detection confidence (0-1) |
| tilt | float | No | latitude | Panel tilt angle (degrees) |
| azimuth | float | No | 180 | Panel azimuth (0=N, 180=S) |
| custom_params | object | No | - | Custom calculation parameters (NEW) |

**Custom Parameters** (all optional):
| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| panel_efficiency | 0.15-0.25 | 0.20 | Solar panel efficiency ratio |
| system_efficiency | 0.70-0.90 | 0.80 | System performance ratio |
| usable_roof_ratio | 0.30-0.70 | 0.50 | Usable roof percentage |
| cost_per_wp | 20-50 | 25 | Installation cost (THB/Wp) |
| electricity_rate | 3.0-6.0 | 4.18 | Electricity rate (THB/kWh) |
| co2_factor | 0.30-0.50 | 0.40 | CO₂ emission factor (kgCO₂/kWh) |

**Response**:
```json
{
  "usable_roof_area": 119.0,
  "system_size_kwp": 23.8,
  "annual_production_kwh": 49080.0,
  "installation_cost_thb": 593750.0,
  "annual_savings_thb": 205153.0,
  "payback_period_years": 2.9,
  "co2_reduction_kg": 19632.0,
  "co2_reduction_ton": 19.6,
  "irradiance_source": "pvlib (Clear Sky Model)",
  "irradiance_kwh_m2_day": 5.64,
  "weather_forecast": {
    "next_24h_generation": 58.4,
    "weather_quality_score": 44,
    "weekly_outlook": [...]
  },
  "calculation_breakdown": {
    "step_1_usable_area": {
      "formula": "area_m2 × usable_roof_ratio × confidence_adjustment",
      "inputs": {
        "area_m2": 250.0,
        "usable_roof_ratio": 0.50,
        "confidence_adjustment": 0.95
      },
      "result": 118.75,
      "unit": "m²"
    },
    "step_2_system_size": {
      "formula": "usable_roof_area × panel_efficiency",
      "inputs": {
        "usable_roof_area": 118.75,
        "panel_efficiency": 0.20
      },
      "result": 23.75,
      "unit": "kWp"
    },
    "step_3_annual_production": {
      "formula": "system_size_kwp × avg_irradiance × 365 × system_efficiency",
      "inputs": {
        "system_size_kwp": 23.75,
        "avg_irradiance": 5.64,
        "days_per_year": 365,
        "system_efficiency": 0.80
      },
      "result": 49080.0,
      "unit": "kWh/year"
    },
    "step_4_financial": {
      "formula": "installation_cost / annual_savings",
      "inputs": {
        "installation_cost_thb": 593750.0,
        "annual_savings_thb": 205153.0
      },
      "result": 2.9,
      "unit": "years"
    }
  },
  "custom_parameters": {
    "panel_efficiency": 0.22,
    "cost_per_wp": 23.0
  },
  "assumptions": {
    "panel_efficiency": 0.22,
    "system_efficiency": 0.80,
    "usable_roof_ratio": 0.50,
    "cost_per_wp": 23.0,
    "electricity_rate": 4.18,
    "co2_factor": 0.40,
    "calculation_method": "pvlib_with_weather"
  }
}
```

**New Response Fields**:
- `calculation_breakdown`: Step-by-step calculation details with formulas and inputs
- `custom_parameters`: Tracks which parameters were customized

---

## Calculation Parameters

All parameters are referenced to published sources and Thailand-specific data.

### Solar Irradiance

**Default Value**: 5.06 kWh/m²/day

**Source**: World Bank Global Solar Atlas via RatedPower (2022)

**Regional Variation**:
- Bangkok/Central: 4.8-5.3 kWh/m²/day
- Seasonal Peak (April-May): 5.6-6.7 kWh/m²/day

**Dynamic Source**: NASA POWER API ALLSKY_SFC_SW_DWN parameter when available

**Reference**: https://ratedpower.com/blog/solar-energy-thailand/

### Panel Efficiency

**Value**: 20% (0.20)

**Technology**: Standard commercial monocrystalline silicon

**Industry Range**: 18-22% (IRENA, IEA PVPS Thailand 2021)

**Justification**: Representative of current market-available modules

### System Efficiency (Performance Ratio)

**Value**: 80% (0.80)

**Standard**: IEC 61724

**Thailand Studies**: 75-82% observed in rooftop installations

**Loss Factors**:
- Inverter losses: 2-5%
- Wiring losses: 2%
- Soiling/dust: 3%
- Temperature derating: 5-8% (Thailand climate)
- Mismatch losses: 2%

**Reference**: IEA PVPS National Survey Report Thailand 2021
https://iea-pvps.org/wp-content/uploads/2022/09/NSR-of-PV-Power-Applications-in-Thailand-2021.pdf

### Usable Roof Area

**Value**: 50% (0.50)

**Justification**: Conservative estimate for Thailand urban buildings

**Exclusions**:
- HVAC equipment and water tanks
- Roof edge setbacks (safety and wind loading)
- Shading from parapet walls and adjacent structures
- Access pathways and maintenance clearances

**Building Type Variation**:
- Residential: 55-60%
- Commercial/Industrial: 40-50%

**Reference**: "Evaluating rooftop solar PV potential in Thailand" (DEDE data 2022)
https://www.researchgate.net/figure/Breakdown-of-the-costs-of-a-100-kWp-solar-rooftop-PV-system

### Installation Cost

**Value**: 25 THB/Wp

**Segment**: Commercial and Industrial (C&I) rooftop systems

**Trend**: Decreased from 27.5 THB/Wp (2020) to 25 THB/Wp (2024)

**Residential Systems**: Higher at approximately 39 THB/Wp due to smaller scale

**Academic Benchmark**: 25.14 THB/Wp for 100 kWp hospital system in Southern Thailand

**References**:
- Krungsri Research "Rooftop Solar Business Models Thailand" 2025
  https://www.krungsri.com/en/research/research-intelligence/solar-rooftop-2-2025
- ResearchGate breakdown study (DEDE data)

### Electricity Rate

**Value**: 4.18 THB/kWh

**Basis**: 2024 actual average rate

**Context**: Government capped rate at 3.99 THB/kWh through end of 2025

**Historical Average**: 4.26 THB/kWh (2024-2025 period)

**Rate Authority**: Energy Regulatory Commission (ERC), Metropolitan Electricity Authority (MEA), Provincial Electricity Authority (PEA)

**References**:
- https://www.globalpetrolprices.com/Thailand/electricity_prices/
- https://www.nationthailand.com/business/economy/40049646
- Krungsri Research citing ERC data

### CO₂ Emission Factor

**Value**: 0.40 kgCO₂/kWh

**Exact Value**: 0.399 kgCO₂/kWh (2024)

**Trend**: Decreased from 0.438 kgCO₂/kWh (2023)

**Source**: Energy Policy and Planning Office (EPPO), Ministry of Energy Thailand

**Data Provider**: CEIC

**Reference**: https://www.ceicdata.com/en/thailand/carbon-dioxide-emissions-statistics

---

## Calculation Formulas

### 1. Usable Roof Area

```
usable_roof_area = building_area × usable_roof_ratio × confidence_adjustment
```

Where:
```
confidence_adjustment = max(building_confidence, 0.7)
```

This accounts for Google Open Buildings detection uncertainty.

### 2. System Size

```
system_size_kWp = usable_roof_area × panel_efficiency
```

Based on Standard Test Conditions (STC): 1 m² of panel at 20% efficiency under 1 kW/m² irradiance = 0.20 kWp.

### 3. Annual Energy Production

**pvlib method (primary)**:

```python
for each hour in year:
    solar_position = calculate_sun_position(latitude, longitude, timestamp)
    clearsky_irradiance = ineichen_clearsky_model(solar_position)
    poa_irradiance = transpose_to_plane(clearsky_irradiance, tilt, azimuth)
    cell_temperature = sapm_temperature_model(poa_irradiance, ambient_temp, wind_speed)
    dc_power = pvwatts_dc_model(poa_irradiance, cell_temperature, system_size_kWp)
    ac_power = dc_power × inverter_efficiency

annual_production_kWh = sum(ac_power) / 1000
```

**Simplified method (fallback)**:

```
annual_production_kWh = system_size_kWp × avg_irradiance × 365 × system_efficiency
```

### 4. Financial Metrics

```
installation_cost_THB = system_size_kWp × 1000 × cost_per_Wp

annual_savings_THB = annual_production_kWh × electricity_rate

payback_period_years = installation_cost_THB / annual_savings_THB
```

### 5. Environmental Impact

```
co2_reduction_kg_per_year = annual_production_kWh × co2_emission_factor

co2_reduction_tonnes_per_year = co2_reduction_kg_per_year / 1000
```

---

## Error Handling

### HTTP Status Codes

| Code | Description |
|------|-------------|
| 200 | Success |
| 400 | Bad Request - Invalid parameters |
| 401 | Unauthorized - Missing or invalid API key |
| 404 | Not Found - Endpoint does not exist |
| 413 | Payload Too Large - Polygon exceeds size limits |
| 422 | Unprocessable Entity - Validation error |
| 429 | Too Many Requests - Rate limit exceeded |
| 500 | Internal Server Error |
| 503 | Service Unavailable - BigQuery quota exceeded |

### Error Response Format

**NEW in v2.2.0**: Standardized error response format with request IDs and timestamps.

```json
{
  "error": "ValidationError",
  "detail": "min_confidence must be between 0.5 and 1.0, got 1.5",
  "status_code": 422,
  "timestamp": "2026-04-17T15:30:00+07:00",
  "request_id": "req_abc123"
}
```

### Common Errors

**Invalid Coordinates**:
```json
{
  "error": "ValidationError",
  "detail": "latitude: ensure this value is less than or equal to 90",
  "status_code": 422,
  "timestamp": "2026-04-17T15:30:00+07:00",
  "request_id": "req_abc123"
}
```

**Invalid Filter Parameters**:
```json
{
  "error": "ValidationError",
  "detail": "min_area_m2 must be <= max_area_m2",
  "status_code": 422,
  "timestamp": "2026-04-17T15:30:00+07:00",
  "request_id": "req_abc123"
}
```

**Custom Parameter Out of Range**:
```json
{
  "error": "ValidationError",
  "detail": "panel_efficiency must be between 0.15 and 0.25, got 0.30",
  "status_code": 422,
  "timestamp": "2026-04-17T15:30:00+07:00",
  "request_id": "req_abc123"
}
```

**Polygon Too Large**:
```json
{
  "error": "PayloadTooLarge",
  "detail": "Polygon area (1250.5 km²) exceeds maximum of 1000 km²",
  "status_code": 413,
  "timestamp": "2026-04-17T15:30:00+07:00",
  "request_id": "req_abc123"
}
```

**Missing API Key**:
```json
{
  "error": "Unauthorized",
  "detail": "Missing API key. Provide X-API-Key header.",
  "status_code": 401,
  "timestamp": "2026-04-17T15:30:00+07:00",
  "request_id": "req_abc123"
}
```

**Rate Limit Exceeded**:
```json
{
  "error": "RateLimitExceeded",
  "detail": "Rate limit exceeded: 10 per 1 second",
  "status_code": 429,
  "timestamp": "2026-04-17T15:30:00+07:00",
  "request_id": "req_abc123"
}
```

---

## Rate Limiting

**NEW in v2.2.0**: Enforced rate limiting for all endpoints.

### Rate Limits by Endpoint Type

| Endpoint Type | Rate Limit | Description |
|---------------|------------|-------------|
| Public endpoints | 10 req/second | Most GET endpoints |
| Authenticated endpoints | 50 req/second | Admin endpoints with API key |

### Rate Limit Headers

Responses include rate limit information in headers:
- `X-RateLimit-Limit`: Maximum requests per window
- `X-RateLimit-Remaining`: Remaining requests in current window
- `X-RateLimit-Reset`: Time when the rate limit resets

### Best Practices

- Implement exponential backoff when receiving 429 responses
- Cache responses when possible (check `Cache-Control` headers)
- Use pagination for large result sets
- Batch requests when appropriate

---

## Caching

**NEW in v2.2.0**: Comprehensive caching strategy with cache headers.

### Cache Configuration

| Endpoint | TTL | Cache Key |
|----------|-----|-----------|
| `/stats` | 24 hours | Static |
| `/stats/distribution` | 24 hours | Static |
| `/buildings/bbox` | 1 hour | bbox + filters |
| `/buildings/nearby` | No cache | - |
| `/weather/forecast` | 1 hour | lat + lon |
| `/rankings` | 24 hours | scope + scope_value |
| `/polygon/analyze` | No cache | - |
| `/solar/calculate` | No cache | - |
| `/admin/data-quality` | 1 hour | Static |

### Cache Headers

Responses include cache information:
- `Cache-Control`: Cache directives (e.g., `public, max-age=3600`)
- `X-Cache-Status`: HIT or MISS
- `X-Request-ID`: Unique request identifier
- `X-Response-Time`: Response time in milliseconds

**Example**:
```
Cache-Control: public, max-age=3600
X-Cache-Status: HIT
X-Request-ID: req_abc123
X-Response-Time: 45.23ms
```

---

## Authentication

**NEW in v2.2.0**: API key authentication for admin endpoints.

### Public Endpoints

Most endpoints are public and do not require authentication:
- `/stats`, `/stats/distribution`
- `/buildings/bbox`, `/buildings/nearby`
- `/weather/forecast`, `/solar/forecast`, `/solar/calculate`
- `/rankings`, `/polygon/analyze`
- `/health`, `/docs/methodology`

### Admin Endpoints

Admin endpoints require API key authentication via `X-API-Key` header:
- `/admin/data-quality`

**Example Request**:
```bash
curl -H "X-API-Key: your-api-key-here" \
  https://solar-weather-api-715107904640.asia-southeast1.run.app/admin/data-quality
```

### Obtaining an API Key

Contact the API administrator to obtain an API key for admin endpoints.

For production deployment:
- API keys are stored in `ADMIN_API_KEYS` environment variable (comma-separated)
- Consider implementing OAuth 2.0 for user-facing applications
- Use Cloud Run IAM for service-to-service calls

---

## Deployment Information

### Infrastructure

- **Platform**: Google Cloud Run (serverless)
- **Region**: asia-southeast1 (Singapore)
- **Container**: Python 3.11-slim with FastAPI
- **Memory**: 1 GiB
- **CPU**: 2 vCPU
- **Scaling**: 0-10 instances (auto-scaling)
- **Timeout**: 300 seconds

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| GCP_PROJECT | Google Cloud Project ID | Yes |
| WXTECH_API_KEY | WxTech Weather API key | No |

### Dependencies

Core packages (requirements.txt):
```
fastapi==0.109.0
uvicorn[standard]==0.27.0
google-cloud-bigquery==3.14.1
pandas==2.1.4
numpy==1.26.2
requests==2.31.0
pvlib==0.10.3
aiohttp==3.9.1
```

---

## Testing

### Health Check

```bash
curl https://solar-weather-api-715107904640.asia-southeast1.run.app/
```

Expected: HTTP 200 with API information

### Database Connectivity

```bash
curl https://solar-weather-api-715107904640.asia-southeast1.run.app/stats
```

Expected: HTTP 200 with database statistics

### Solar Calculation

```bash
curl -X POST https://solar-weather-api-715107904640.asia-southeast1.run.app/solar/calculate \
  -H "Content-Type: application/json" \
  -d '{
    "latitude": 13.7563,
    "longitude": 100.5018,
    "area_m2": 250,
    "confidence": 0.95
  }'
```

Expected: HTTP 200 with solar potential calculations

---

## API Versioning

Current version: 2.2.0

Version history:
- **2.2.0** (2026-04-17): Added rankings, polygon analysis, enhanced filtering, data quality metrics, custom parameters, calculation breakdowns, pagination, rate limiting, caching, authentication
- **2.1.0** (2026-03-30): Added BigQuery integration, weather forecasting
- **2.0.0**: Initial production release with pvlib integration
- **1.0.0**: Beta release with basic solar calculations

---

## Support and Contact

For technical issues or questions:
- GitHub Issues: https://github.com/EayonTinthai/gis-solar-potential-cpe/issues
- Repository: https://github.com/EayonTinthai/gis-solar-potential-cpe
- Documentation: https://solar-weather-api-715107904640.asia-southeast1.run.app/docs

---

## References

1. IEA PVPS (2021). "National Survey Report of PV Power Applications in Thailand 2021"
   https://iea-pvps.org/wp-content/uploads/2022/09/NSR-of-PV-Power-Applications-in-Thailand-2021.pdf

2. Krungsri Research (2025). "Rooftop Solar Business Models Thailand"
   https://www.krungsri.com/en/research/research-intelligence/solar-rooftop-2-2025

3. RatedPower (2022). "Solar Energy in Thailand: Market Overview and Potential"
   https://ratedpower.com/blog/solar-energy-thailand/

4. CEIC Data. "Thailand Carbon Dioxide Emissions Statistics"
   https://www.ceicdata.com/en/thailand/carbon-dioxide-emissions-statistics

5. Google Research (2024). "Open Buildings Dataset"
   https://sites.research.google/open-buildings/

6. pvlib-python Documentation
   https://pvlib-python.readthedocs.io/

7. BigQuery Documentation
   https://cloud.google.com/bigquery/docs

8. FastAPI Documentation
   https://fastapi.tiangolo.com/

---

**Document Version**: 2.0  
**Last Updated**: April 17, 2026  
**API Version**: 2.2.0
