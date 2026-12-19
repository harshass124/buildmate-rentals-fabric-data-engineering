# BuildMate Rentals – End-to-End Data Engineering Project

An end-to-end data engineering project built using **Microsoft Fabric, PySpark, Delta Lake, Spark SQL and Power BI DirectLake**.

This project demonstrates how raw rental business data from multiple source systems can be ingested, cleaned, transformed and modelled into an analytics-ready solution using the Medallion Architecture.

---

## Project Overview

BuildMate Rentals is a rental equipment business operating across six depots. The business needs a reliable data pipeline to understand rental operations, depot utilisation, billing revenue and currently rented-out equipment.

The objective of this project is to build a batch data engineering pipeline that transforms raw operational data into structured Gold-layer tables and makes them available for business reporting through Power BI.

## Technology Stack

- **Microsoft Fabric** – Data engineering and analytics platform
- **PySpark** – Data ingestion and transformation
- **Delta Lake** – Storage and transactional data management
- **Spark SQL** – Business analysis and reporting queries
- **Power BI DirectLake** – Data visualisation and reporting
- **GitHub** – Version control and project documentation

## Architecture – Medallion Architecture

The project follows a three-layer Medallion Architecture.

### 1. Bronze Layer – Raw Data Ingestion

Ingested raw data from four source systems:

- Customer master
- Rental transaction files
- Billing exports
- Depot lookup

Key activities:
- Ingested raw CSV files using PySpark.
- Preserved original source columns.
- Added ingestion metadata (`ingested_at`, `sourcefile`).
- Handled multiple rental files using wildcard ingestion.
- Identified and validated duplicate June 10 rental files using `exceptAll()`.

### 2. Silver Layer – Data Cleaning and Transformation

Applied data-quality checks and standardisation to prepare reliable datasets.

Key activities:
- Removed duplicate customer and rental records.
- Selected the latest customer records using window functions.
- Standardised customer and rental categories.
- Handled multiple date formats.
- Converted billing amounts into decimal values.
- Identified invalid rental records and moved them into quarantine.
- Retained ongoing rentals with NULL check-in timestamps using null-safe filtering.
- Identified billing records that could not be matched to rentals.

### 3. Gold Layer – Business-Ready Data Model

Created analytics-ready tables for reporting.

| Gold table | Purpose |
|---|---|
| `gold_dim_customer` | Customer information and tenure |
| `gold_dim_depot` | Depot information |
| `gold_dim_date` | Reporting calendar |
| `gold_fact_rental` | Rental transactions and operational metrics |
| `gold_fact_billing` | Billing and revenue information |

Additional transformations:
- Calculated customer tenure and tenure bands.
- Created rental duration and returned-status indicators.
- Calculated asset days within the June reporting window.
- Applied Delta Lake OPTIMIZE and ZORDER operations.

## Data Quality and Validation

| Dataset | Bronze records | Silver records |
|---|---:|---:|
| Customers | 602 | 600 |
| Rentals | 976 | 942 |
| Billing | 787 | 779 |
| Depots | 6 | 6 |

Additional validation results:

- 3 invalid rental records quarantined.
- 8 unmatched billing records identified.
- 175 ongoing rentals retained.
- 30-day reporting calendar generated.
- Duplicate rental files validated using `exceptAll()`.
- Rental duration remains NULL for ongoing rentals because their final return date is not yet available.

## Spark SQL Business Analysis

Performed business analysis using Spark SQL on the Gold-layer tables.

The analysis covered:

1. Average rental duration by asset type.
2. Depot utilisation based on asset days used and fleet size.
3. Revenue by payer type.
4. Revenue and revenue per rental by depot.
5. Rental type distribution.
6. Currently-out rentals by depot.

### Key Business Insights

- Total billing revenue: approximately ₹4.68 crore.
- Total billing records: 779.
- Highest revenue depot: Hadapsar Depot (approximately ₹1.08 crore).
- Highest revenue per rental: Talegaon Depot (₹90,920).
- Total ongoing rentals: 175.
- Chakan Depot has the highest number of currently-out rentals (45).

## Power BI Dashboard

Built a Power BI report using the Gold-layer tables through DirectLake.

The report includes:

- Revenue by depot.
- Depot utilisation.
- Currently-out rental count.

### Dashboard Preview

![Power BI Dashboard](powerbi/report_overview.png)

*Add your Power BI report screenshot to the `powerbi` folder using the filename `report_overview.png`.*

## Project Structure

```text
buildmate-rentals-fabric-data-engineering/
│
├── README.md
│
├── notebooks/
│   ├── 01_Bronze_Ingestion.ipynb
│   ├── 02_Silver_Cleaning.ipynb
│   ├── 03_Gold_Model.ipynb
│   └── 04_Spark_SQL_Analysis.ipynb
│
├── powerbi/
│   ├── report_overview.png
│   └── screenshots/
│
├── documentation/
│   ├── architecture.md
│   ├── data_quality.md
│   ├── business_insights.md
│   └── shared_capacity_discipline.md
│
└── .gitignore
```

## Performance Optimisation

- Used Delta Lake OPTIMIZE to improve data organisation.
- Applied ZORDER on frequently queried columns.
- Avoided unnecessary partitioning for relatively small datasets.
- Used appropriate data types and transformations in the Gold layer.

## Shared-Capacity Discipline

Microsoft Fabric shared capacity supports multiple workloads, including Spark notebooks, pipelines, Lakehouse operations and Power BI reports. Heavy transformations and repeated optimisation jobs can affect workspace performance. Capacity consumption, throttling and workload duration should be monitored, and resource-intensive jobs should be scheduled during lower-usage periods.

## Learning Outcomes

Through this project, I gained practical experience in:

- Building a Medallion Architecture pipeline.
- Working with PySpark DataFrames and window functions.
- Handling duplicates and inconsistent source data.
- Implementing data-quality checks and quarantine logic.
- Working with Delta Lake tables.
- Creating fact and dimension tables.
- Writing Spark SQL analytical queries.
- Connecting Gold-layer data to Power BI using DirectLake.

---

**Project:** BuildMate Rentals – Data Engineering Pipeline  
**Platform:** Microsoft Fabric  
**Architecture:** Medallion Architecture (Bronze, Silver, Gold)
