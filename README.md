# Cloud Data Pipeline & BigQuery Analytics

ETL pipeline on Google Cloud Platform that combines Wisconsin school data with public geospatial boundaries to enable county-level analytics — built with Dataform, BigQuery GIS, and GCS.

## Tech Stack

| Layer | Tools |
|---|---|
| Cloud | GCP — BigQuery, GCS, Dataform, Cloud VM |
| ETL | Dataform (SQLX), BigQuery `LOAD DATA` |
|  Geospatial | BigQuery GIS (`ST_GEOGPOINT`, `ST_WITHIN`, `ST_DISTANCE`) |
| File I/O | PyArrow (Parquet → GCS) |
| Language | Python, SQL |

## Pipeline
```
Parquet → GCS → Dataform → BigQuery Tables → Analytics
                    ↓
         Public geo_us_boundaries dataset
```

Three materialized tables built in sequence:

- **`wi_counties`** — Wisconsin county boundaries from BigQuery public dataset (FIPS 55)
- **`schools`** — Raw school data loaded from GCS into BigQuery
- **`wi_county_schools`** — Geospatial join: assigns each school to a county via `ST_GEOGPOINT` + `ST_WITHIN`

## What It Does

- Joins 2,500+ schools across 72 counties using spatial containment
- Computes nearest-neighbor distances with `ST_DISTANCE` + `MIN_BY`
- Supports county-level breakdowns by school type (public/private, grade level)
- Dataform handles dependency resolution and execution order automatically

## Project Structure
```
├── src/
│   ├── p8.ipynb                  # Pipeline management + analysis
│   └── definitions/
│       ├── wi_counties.sqlx      # County boundaries
│       ├── schools.sqlx          # Raw data load
│       └── wi_county_schools.sqlx # Geospatial join
├── wi-schools-raw.parquet
└── dataset/                      # Source CSVs
```

## Setup

**Infrastructure needed:**
- GCP VM (e2-medium, Ubuntu 24.04)
- GCS bucket (US multi-region)
- BigQuery dataset (US region)
- Dataform repository + dev workspace
- Service account with BigQuery + GCS + Dataform permissions
```bash
pip install jupyterlab google-cloud-bigquery google-cloud-bigquery-storage \
    google-cloud-dataform google-cloud-storage pyarrow pandas bigquery-magics db-dtypes pandas-gbq
```

Auth via application default credentials (`gcloud auth application-default login`).
