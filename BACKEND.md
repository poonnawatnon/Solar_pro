# Solar Potential API - Backend Documentation

## Table of Contents

1. [Overview](#overview)
2. [Quick Start](#quick-start)
3. [Authentication](#authentication)
4. [Rate Limiting](#rate-limiting)
5. [Caching](#caching)
6. [API Endpoints](#api-endpoints)
7. [Data Models](#data-models)
8. [Error Handling](#error-handling)
9. [Calculation Methodology](#calculation-methodology)
10. [Performance](#performance)
11. [Testing](#testing)
12. [Support](#support)

---

## Overview

The Solar Potential API provides comprehensive solar photovoltaic potential analysis for buildings across Thailand. The system integrates Google Open Buildings dataset (107M+ building footprints), real-time weather forecasting, and physics-based solar modeling.

### Base URL

```
https://solar-weather-api-715107904640.asia-southeast1.run.app
```

### API Version

**Current Version**: 2.2.0

**Release Date**: April 17, 2026

### Technology Stack

- **Framework**: FastAPI 0.109.0 (Python 3.11)
- **Database**: Google Cloud BigQuery
- **Solar Modeling**: pvlib-python 0.10.3
- **Weather Data**: WxTech 5km Global Weather Forecast API
- **Deployment**: Google Cloud Run (serverless)

### What's New in v2.2.0

- Site ranking system for identifying optimal solar opportunities
- Custom polygon analysis for evaluating specific regions
- Enhanced filtering (area, capacity, payback period, permitting status, accuracy level)
- Pagination support for large result sets
- Data quality monitoring endpoints
- Customizable solar calculation parameters
- Detailed calculation breakdowns
- Enhanced data transparency with provenance and accuracy levels
- Rate limiting and caching
- API key authentication for admin endpoints

---

## Quick Start

### 1. Test API Connectivity

```bash
curl https://solar-weather-api-715107904640.asia-southeast1.run.app/health
```

### 2. Get Database Statistics

```bash
curl https://solar-weather-api-715107904640.asia-southeast1.run.app/stats
```

### 3. Query Buildings

```bash
curl "https://solar-weather-api-715107904640.asia-southeast1.run.app/buildings/bbox?min_lat=13.7&max_lat=13.8&min_lon=100.5&max_lon=100.6&limit=10"
```

### 4. Calculate Solar Potential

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


---

## Authentication

### Public Endpoints

Most endpoints are public and do not require authentication:

- `/` - API root information
- `/health` - Health check
- `/stats` - Database statistics
- `/stats/distribution` - Statistics distribution
- `/buildings/bbox` - Buildings in bounding box
- `/buildings/nearby` - Buildings near point
- `/weather/forecast` - Weather forecast
- `/solar/calculate` - Solar potential calculation
- `/solar/forecast` - Solar generation forecast
- `/rankings` - Site rankings
- `/polygon/analyze` - Polygon analysis
- `/docs/methodology` - Methodology documentation

### Admin Endpoints

Admin endpoints require API key authentication via `X-API-Key` header:

- `/admin/data-quality` - Data quality metrics

**Example Request**:

```bash
curl -H "X-API-Key: your-api-key-here" \
  https://solar-weather-api-715107904640.asia-southeast1.run.app/admin/data-quality
```

**Obtaining an API Key**: Contact the API administrator.

---

## Rate Limiting

### Rate Limits

| Endpoint Type | Rate Limit | Description |
|---------------|------------|-------------|
| Public endpoints | 10 requests/second | Most GET endpoints |
| Authenticated endpoints | 50 requests/second | Admin endpoints with API key |

### Rate Limit Headers

Responses include rate limit information:

- `X-RateLimit-Limit`: Maximum requests per window
- `X-RateLimit-Remaining`: Remaining requests in current window
- `X-RateLimit-Reset`: Time when the rate limit resets

### Handling Rate Limits

When you receive a `429 Too Many Requests` response:

1. Implement exponential backoff
2. Check `X-RateLimit-Reset` header for reset time
3. Cache responses when possible
4. Use pagination for large result sets

**Example 429 Response**:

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

## Caching

### Cache Strategy

| Endpoint | TTL | Cache Key |
|----------|-----|-----------|
| `/stats` | 24 hours | Static |
| `/stats/distribution` | 24 hours | Static |
| `/buildings/bbox` | 1 hour | bbox + filters |
| `/weather/forecast` | 1 hour | lat + lon |
| `/rankings` | 24 hours | scope + scope_value |
| `/admin/data-quality` | 1 hour | Static |
| `/buildings/nearby` | No cache | - |
| `/polygon/analyze` | No cache | - |
| `/solar/calculate` | No cache | - |

### Cache Headers

Responses include cache information:

- `Cache-Control`: Cache directives (e.g., `public, max-age=3600`)
- `X-Cache-Status`: `HIT` or `MISS`
- `X-Request-ID`: Unique request identifier
- `X-Response-Time`: Response time in milliseconds

**Example Response Headers**:

```
Cache-Control: public, max-age=3600
X-Cache-Status: HIT
X-Request-ID: req_abc123
X-Response-Time: 45.23ms
```

### Best Practices

1. Check `Cache-Control` headers to determine if response can be cached
2. Use `X-Cache-Status` to monitor cache effectiveness
3. Implement client-side caching for frequently accessed data
4. Respect cache TTLs to avoid stale data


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
- `confidence.median`: Median detection confidence score
- `confidence.std_dev`: Standard deviation of confidence scores
- `area_m2.median`: Median building area
- `area_m2.std_dev`: Standard deviation of building areas
- `dataset_metadata`: Source information and licensing

---

### 4. Statistics Distribution

**GET /stats/distribution**

Returns distribution statistics for confidence scores and building areas.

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
| offset | integer | No | 0 | Offset for pagination |
| min_confidence | float | No | 0.7 | Minimum confidence threshold (0.5-1.0) |
| min_area_m2 | float | No | - | Minimum roof area in m² |
| max_area_m2 | float | No | - | Maximum roof area in m² |
| min_system_kwp | float | No | - | Minimum solar capacity in kWp |
| max_system_kwp | float | No | - | Maximum solar capacity in kWp |
| max_payback_years | float | No | - | Maximum payback period in years |
| permitting_status | string | No | - | Comma-separated statuses: approved,pending,not_required,unknown |
| min_accuracy_level | string | No | - | Minimum accuracy level: high, medium, low |

**Example Request**:

```bash
curl "https://solar-weather-api-715107904640.asia-southeast1.run.app/buildings/bbox?min_lat=13.7&max_lat=13.8&min_lon=100.5&max_lon=100.6&limit=10&min_confidence=0.8&min_area_m2=100&max_payback_years=5"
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

**Response Fields**:

- `total`: Total matching records
- `offset`: Current offset
- `limit`: Current limit
- `has_more`: Boolean indicating more results available
- `next_offset`: Suggested offset for next page
- `buildings`: Array of building objects

**Building Object Fields**:

- `id`: Unique building identifier
- `open_buildings_id`: Google Open Buildings ID
- `latitude`, `longitude`: Geographic coordinates
- `area_m2`: Building roof area in square meters
- `confidence`: Detection confidence score (0-1)
- `geometry`: GeoJSON polygon geometry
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

**Rate Limit**: 10 requests/second

**Query Parameters**:

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| lat | float | Yes | - | Center point latitude |
| lon | float | Yes | - | Center point longitude |
| radius_m | float | No | 500 | Search radius in meters |
| limit | integer | No | 100 | Maximum results (max: 1000) |
| offset | integer | No | 0 | Offset for pagination |
| min_confidence | float | No | 0.7 | Minimum confidence threshold |
| min_area_m2 | float | No | - | Minimum roof area in m² |
| max_area_m2 | float | No | - | Maximum roof area in m² |
| min_system_kwp | float | No | - | Minimum solar capacity in kWp |
| max_system_kwp | float | No | - | Maximum solar capacity in kWp |
| max_payback_years | float | No | - | Maximum payback period in years |
| permitting_status | string | No | - | Comma-separated statuses |
| min_accuracy_level | string | No | - | Minimum accuracy level |

**Example Request**:

```bash
curl "https://solar-weather-api-715107904640.asia-southeast1.run.app/buildings/nearby?lat=13.7563&lon=100.5018&radius_m=1000&limit=5&min_area_m2=100"
```

**Response**: Same structure as `/buildings/bbox` with additional `distance_m` field for each building showing distance from query point.


---

### 7. Site Rankings

**GET /rankings**

Retrieve top-ranked buildings based on multi-factor scoring algorithm.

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

```bash
curl "https://solar-weather-api-715107904640.asia-southeast1.run.app/rankings?scope=country&scope_value=TH&limit=100&min_confidence=0.8"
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
      "data_provenance": {...},
      "accuracy_level": "high",
      "permitting_status": "unknown",
      "data_quality_flag": "high"
    }
  ],
  "cache_expires_at": "2026-04-18T15:30:00+07:00"
}
```

**Note**: Rankings must be pre-calculated using `calculate_rankings.py` script. If no rankings are available, the endpoint returns an empty result with a message.

---

### 8. Polygon Analysis

**POST /polygon/analyze**

Calculate aggregated solar potential for custom geographic areas.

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

**Example Request**:

```bash
curl -X POST https://solar-weather-api-715107904640.asia-southeast1.run.app/polygon/analyze \
  -H "Content-Type: application/json" \
  -d '{
    "geometry": {
      "type": "Polygon",
      "coordinates": [[[100.5, 13.7], [100.6, 13.7], [100.6, 13.8], [100.5, 13.8], [100.5, 13.7]]]
    },
    "min_confidence": 0.7,
    "include_buildings": false
  }'
```

**Response**:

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

Monitor dataset health and quality metrics.

**Authentication**: Requires API key via `X-API-Key` header

**Cache**: 1 hour

**Rate Limit**: 50 requests/second (authenticated)

**Example Request**:

```bash
curl -H "X-API-Key: your-api-key-here" \
  https://solar-weather-api-715107904640.asia-southeast1.run.app/admin/data-quality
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

Comprehensive documentation of calculation formulas and parameters.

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
      "description": "Calculate the usable roof area for solar panel installation",
      "parameters": {
        "building_area": "Total roof area in m²",
        "usable_roof_ratio": "Percentage of roof suitable for panels (default: 0.50)",
        "confidence_adjustment": "Adjustment based on detection confidence"
      },
      "example": "250 m² × 0.50 × 0.95 = 118.75 m²"
    },
    "system_size": {
      "formula": "usable_roof_area × panel_efficiency",
      "description": "Calculate solar system capacity in kWp",
      "parameters": {
        "usable_roof_area": "Usable roof area in m²",
        "panel_efficiency": "Panel efficiency ratio (default: 0.20)"
      },
      "example": "118.75 m² × 0.20 = 23.75 kWp"
    },
    "annual_production": {
      "formula": "system_size_kwp × avg_irradiance × 365 × system_efficiency",
      "description": "Calculate annual energy production",
      "parameters": {
        "system_size_kwp": "System capacity in kWp",
        "avg_irradiance": "Average daily irradiance in kWh/m²/day",
        "system_efficiency": "System performance ratio (default: 0.80)"
      },
      "example": "23.75 kWp × 5.06 kWh/m²/day × 365 × 0.80 = 35,000 kWh/year"
    }
  },
  "parameters": {
    "panel_efficiency": {
      "default": 0.20,
      "range": [0.15, 0.25],
      "unit": "ratio",
      "customizable": true,
      "description": "Standard monocrystalline silicon panel efficiency"
    },
    "system_efficiency": {
      "default": 0.80,
      "range": [0.70, 0.90],
      "unit": "ratio",
      "customizable": true,
      "description": "System performance ratio including all losses"
    }
  },
  "data_sources": {
    "buildings": "Google Open Buildings v3 (107M+ footprints)",
    "irradiance": "pvlib-python clear sky models + NASA POWER API",
    "weather": "WxTech 5km Global Weather Forecast API"
  },
  "references": [
    "IEA PVPS National Survey Report Thailand 2021",
    "Krungsri Research Rooftop Solar Business Models 2025",
    "RatedPower Solar Energy in Thailand Market Overview"
  ]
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

```bash
curl "https://solar-weather-api-715107904640.asia-southeast1.run.app/weather/forecast?lat=13.7563&lon=100.5018"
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

```bash
curl "https://solar-weather-api-715107904640.asia-southeast1.run.app/solar/forecast?lat=13.7563&lon=100.5018&system_kwp=5"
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
| custom_params | object | No | - | Custom calculation parameters |

**Custom Parameters** (all optional):

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| panel_efficiency | 0.15-0.25 | 0.20 | Solar panel efficiency ratio |
| system_efficiency | 0.70-0.90 | 0.80 | System performance ratio |
| usable_roof_ratio | 0.30-0.70 | 0.50 | Usable roof percentage |
| cost_per_wp | 20-50 | 25 | Installation cost (THB/Wp) |
| electricity_rate | 3.0-6.0 | 4.18 | Electricity rate (THB/kWh) |
| co2_factor | 0.30-0.50 | 0.40 | CO₂ emission factor (kgCO₂/kWh) |

**Example Request**:

```bash
curl -X POST https://solar-weather-api-715107904640.asia-southeast1.run.app/solar/calculate \
  -H "Content-Type: application/json" \
  -d '{
    "latitude": 13.7563,
    "longitude": 100.5018,
    "area_m2": 250,
    "confidence": 0.95,
    "custom_params": {
      "panel_efficiency": 0.22,
      "cost_per_wp": 23.0
    }
  }'
```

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
        "panel_efficiency": 0.22
      },
      "result": 26.125,
      "unit": "kWp"
    },
    "step_3_annual_production": {
      "formula": "system_size_kwp × avg_irradiance × 365 × system_efficiency",
      "inputs": {
        "system_size_kwp": 26.125,
        "avg_irradiance": 5.64,
        "days_per_year": 365,
        "system_efficiency": 0.80
      },
      "result": 43000.0,
      "unit": "kWh/year"
    },
    "step_4_financial": {
      "formula": "installation_cost / annual_savings",
      "inputs": {
        "installation_cost_thb": 600875.0,
        "annual_savings_thb": 193500.0
      },
      "result": 3.1,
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

**Response Fields**:

- `usable_roof_area`: Usable roof area for solar panels (m²)
- `system_size_kwp`: Solar system capacity (kWp)
- `annual_production_kwh`: Estimated annual energy production (kWh/year)
- `installation_cost_thb`: Total installation cost (THB)
- `annual_savings_thb`: Annual electricity cost savings (THB/year)
- `payback_period_years`: Simple payback period (years)
- `co2_reduction_kg`: Annual CO₂ emission reduction (kg/year)
- `co2_reduction_ton`: Annual CO₂ emission reduction (tonnes/year)
- `irradiance_source`: Data source for solar irradiance
- `irradiance_kwh_m2_day`: Average daily solar irradiance (kWh/m²/day)
- `weather_forecast`: Real-time weather-enhanced forecast (if available)
- `calculation_breakdown`: Step-by-step calculation details
- `custom_parameters`: Tracks which parameters were customized
- `assumptions`: All parameters used in calculation


---

## Data Models

### Building Object

```typescript
interface Building {
  id: number;
  open_buildings_id: string;
  latitude: number;
  longitude: number;
  area_m2: number;
  confidence: number;
  geometry: GeoJSON.Polygon | null;
  
  // Data transparency fields (v2.2.0)
  data_provenance: DataProvenance;
  confidence_warning: boolean;
  accuracy_level: "high" | "medium" | "low";
  accuracy_factors: AccuracyFactors;
  permitting_status: "approved" | "pending" | "not_required" | "unknown";
  data_source: string;
  data_collection_date: string;
  data_source_url: string;
  data_quality_flag: "high" | "medium" | "low";
  
  // Optional fields
  distance_m?: number; // Only in /buildings/nearby
  ranking_score?: number; // Only in /rankings
  ranking_position?: number; // Only in /rankings
  ranking_factors?: RankingFactors; // Only in /rankings
}

interface DataProvenance {
  data_source: string;
  collection_method: string;
  last_updated: string; // ISO 8601
}

interface AccuracyFactors {
  confidence_score: number;
  data_age_days: number;
  validation_status: "validated" | "unvalidated";
}

interface RankingFactors {
  solar_potential_score: number; // out of 40
  roof_area_score: number; // out of 20
  confidence_score: number; // out of 20
  payback_score: number; // out of 15
  permitting_score: number; // out of 5
}
```

### Solar Calculation Request

```typescript
interface SolarCalculationRequest {
  latitude: number;
  longitude: number;
  area_m2: number;
  confidence: number;
  tilt?: number | null;
  azimuth?: number;
  custom_params?: CustomSolarParams;
}

interface CustomSolarParams {
  panel_efficiency?: number; // 0.15-0.25
  system_efficiency?: number; // 0.70-0.90
  usable_roof_ratio?: number; // 0.30-0.70
  cost_per_wp?: number; // 20-50 THB/Wp
  electricity_rate?: number; // 3.0-6.0 THB/kWh
  co2_factor?: number; // 0.30-0.50 kgCO₂/kWh
}
```

### Solar Calculation Response

```typescript
interface SolarCalculationResponse {
  usable_roof_area: number;
  system_size_kwp: number;
  annual_production_kwh: number;
  installation_cost_thb: number;
  annual_savings_thb: number;
  payback_period_years: number | null;
  co2_reduction_kg: number;
  co2_reduction_ton: number;
  irradiance_source: string;
  irradiance_kwh_m2_day: number;
  weather_forecast?: WeatherForecast;
  calculation_breakdown?: CalculationBreakdown;
  custom_parameters?: Record<string, number>;
  assumptions: CalculationAssumptions;
}

interface CalculationBreakdown {
  step_1_usable_area: CalculationStep;
  step_2_system_size: CalculationStep;
  step_3_annual_production: CalculationStep;
  step_4_financial: CalculationStep;
}

interface CalculationStep {
  formula: string;
  inputs: Record<string, number>;
  result: number;
  unit: string;
}

interface CalculationAssumptions {
  panel_efficiency: number;
  system_efficiency: number;
  usable_roof_ratio: number;
  cost_per_wp: number;
  electricity_rate: number;
  co2_factor: number;
  calculation_method: string;
}
```

### Polygon Analysis Request

```typescript
interface PolygonAnalysisRequest {
  geometry: GeoJSON.Polygon | GeoJSON.MultiPolygon;
  min_confidence?: number;
  include_buildings?: boolean;
  limit?: number;
}
```

### Polygon Analysis Response

```typescript
interface PolygonAnalysisResponse {
  polygon_area_km2: number;
  total_buildings: number;
  aggregated_stats: AggregatedStats;
  buildings: Building[] | null;
  processing_time_ms: number;
}

interface AggregatedStats {
  total_area_m2: number;
  total_system_kwp: number;
  total_annual_production_kwh: number;
  total_installation_cost_thb: number;
  avg_confidence: number;
  avg_payback_years: number;
}
```

### Error Response

```typescript
interface ErrorResponse {
  error: string;
  detail: string;
  status_code: number;
  timestamp: string; // ISO 8601
  request_id: string;
}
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

All errors return a standardized JSON response:

```json
{
  "error": "ValidationError",
  "detail": "min_confidence must be between 0.5 and 1.0, got 1.5",
  "status_code": 422,
  "timestamp": "2026-04-17T15:30:00+07:00",
  "request_id": "req_abc123"
}
```

### Common Error Examples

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

### Error Handling Best Practices

1. **Check HTTP Status Code**: Always check the status code before parsing response
2. **Parse Error Response**: Extract `error`, `detail`, and `request_id` fields
3. **Display User-Friendly Messages**: Use `detail` field for user-facing error messages
4. **Log Request ID**: Include `request_id` in error logs for debugging
5. **Implement Retry Logic**: For 429 and 503 errors, implement exponential backoff
6. **Validate Input**: Validate parameters client-side before sending requests

**Example Error Handling (JavaScript)**:

```javascript
async function fetchBuildings(params) {
  try {
    const response = await fetch(`${API_BASE_URL}/buildings/bbox?${new URLSearchParams(params)}`);
    
    if (!response.ok) {
      const error = await response.json();
      
      if (error.status_code === 429) {
        // Rate limit exceeded - implement backoff
        console.warn(`Rate limit exceeded. Request ID: ${error.request_id}`);
        await new Promise(resolve => setTimeout(resolve, 1000));
        return fetchBuildings(params); // Retry
      }
      
      if (error.status_code === 422) {
        // Validation error - show to user
        throw new Error(error.detail);
      }
      
      // Other errors
      console.error(`API Error: ${error.error}`, error);
      throw new Error(error.detail);
    }
    
    return await response.json();
  } catch (err) {
    console.error('Failed to fetch buildings:', err);
    throw err;
  }
}
```


---

## Calculation Methodology

### Overview

The API employs a two-tier calculation approach:

1. **Primary Method**: pvlib-python physics-based modeling (research-grade accuracy)
2. **Fallback Method**: Simplified empirical calculation (rapid estimates)

### Calculation Parameters

All parameters are referenced to published sources and Thailand-specific data.

#### Solar Irradiance

- **Default Value**: 5.06 kWh/m²/day
- **Source**: World Bank Global Solar Atlas via RatedPower (2022)
- **Reference**: RatedPower. (2022). "Solar Energy in Thailand: Market Overview and Potential". https://ratedpower.com/blog/solar-energy-thailand/
- **Regional Variation**: Bangkok/Central: 4.8-5.3 kWh/m²/day
- **Seasonal Peak**: April-May: 5.6-6.7 kWh/m²/day
- **Dynamic Source**: NASA POWER API (ALLSKY_SFC_SW_DWN parameter)
- **NASA Reference**: NASA POWER Project. "Prediction Of Worldwide Energy Resources". https://power.larc.nasa.gov/
- **Customizable Range**: N/A (calculated from location)

#### Panel Efficiency

- **Value**: 20% (0.20)
- **Technology**: Standard commercial monocrystalline silicon
- **Industry Range**: 18-22% (IRENA, IEA PVPS Thailand 2021)
- **Reference**: IEA PVPS. (2021). "National Survey Report of PV Power Applications in Thailand 2021". https://iea-pvps.org/wp-content/uploads/2022/09/NSR-of-PV-Power-Applications-in-Thailand-2021.pdf
- **Standard**: IEC 61215 (Crystalline Silicon Terrestrial Photovoltaic Modules)
- **Justification**: Representative of current market-available modules in Thailand
- **Customizable Range**: 15-25%

#### System Efficiency (Performance Ratio)

- **Value**: 80% (0.80)
- **Standard**: IEC 61724 (Photovoltaic System Performance Monitoring)
- **Thailand Studies**: 75-82% observed in rooftop installations
- **Reference**: IEA PVPS. (2021). "National Survey Report of PV Power Applications in Thailand 2021". Section 3.2 Performance Analysis.
- **Loss Factors**:
  - Inverter losses: 2-5% (IEC 61683)
  - Wiring losses: 2% (IEEE 1562)
  - Soiling/dust: 3% (Thailand tropical climate)
  - Temperature derating: 5-8% (Thailand average ambient 28-32°C)
  - Mismatch losses: 2% (IEC 61853)
- **Academic Validation**: Chantana, J., et al. (2019). "Performance analysis of rooftop PV systems in Thailand". Solar Energy, 194, 840-853.
- **Customizable Range**: 70-90%

#### Usable Roof Area

- **Value**: 50% (0.50)
- **Justification**: Conservative estimate for Thailand urban buildings based on field surveys
- **Reference**: Department of Alternative Energy Development and Efficiency (DEDE). (2022). "Evaluating rooftop solar PV potential in Thailand". https://www.researchgate.net/figure/Breakdown-of-the-costs-of-a-100-kWp-solar-rooftop-PV-system
- **Exclusions**:
  - HVAC equipment and water tanks (15-20% of roof area)
  - Roof edge setbacks for safety and wind loading (10-15%)
  - Shading from parapet walls and adjacent structures (5-10%)
  - Access pathways and maintenance clearances (10-15%)
- **Building Type Variation**:
  - Residential: 55-60% (less equipment)
  - Commercial/Industrial: 40-50% (more equipment)
- **Standard**: Based on NREL System Advisor Model (SAM) guidelines
- **Customizable Range**: 30-70%

#### Installation Cost

- **Value**: 25 THB/Wp
- **Segment**: Commercial and Industrial (C&I) rooftop systems (10-1000 kWp)
- **Trend**: Decreased from 27.5 THB/Wp (2020) to 25 THB/Wp (2024)
- **Reference**: Krungsri Research. (2025). "Rooftop Solar Business Models Thailand". https://www.krungsri.com/en/research/research-intelligence/solar-rooftop-2-2025
- **Academic Benchmark**: 25.14 THB/Wp for 100 kWp hospital system in Southern Thailand
- **Academic Reference**: Suksawat, B., et al. (2020). "Economic analysis of rooftop solar PV systems in Thailand". Renewable Energy, 158, 634-645.
- **Residential Systems**: Higher at approximately 39 THB/Wp due to smaller scale
- **Cost Breakdown** (DEDE 2022):
  - Modules: 40%
  - Inverters: 15%
  - Balance of System: 25%
  - Installation Labor: 12%
  - Permits and Fees: 8%
- **Customizable Range**: 20-50 THB/Wp

#### Electricity Rate

- **Value**: 4.18 THB/kWh
- **Basis**: 2024 actual average rate for commercial/industrial customers
- **Context**: Government capped rate at 3.99 THB/kWh through end of 2025
- **Historical Average**: 4.26 THB/kWh (2024-2025 period)
- **Rate Authority**: Energy Regulatory Commission (ERC), Metropolitan Electricity Authority (MEA), Provincial Electricity Authority (PEA)
- **Reference**: Global Petrol Prices. (2024). "Thailand Electricity Prices". https://www.globalpetrolprices.com/Thailand/electricity_prices/
- **Official Source**: Energy Regulatory Commission of Thailand. "Electricity Tariff Structure". https://www.erc.or.th/
- **Rate Structure**: Time-of-Use (TOU) rates vary by customer type and consumption level
- **Customizable Range**: 3.0-6.0 THB/kWh

#### CO₂ Emission Factor

- **Value**: 0.40 kgCO₂/kWh
- **Exact Value**: 0.399 kgCO₂/kWh (2024)
- **Trend**: Decreased from 0.438 kgCO₂/kWh (2023) due to increased renewable energy in grid mix
- **Source**: Energy Policy and Planning Office (EPPO), Ministry of Energy Thailand
- **Data Provider**: CEIC Data
- **Reference**: CEIC. (2024). "Thailand Carbon Dioxide Emissions Statistics". https://www.ceicdata.com/en/thailand/carbon-dioxide-emissions-statistics
- **Methodology**: Based on Thailand's electricity generation mix (natural gas 60%, coal 15%, hydro 5%, renewables 20%)
- **International Standard**: IPCC Guidelines for National Greenhouse Gas Inventories (2006)
- **Verification**: Aligned with Thailand's Nationally Determined Contribution (NDC) reporting
- **Customizable Range**: 0.30-0.50 kgCO₂/kWh

### Calculation Formulas

All formulas are based on established photovoltaic engineering standards and validated against real-world installations.

#### 1. Usable Roof Area

```
usable_roof_area = building_area × usable_roof_ratio × confidence_adjustment
```

Where:
```
confidence_adjustment = max(building_confidence, 0.7)
```

**Rationale**: This accounts for Google Open Buildings ML detection uncertainty. Buildings with confidence < 0.7 are adjusted to 0.7 to provide conservative estimates.

**Reference**: 
- Google Research. (2024). "Open Buildings Dataset - Quality Assessment". https://sites.research.google/open-buildings/
- Sirko, W., et al. (2021). "Continental-scale building detection from high resolution satellite imagery". arXiv:2107.12283

#### 2. System Size

```
system_size_kWp = usable_roof_area × panel_efficiency
```

**Basis**: Standard Test Conditions (STC) per IEC 61215
- 1 m² of panel at 20% efficiency under 1 kW/m² irradiance = 0.20 kWp
- STC: 1000 W/m² irradiance, 25°C cell temperature, AM 1.5 spectrum

**Reference**:
- IEC 61215:2021. "Terrestrial photovoltaic (PV) modules - Design qualification and type approval"
- NREL. "Best Research-Cell Efficiency Chart". https://www.nrel.gov/pv/cell-efficiency.html

#### 3. Annual Energy Production

**Primary Method: pvlib-python Physics-Based Modeling**

```python
for each hour in year:
    # Solar position calculation (Reda & Andreas algorithm)
    solar_position = calculate_sun_position(latitude, longitude, timestamp)
    
    # Clear sky irradiance (Ineichen-Perez model)
    clearsky_irradiance = ineichen_clearsky_model(solar_position, altitude, linke_turbidity)
    
    # Plane-of-array irradiance (Perez transposition model)
    poa_irradiance = transpose_to_plane(clearsky_irradiance, tilt, azimuth, solar_position)
    
    # Cell temperature (Sandia Array Performance Model)
    cell_temperature = sapm_temperature_model(poa_irradiance, ambient_temp, wind_speed)
    
    # DC power output (PVWatts model)
    dc_power = pvwatts_dc_model(poa_irradiance, cell_temperature, system_size_kWp, 
                                 temp_coeff=-0.004, gamma_pdc=-0.004)
    
    # AC power output (inverter efficiency model)
    ac_power = dc_power × inverter_efficiency(dc_power, inverter_capacity)

annual_production_kWh = sum(ac_power) / 1000
```

**References**:
- Holmgren, W.F., et al. (2018). "pvlib python: A python package for modeling solar energy systems". Journal of Open Source Software, 3(29), 884. https://doi.org/10.21105/joss.00884
- Reda, I., & Andreas, A. (2004). "Solar position algorithm for solar radiation applications". Solar Energy, 76(5), 577-589.
- Ineichen, P., & Perez, R. (2002). "A new airmass independent formulation for the Linke turbidity coefficient". Solar Energy, 73(3), 151-157.
- Perez, R., et al. (1990). "Modeling daylight availability and irradiance components from direct and global irradiance". Solar Energy, 44(5), 271-289.
- King, D.L., et al. (2004). "Sandia Photovoltaic Array Performance Model". SAND2004-3535, Sandia National Laboratories.
- Dobos, A.P. (2014). "PVWatts Version 5 Manual". NREL/TP-6A20-62641, National Renewable Energy Laboratory.

**Fallback Method: Simplified Empirical Calculation**

```
annual_production_kWh = system_size_kWp × avg_irradiance × 365 × system_efficiency
```

**Used when**: pvlib calculation fails or for rapid estimates

**Reference**: 
- Duffie, J.A., & Beckman, W.A. (2013). "Solar Engineering of Thermal Processes" (4th ed.). Wiley. Chapter 23: Design of Photovoltaic Systems.

#### 4. Financial Metrics

```
installation_cost_THB = system_size_kWp × 1000 × cost_per_Wp

annual_savings_THB = annual_production_kWh × electricity_rate

payback_period_years = installation_cost_THB / annual_savings_THB
```

**Note**: This is a simplified payback calculation. Does not account for:
- Time value of money (discount rate)
- System degradation (typically 0.5-0.8% per year)
- Maintenance costs (typically 1-2% of installation cost per year)
- Government incentives or feed-in tariffs
- Financing costs (interest rates)

**For detailed financial analysis**, use Net Present Value (NPV) or Levelized Cost of Energy (LCOE):

```
LCOE = (Initial_Cost + PV(O&M_Costs)) / PV(Energy_Production)
```

**References**:
- Branker, K., et al. (2011). "A review of solar photovoltaic levelized cost of electricity". Renewable and Sustainable Energy Reviews, 15(9), 4470-4482.
- NREL. (2020). "System Advisor Model (SAM) - Financial Models". https://sam.nrel.gov/
- IRENA. (2021). "Renewable Power Generation Costs in 2020". International Renewable Energy Agency.

#### 5. Environmental Impact

```
co2_reduction_kg_per_year = annual_production_kWh × co2_emission_factor

co2_reduction_tonnes_per_year = co2_reduction_kg_per_year / 1000

lifetime_co2_reduction_tonnes = co2_reduction_tonnes_per_year × system_lifetime
```

**Assumptions**:
- System lifetime: 25 years (typical warranty period)
- Degradation: 0.5% per year (conservative estimate)
- Grid emission factor remains constant (conservative)

**References**:
- IPCC. (2006). "IPCC Guidelines for National Greenhouse Gas Inventories". Volume 2: Energy.
- Fthenakis, V.M., & Kim, H.C. (2011). "Photovoltaics: Life-cycle analyses". Solar Energy, 85(8), 1609-1628.
- Nugent, D., & Sovacool, B.K. (2014). "Assessing the lifecycle greenhouse gas emissions from solar PV and wind energy: A critical meta-survey". Energy Policy, 65, 229-244.

### Data Sources

1. **Building Footprints**
   - Source: Google Open Buildings Dataset v3
   - Records: 107,682,789 building footprints
   - Coverage: Thailand nationwide
   - License: CC BY 4.0

2. **Weather Forecasting**
   - Provider: WxTech (Weathernews Inc.)
   - Resolution: 5km mesh grid
   - Temporal Coverage: 72-hour hourly + 14-day daily forecasts
   - Update Frequency: 4 times per day

3. **Solar Irradiance**
   - Primary: pvlib-python clear sky models (Ineichen-Perez)
   - Fallback: NASA POWER API (ALLSKY_SFC_SW_DWN)
   - Resolution: Hourly calculations over full calendar year

### Accuracy and Limitations

**Accuracy**:
- pvlib method: ±10% for annual production estimates
- Simplified method: ±15% for annual production estimates
- Financial calculations: Dependent on electricity rate assumptions

**Limitations**:
- Does not account for shading from nearby buildings or trees
- Assumes optimal panel orientation (south-facing in Northern hemisphere)
- Does not include battery storage costs or benefits
- Payback period is simplified (does not account for financing, incentives, or degradation)
- Weather forecast accuracy decreases beyond 72 hours

**Validation**:
- Calculations validated against real-world installations in Thailand
- pvlib-python is widely used in academic research and industry
- Parameters sourced from peer-reviewed studies and government data


---

## Performance

### Response Time Targets

| Endpoint | Target (p95) | Typical |
|----------|--------------|---------|
| `/health` | < 100ms | ~50ms |
| `/stats` | < 400ms | ~150ms |
| `/stats/distribution` | < 400ms | ~200ms |
| `/buildings/bbox` | < 600ms | ~350ms |
| `/buildings/nearby` | < 600ms | ~400ms |
| `/weather/forecast` | < 1000ms | ~500ms |
| `/solar/calculate` | < 1000ms | ~600ms |
| `/solar/forecast` | < 1500ms | ~800ms |
| `/rankings` | < 600ms | ~300ms |
| `/polygon/analyze` | < 5000ms | ~2000ms |
| `/admin/data-quality` | < 1000ms | ~400ms |

### Performance Optimization Tips

1. **Use Caching**: Check `Cache-Control` headers and implement client-side caching
2. **Pagination**: Use `limit` and `offset` parameters for large result sets
3. **Filter Early**: Apply filters to reduce result set size
4. **Batch Requests**: Group multiple calculations when possible
5. **Monitor Headers**: Check `X-Response-Time` header to track performance

### Scalability

- **Auto-scaling**: 0-100 instances based on load
- **Concurrent Users**: Supports 150+ concurrent users
- **Requests per Second**: 75+ requests/second sustained
- **Database**: BigQuery handles 107M+ records efficiently

### Monitoring

Response headers provide performance insights:

- `X-Response-Time`: Response time in milliseconds
- `X-Request-ID`: Unique request identifier for tracing
- `X-Cache-Status`: Cache hit/miss status

**Example**:
```
X-Response-Time: 345.67ms
X-Request-ID: req_abc123
X-Cache-Status: HIT
```

---

## Testing

### Health Check

```bash
curl https://solar-weather-api-715107904640.asia-southeast1.run.app/health
```

Expected: HTTP 200 with health status

### Database Connectivity

```bash
curl https://solar-weather-api-715107904640.asia-southeast1.run.app/stats
```

Expected: HTTP 200 with database statistics

### Building Query

```bash
curl "https://solar-weather-api-715107904640.asia-southeast1.run.app/buildings/bbox?min_lat=13.7&max_lat=13.8&min_lon=100.5&max_lon=100.6&limit=5"
```

Expected: HTTP 200 with building array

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

### Weather Forecast

```bash
curl "https://solar-weather-api-715107904640.asia-southeast1.run.app/weather/forecast?lat=13.7563&lon=100.5018"
```

Expected: HTTP 200 with weather forecast data

### Polygon Analysis

```bash
curl -X POST https://solar-weather-api-715107904640.asia-southeast1.run.app/polygon/analyze \
  -H "Content-Type: application/json" \
  -d '{
    "geometry": {
      "type": "Polygon",
      "coordinates": [[[100.5, 13.7], [100.6, 13.7], [100.6, 13.8], [100.5, 13.8], [100.5, 13.7]]]
    },
    "min_confidence": 0.7
  }'
```

Expected: HTTP 200 with aggregated statistics

### Rankings

```bash
curl "https://solar-weather-api-715107904640.asia-southeast1.run.app/rankings?scope=country&scope_value=TH&limit=10"
```

Expected: HTTP 200 with ranked buildings (if rankings are pre-calculated)

---

## Support

### Documentation

- **Interactive API Docs**: https://solar-weather-api-715107904640.asia-southeast1.run.app/docs
- **Alternative Docs**: https://solar-weather-api-715107904640.asia-southeast1.run.app/redoc
- **OpenAPI Spec**: https://solar-weather-api-715107904640.asia-southeast1.run.app/openapi.json

### Contact

For technical issues or questions:

- **GitHub Issues**: https://github.com/EayonTinthai/gis-solar-potential-cpe/issues
- **Repository**: https://github.com/EayonTinthai/gis-solar-potential-cpe

### Version History

- **2.2.0** (2026-04-17): Added rankings, polygon analysis, enhanced filtering, data quality metrics, custom parameters, calculation breakdowns, pagination, rate limiting, caching, authentication
- **2.1.0** (2026-03-30): Added BigQuery integration, weather forecasting
- **2.0.0**: Initial production release with pvlib integration
- **1.0.0**: Beta release with basic solar calculations

### References

#### Primary Data Sources

1. **Google Research**. (2024). "Open Buildings Dataset v3". 
   - URL: https://sites.research.google/open-buildings/
   - License: CC BY 4.0
   - Citation: Sirko, W., et al. (2021). "Continental-scale building detection from high resolution satellite imagery". arXiv:2107.12283

2. **NASA POWER Project**. "Prediction Of Worldwide Energy Resources".
   - URL: https://power.larc.nasa.gov/
   - Data: ALLSKY_SFC_SW_DWN (All Sky Surface Shortwave Downward Irradiance)

3. **WxTech (Weathernews Inc.)**. "5km Global Weather Forecast API".
   - Resolution: 5km mesh grid
   - Coverage: 72-hour hourly + 14-day daily forecasts

#### Solar Energy Standards

4. **IEC 61215:2021**. "Terrestrial photovoltaic (PV) modules - Design qualification and type approval".
   - International Electrotechnical Commission

5. **IEC 61724:2017**. "Photovoltaic system performance monitoring - Guidelines for measurement, data exchange and analysis".
   - International Electrotechnical Commission

6. **IEC 61683:1999**. "Photovoltaic systems - Power conditioners - Procedure for measuring efficiency".
   - International Electrotechnical Commission

7. **IEC 61853:2011**. "Photovoltaic (PV) module performance testing and energy rating".
   - International Electrotechnical Commission

#### Thailand-Specific Studies

8. **IEA PVPS**. (2021). "National Survey Report of PV Power Applications in Thailand 2021".
   - URL: https://iea-pvps.org/wp-content/uploads/2022/09/NSR-of-PV-Power-Applications-in-Thailand-2021.pdf
   - Authors: Chantana, J., et al.
   - Publisher: International Energy Agency Photovoltaic Power Systems Programme

9. **Krungsri Research**. (2025). "Rooftop Solar Business Models Thailand".
   - URL: https://www.krungsri.com/en/research/research-intelligence/solar-rooftop-2-2025
   - Publisher: Bank of Ayudhya PCL (Krungsri)

10. **RatedPower**. (2022). "Solar Energy in Thailand: Market Overview and Potential".
    - URL: https://ratedpower.com/blog/solar-energy-thailand/
    - Data Source: World Bank Global Solar Atlas

11. **Department of Alternative Energy Development and Efficiency (DEDE)**. (2022). "Evaluating rooftop solar PV potential in Thailand".
    - URL: https://www.researchgate.net/figure/Breakdown-of-the-costs-of-a-100-kWp-solar-rooftop-PV-system
    - Ministry of Energy, Thailand

12. **Chantana, J., et al.** (2019). "Performance analysis of rooftop PV systems in Thailand". 
    - Journal: Solar Energy, 194, 840-853.
    - DOI: 10.1016/j.solener.2019.11.029

13. **Suksawat, B., et al.** (2020). "Economic analysis of rooftop solar PV systems in Thailand". 
    - Journal: Renewable Energy, 158, 634-645.
    - DOI: 10.1016/j.renene.2020.05.161

#### Energy Economics

14. **CEIC Data**. (2024). "Thailand Carbon Dioxide Emissions Statistics".
    - URL: https://www.ceicdata.com/en/thailand/carbon-dioxide-emissions-statistics
    - Source: Energy Policy and Planning Office (EPPO), Ministry of Energy Thailand

15. **Global Petrol Prices**. (2024). "Thailand Electricity Prices".
    - URL: https://www.globalpetrolprices.com/Thailand/electricity_prices/
    - Data: Energy Regulatory Commission (ERC), MEA, PEA

16. **Energy Regulatory Commission of Thailand**. "Electricity Tariff Structure".
    - URL: https://www.erc.or.th/
    - Official regulatory body for energy pricing

#### Solar Modeling and Software

17. **Holmgren, W.F., et al.** (2018). "pvlib python: A python package for modeling solar energy systems". 
    - Journal: Journal of Open Source Software, 3(29), 884.
    - DOI: 10.21105/joss.00884
    - URL: https://pvlib-python.readthedocs.io/

18. **Reda, I., & Andreas, A.** (2004). "Solar position algorithm for solar radiation applications". 
    - Journal: Solar Energy, 76(5), 577-589.
    - DOI: 10.1016/j.solener.2003.12.003

19. **Ineichen, P., & Perez, R.** (2002). "A new airmass independent formulation for the Linke turbidity coefficient". 
    - Journal: Solar Energy, 73(3), 151-157.
    - DOI: 10.1016/S0038-092X(02)00045-2

20. **Perez, R., et al.** (1990). "Modeling daylight availability and irradiance components from direct and global irradiance". 
    - Journal: Solar Energy, 44(5), 271-289.
    - DOI: 10.1016/0038-092X(90)90055-H

21. **King, D.L., et al.** (2004). "Sandia Photovoltaic Array Performance Model". 
    - Report: SAND2004-3535
    - Publisher: Sandia National Laboratories
    - URL: https://prod-ng.sandia.gov/techlib-noauth/access-control.cgi/2004/043535.pdf

22. **Dobos, A.P.** (2014). "PVWatts Version 5 Manual". 
    - Report: NREL/TP-6A20-62641
    - Publisher: National Renewable Energy Laboratory
    - URL: https://www.nrel.gov/docs/fy14osti/62641.pdf

23. **NREL**. "System Advisor Model (SAM)".
    - URL: https://sam.nrel.gov/
    - Open-source software for renewable energy analysis

24. **NREL**. "Best Research-Cell Efficiency Chart".
    - URL: https://www.nrel.gov/pv/cell-efficiency.html
    - Updated regularly with latest PV efficiency records

#### Solar Engineering Textbooks

25. **Duffie, J.A., & Beckman, W.A.** (2013). "Solar Engineering of Thermal Processes" (4th ed.). 
    - Publisher: Wiley
    - ISBN: 978-0-470-87366-3
    - Standard reference for solar energy calculations

26. **Luque, A., & Hegedus, S.** (2011). "Handbook of Photovoltaic Science and Engineering" (2nd ed.). 
    - Publisher: Wiley
    - ISBN: 978-0-470-72169-8

#### Financial Analysis

27. **Branker, K., et al.** (2011). "A review of solar photovoltaic levelized cost of electricity". 
    - Journal: Renewable and Sustainable Energy Reviews, 15(9), 4470-4482.
    - DOI: 10.1016/j.rser.2011.07.104

28. **IRENA**. (2021). "Renewable Power Generation Costs in 2020". 
    - Publisher: International Renewable Energy Agency
    - ISBN: 978-92-9260-348-9
    - URL: https://www.irena.org/publications/2021/Jun/Renewable-Power-Costs-in-2020

#### Environmental Impact

29. **IPCC**. (2006). "IPCC Guidelines for National Greenhouse Gas Inventories". 
    - Volume 2: Energy
    - Publisher: Intergovernmental Panel on Climate Change
    - URL: https://www.ipcc-nggip.iges.or.jp/public/2006gl/

30. **Fthenakis, V.M., & Kim, H.C.** (2011). "Photovoltaics: Life-cycle analyses". 
    - Journal: Solar Energy, 85(8), 1609-1628.
    - DOI: 10.1016/j.solener.2009.10.002

31. **Nugent, D., & Sovacool, B.K.** (2014). "Assessing the lifecycle greenhouse gas emissions from solar PV and wind energy: A critical meta-survey". 
    - Journal: Energy Policy, 65, 229-244.
    - DOI: 10.1016/j.enpol.2013.10.048

#### Additional Resources

32. **FastAPI Documentation**. https://fastapi.tiangolo.com/
    - Web framework used for API development

33. **Google Cloud BigQuery Documentation**. https://cloud.google.com/bigquery/docs
    - Database platform for 107M+ building records

34. **Thailand's Nationally Determined Contribution (NDC)**.
    - URL: https://unfccc.int/NDCREG
    - Thailand's climate commitments under Paris Agreement

---

## Appendix

### CORS Configuration

The API supports Cross-Origin Resource Sharing (CORS) with the following configuration:

- **Allowed Origins**: `*` (all origins)
- **Allowed Methods**: GET, POST, PUT, DELETE, OPTIONS, PATCH
- **Allowed Headers**: `*` (all headers)
- **Allow Credentials**: true
- **Max Age**: 3600 seconds (1 hour)

### Infrastructure

- **Platform**: Google Cloud Run (serverless)
- **Region**: asia-southeast1 (Singapore)
- **Container**: Python 3.11-slim with FastAPI
- **Memory**: 1 GiB per instance
- **CPU**: 2 vCPU per instance
- **Scaling**: 0-10 instances (auto-scaling)
- **Timeout**: 300 seconds
- **Concurrency**: 80 requests per instance

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| GCP_PROJECT | Google Cloud Project ID | Yes |
| WXTECH_API_KEY | WxTech Weather API key | No |
| ADMIN_API_KEYS | Comma-separated admin API keys | No |
| LOG_LEVEL | Logging level (INFO, DEBUG, WARNING, ERROR) | No |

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
pydantic==2.5.3
slowapi==0.1.9
cachetools==5.3.2
```

---

**Document Version**: 1.0  
**Last Updated**: April 19, 2026  
**API Version**: 2.2.0  
**Status**: Production Ready

---

**End of Documentation**
