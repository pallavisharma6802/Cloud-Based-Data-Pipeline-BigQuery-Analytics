# Cloud-Based Data Pipeline & BigQuery Analytics

## Overview

This project implements a scalable data pipeline using Google Cloud Platform services to analyze Wisconsin school data with integrated geospatial operations. The pipeline automates ETL processes, combining public geographic datasets with institutional data to enable analytics on school distributions across counties.

## Tech Stack

- **Google Cloud Platform**: Cloud infrastructure and services
- **Google Cloud Storage (GCS)**: Object storage for data files
- **BigQuery**: Data warehousing and SQL analytics
- **Dataform**: Data pipeline orchestration and transformation
- **PyArrow**: File I/O operations for Parquet format
- **SQL**: Query language for data manipulation and geospatial joins
- **Python**: Notebook-based development and automation
- **Jupyter**: Interactive development environment

## Architecture

The pipeline follows a three-stage architecture:

1. **Data Ingestion**: Raw school data (Parquet format) uploaded to GCS bucket
2. **Data Transformation**: Dataform pipelines execute ETL workflows in BigQuery
3. **Analytics Layer**: SQL queries against materialized tables for insights

### Data Flow

```
Raw Data (Parquet) → GCS Bucket → Dataform Pipeline → BigQuery Tables → Analytics Queries
                                          ↓
                                  Public Geospatial Data
```

## Key Features

- Automated ETL pipeline using Dataform for reproducible data transformations
- Integration of public geospatial boundary data from BigQuery public datasets
- Geospatial joins using `ST_GEOGPOINT` and `ST_WITHIN` functions
- Scalable query execution with BigQuery compute engine
- Notebook-based development for exploratory analysis and pipeline management

## Project Structure

```
.
├── dataset/
│   ├── WI_Private_Schools.csv
│   ├── WI_Public_Schools.csv
│   └── wi-schools-raw.csv
├── src/
│   ├── p8.ipynb
│   └── definitions/
│       ├── schools.sqlx
│       ├── wi_counties.sqlx
│       └── wi_county_schools.sqlx
├── wi-schools-raw.parquet
├── requirements.txt
├── LICENSE
└── README.md
```

## Pipeline Components

### 1. wi_counties.sqlx

Materializes Wisconsin county boundaries from the public `geo_us_boundaries.counties` dataset. Filters counties by FIPS code 55 (Wisconsin).

### 2. schools.sqlx

Loads raw school data from GCS bucket into BigQuery using `LOAD DATA` operation. Configured as an operational query with output.

### 3. wi_county_schools.sqlx

Performs geospatial join between schools and counties. Creates geographic point objects from latitude/longitude coordinates and determines county membership using spatial containment logic. Outputs enriched table with all school attributes plus location geometry and county name.

## Analytics Capabilities

The pipeline enables analysis across multiple dimensions:

- County-level school distribution and density
- Public vs. private school segmentation
- Geospatial proximity calculations between institutions
- School type classification (elementary, middle, high school)
- Distance-based nearest neighbor queries

## Setup Requirements

### Python Dependencies

```
jupyterlab
google-cloud-bigquery
google-cloud-bigquery-storage
bigquery-magics
pyarrow
google-cloud-dataform
google-cloud-storage
pandas
db-dtypes
pandas-gbq
```

### Cloud Infrastructure

- Google Cloud VM (e2-medium, Ubuntu 24.04 LTS)
- GCS bucket with multi-region US location
- BigQuery dataset in US region
- Dataform repository with development workspace
- Service account with appropriate IAM permissions

## Implementation Notes

- Dataform workflows use declarative SQL (SQLX format) for pipeline definitions
- Geospatial operations leverage BigQuery GIS functions
- Query optimization through proper table materialization strategies
- Programmatic pipeline management via Dataform client API
- Authentication handled through application default credentials

## Performance

The pipeline processes the complete Wisconsin schools dataset efficiently within BigQuery's free tier constraints. Query execution times are optimized through proper indexing and materialized table structures.

## Technical Highlights

- Implemented geospatial joins across 72 counties and 2,500+ schools
- Automated dependency resolution in Dataform compilation
- Distance calculations using spherical geometry (ST_DISTANCE)
- Aggregate functions with spatial predicates (MIN_BY with ST_DISTANCE)
- Programmatic file operations using PyArrow GCS filesystem

## Use Cases

This pipeline architecture is applicable to:

- Educational resource planning and optimization
- Geographic accessibility analysis
- Institutional distribution studies
- Spatial demographic research
- Public policy data-driven decision support

## License

This project was developed as an academic assignment for a distributed systems and big data analytics course.
