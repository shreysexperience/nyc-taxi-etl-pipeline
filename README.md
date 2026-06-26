# NYC Taxi ETL Pipeline

An end-to-end data engineering pipeline that ingests, cleans, and aggregates 2.96M+ real-world NYC taxi trip records using a **medallion (bronze → silver → gold) architecture** built on **PySpark** and **Delta Lake**, with **automated CI validation** via GitHub Actions.

## Overview

This project demonstrates a production-style ETL pipeline pattern commonly used in modern data platforms (Databricks, Azure Synapse, Snowflake). It ingests raw public trip data, applies validation and cleaning rules, and produces business-ready aggregated tables suitable for dashboards and analytics.

**Dataset:** [NYC TLC Yellow Taxi Trip Records](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) — January 2024, ~2.96 million trip records.

## Architecture

```
┌─────────────────┐     ┌──────────────────┐     ┌───────────────────┐     ┌──────────────────────┐
│   Public Data    │────▶│   Bronze Layer    │────▶│   Silver Layer     │────▶│     Gold Layer        │
│  (NYC TLC API)   │     │  Raw Parquet      │     │  Cleaned, Validated │     │  Aggregated, Business- │
│                   │     │  ingestion        │     │  Delta Table        │     │  Ready Delta Tables    │
└─────────────────┘     └──────────────────┘     └───────────────────┘     └──────────────────────┘
                                                                                  │
                                                                    ┌─────────────┼─────────────┐
                                                                    ▼                            ▼
                                                          taxi_daily_summary           taxi_zone_summary
                                                          (daily trip/revenue trends)   (revenue & demand by zone)
```

| Layer | Format | Purpose |
|---|---|---|
| **Bronze** | Parquet | Raw, unmodified ingested data |
| **Silver** | Delta Lake | Cleaned, validated, deduplicated trip-level records |
| **Gold** | Delta Lake | Pre-aggregated tables for reporting and analytics |

## Tech Stack

- **PySpark** — distributed data processing and transformation
- **Delta Lake** — ACID-compliant table storage with schema enforcement
- **Databricks (Free Edition / serverless compute)** — notebook environment and compute
- **GitHub Actions** — CI pipeline for automated validation on every push
- **Git** — version control, integrated directly with Databricks Git folders

## Pipeline Steps

### 1. Ingestion (Bronze)
Raw trip data is downloaded directly from the public NYC TLC data source and read into a Spark DataFrame as Parquet.

### 2. Cleaning & Validation (Silver)
The raw data is filtered and validated against a set of explicit business rules:

| Rule | Reasoning |
|---|---|
| Drop rows with null `passenger_count` | Cannot analyze ridership without this field |
| Drop rows with `trip_distance <= 0` | Physically impossible trip |
| Drop rows with `fare_amount <= 0` | Physically impossible/invalid charge |
| Drop rows where dropoff time precedes pickup time | Logically invalid trip record |
| Fill null `congestion_surcharge` / `Airport_fee` with `0.0` | Null here means "fee did not apply," not "unknown" — a deliberate distinction from the drop rules above |
| Derive `trip_duration_minutes` | Feature engineering using `unix_timestamp()` for safe timestamp arithmetic |

**Result:** 2,964,624 raw rows → 2,754,407 cleaned rows (a 7.1% reduction), all explainable rather than arbitrary.

### 3. Aggregation (Gold)
Two gold-layer tables are built from the cleaned silver data:

- **`taxi_daily_summary`** — daily trip counts, average trip distance/duration, total and average revenue
- **`taxi_zone_summary`** — total pickups, total revenue, and average trip distance grouped by pickup zone

## Data Quality Findings

Two real data quality issues were identified and documented during this pipeline build, rather than silently dropped or ignored:

1. **Corrupted timestamps:** A small number of records (visible in initial daily aggregates) carried pickup dates from 2002 and 2009 — clear sensor/meter clock errors unrelated to the actual trip date. These were filtered out of the reporting layer using an explicit date-range boundary (`2024-01-01` to `2024-01-31`) rather than masked.
2. **Missing optional fields:** ~140,162 records (4.7%) were missing `passenger_count` and `RatecodeID` simultaneously, suggesting a shared root cause (likely a specific vendor or meter type) rather than random missingness — worth flagging for upstream investigation in a real production setting.

## Key Insight

Zone-level aggregation revealed that **pickup zone 132 (JFK Airport)** generated the highest total revenue ($11.16M) of any zone in the dataset, despite having a similar trip count to other top zones — driven by a significantly higher average trip distance (15.94 miles vs. 1.7–2.96 miles elsewhere). This highlights how airport trips disproportionately drive revenue relative to trip volume, a pattern relevant to fleet allocation decisions.

## CI/CD

A GitHub Actions workflow (`.github/workflows/ci.yml`) runs automatically on every push to `main`:
- Validates notebook/file integrity
- Lints Python code with `pyflakes`

This ensures basic code quality and structural validity are checked before changes are considered complete.

## Project Structure

```
nyc-taxi-etl-pipeline/
├── README.md
├── nyc_taxi_etl_pipeline    (Databricks notebook — ingestion, cleaning, aggregation)
└── .github/
    └── workflows/
        └── ci.yml           (CI validation workflow)
```

## How to Run

1. Clone this repository into a Databricks workspace as a **Git folder** (Repos), or import the notebook directly
2. Open the notebook on **serverless compute** (no manual cluster configuration required)
3. Run all cells sequentially — the notebook handles download, cleaning, and table creation end-to-end
4. Query the resulting tables via SQL:
   ```sql
   SELECT * FROM workspace.default.taxi_daily_summary ORDER BY pickup_date;
   SELECT * FROM workspace.default.taxi_zone_summary ORDER BY total_revenue DESC;
   ```

## Future Improvements

- Add a Spark-based test suite to CI (currently limited to syntax/lint checks; running actual PySpark transformations in CI requires a Spark-enabled runner)
- Extend ingestion to multiple months with parameterized, scheduled runs
- Add data quality monitoring with automated alerting on null-rate thresholds
- Port the pipeline pattern to a cloud-native equivalent (e.g., Azure Data Factory + Azure Databricks + Synapse) for a full cloud-managed orchestration layer

## Author

**Shreyansh Bagane**
[LinkedIn](https://www.linkedin.com/in/shreyb717) | [GitHub](https://github.com/shreysexperience)
