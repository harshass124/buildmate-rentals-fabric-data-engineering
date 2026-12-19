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
- Identified
