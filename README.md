# Azure Data Engineering Platform for Esports Analytics

An end-to-end Azure data platform designed to transform raw League of Legends data into structured datasets, dashboards, and analytical insights for esports coaching.

## Project Overview

Developed as a final-year engineering project for Gamefy Academy, this platform addresses the need for centralized player data and flexible, question-driven analysis.

It automates data ingestion from the Riot Games API and follows an **ELT architecture** to progressively transform raw data into analytics-ready datasets for Business Intelligence and exploratory Machine Learning.

## Problem Statement

Existing analytics tools provide useful individual player statistics but offer limited flexibility for custom analyses across groups of players, matches, and team compositions.

The objective was to build a data platform that manages the complete data lifecycle, from raw data ingestion to actionable analytical insights.

## Architecture

The platform follows a Medallion Architecture based on the ELT approach:

**Riot Games API → Azure Data Factory → Azure Databricks → ADLS Gen2 (Bronze → Silver → Gold) → Power BI & Machine Learning**

Azure Data Factory orchestrates the pipeline, while Databricks handles data ingestion and transformations. Azure Monitor and Log Analytics support operational monitoring.

<!-- Add architecture diagram here -->

## Technology Stack

| Area | Technologies |
|---|---|
| Cloud | Microsoft Azure |
| Orchestration | Azure Data Factory |
| Data Processing | Azure Databricks, Apache Spark, PySpark |
| Storage | Azure Data Lake Storage Gen2 |
| Storage Format | Delta Lake, Parquet, JSON |
| Programming | Python, SQL |
| Business Intelligence | Power BI |
| Machine Learning | Scikit-learn |
| Monitoring & Security | Azure Monitor, Log Analytics, Key Vault |
| Version Control | Git, GitHub |

## ELT Pipeline & Medallion Architecture

The platform progressively organizes data into three layers:

- **Bronze:** Stores raw API responses as received, preserving the original data as a source of truth.
- **Silver:** Cleans, standardizes, and structures raw data into reliable analytical tables.
- **Gold:** Produces curated and pre-aggregated datasets for specific analytical consumers, with separate Power BI and Machine Learning branches.

## Incremental Loading & Data Quality

To avoid rebuilding historical data during every execution, the pipeline uses incremental loading based on a watermark derived from previously committed Silver data.

Key implementation features:

- Incremental processing and partition pruning.
- Delta Lake MERGE operations for safe reruns and duplicate prevention.
- Cross-player match deduplication.
- Handling of player renames and identity changes.
- Data quality checks and failure classification.

## Pipeline Optimization

The original implementation generated approximately 1,200 Delta operations for a run involving 200 tracked players.

By batching reads and writes and performing deduplication in memory, the number of operations was reduced to approximately 205.

**Result: approximately 83% fewer Delta operations.**

<!-- Add optimization comparison chart here -->

## Monitoring & Reliability

The platform incorporates several mechanisms to improve operational reliability:

- Scheduled orchestration through Azure Data Factory.
- Retry policies for transient failures.
- Azure Key Vault for secret management.
- Azure Monitor and Log Analytics for pipeline monitoring.
- Failure detection and automated email alerts.
- Error handling to distinguish individual player failures from systemic pipeline failures.

## Business Intelligence & Machine Learning

Gold-layer datasets support Power BI dashboards for exploring player performance, champion trends, item statistics, and behavioral indicators.

The platform also supports exploratory machine-learning use cases:

- Draft analysis.
- Match outcome prediction.
- Champion performance forecasting.
- Player playstyle clustering.

The models were developed for analytical exploration and evaluation; centralized production deployment was outside the project scope.

## Results & Key Learnings

The project provided hands-on experience in:

- Designing an end-to-end Azure data platform.
- Implementing ELT pipelines and incremental processing.
- Applying Medallion Architecture and Delta Lake.
- Distributed data processing with PySpark.
- Improving pipeline efficiency and reliability.
- Delivering analytical datasets for BI and machine learning.

**Project focus:** Azure Data Engineering, Cloud Data Platforms, Analytics, and Applied Machine Learning.

---

*This repository documents the architecture and engineering decisions of the project. It does not contain proprietary source code or raw datasets.*
