# Azure Data Engineering Platform for Esports Analytics

A cloud-based data platform built on Microsoft Azure to collect, process, and analyze League of Legends match data, supporting performance analysis and coaching decisions.

## 1. Project Overview

This project consists of an end-to-end cloud data platform developed for Gamefy Academy, a Tunisian esports organization.

The platform transforms raw Riot Games match data into structured analytical datasets through an automated ELT pipeline. It combines Azure data engineering services, business intelligence, and exploratory machine learning to support player, champion, item, and team-performance analysis.

**Main objectives:**
- Automate the collection and processing of League of Legends match data.
- Build a scalable data architecture using the Medallion pattern.
- Provide coaches with flexible, question-driven analytics.
- Explore machine learning applications using curated datasets.

## 2. Problem Statement

Existing League of Legends analytics platforms provide useful predefined statistics, but offer limited flexibility for organization-specific analysis.

Coaches need to investigate performance patterns, compare players, evaluate champion pools, and answer questions adapted to their own teams and strategies.

The project addresses this gap by building a dedicated data platform that centralizes match data and transforms it into reusable datasets for analytics.

## 3. Architecture

The platform combines Azure Data Factory, Azure Databricks, Azure Data Lake Storage Gen2, and Delta Lake.

Riot Games API data is collected and processed through Bronze, Silver, and Gold layers. The Gold layer provides separate outputs for Power BI dashboards and machine learning experiments.

![System Architecture](images/architecture/archi.drawio.png)

### Technology Stack

| Category | Technologies |
|---|---|
| Cloud | Microsoft Azure |
| Orchestration | Azure Data Factory |
| Data Processing | Azure Databricks, PySpark |
| Storage | Azure Data Lake Storage Gen2 |
| Data Format | Delta Lake, JSON, Parquet |
| Programming | Python, SQL |
| Business Intelligence | Power BI |
| Machine Learning | Scikit-learn |
| Security | Azure Key Vault |
| Monitoring | Azure Monitor, Log Analytics |
| Version Control | Git, GitHub |

## 4. ELT Pipeline & Medallion Architecture

The platform follows an **ELT (Extract, Load, Transform)** approach. Raw API responses are first preserved in the Bronze layer before being progressively transformed.

![Medallion Architecture](images/architecture/medallion-arch.png)

### Bronze Layer — Raw Data

- Collects match, player, and ranked information through the Riot Games API.
- Preserves raw API responses as received.
- Stores source data in ADLS Gen2 using Delta tables.
- Provides a durable source of truth for downstream processing.

### Silver Layer — Cleaned & Structured Data

- Parses and structures nested JSON data.
- Standardizes fields and data types.
- Handles inconsistencies and identified edge cases.
- Uses stable player identifiers (PUUID) to maintain player identity across name changes.

### Gold Layer — Analytics & Machine Learning

The Gold layer is divided into two branches:

**Gold PBI**
- Pre-aggregated analytical tables.
- Player statistics and rankings.
- Champion performance metrics.
- Item and item-champion analysis.

**Gold ML**
- Feature-engineered datasets for machine learning.
- Match-level features for draft prediction.
- Participant-level features for win prediction.
- Champion-role-patch features for performance forecasting.
- Behavioral features for player clustering.



### Incremental Processing

The pipeline uses a watermark based on the latest ingested data in Silver to identify records requiring processing.

This avoids repeatedly processing historical data and allows Silver to resume from the last successfully committed checkpoint.

![Incremental Processing ](images/architecture/watermark.drawio.png)

## 5. Azure Implementation

The platform uses Azure services to orchestrate, execute, store, secure, and monitor the data pipeline.

### Azure Data Factory

Azure Data Factory orchestrates the pipeline and triggers Databricks notebooks through a scheduled workflow.

![Azure Data Factory Pipeline](images/azure/adf-success.png)

### Azure Databricks

Databricks executes the PySpark transformations and manages the processing of data across the Medallion layers.



### Azure Data Lake Storage Gen2

ADLS Gen2 stores the Bronze, Silver, and Gold datasets, providing the storage foundation for the platform.

![ADLS Gen2 Storage](images/azure/storage.png)

### Security & Monitoring

- **Azure Key Vault:** Stores the Riot Games API key and storage credentials, accessed through Databricks secret scopes.
- **Azure Monitor & Log Analytics:** Monitors pipeline execution and supports failure detection and email alerts.

![Azure Key Vault](images/azure/key-vault.png)

![Pipeline Failure Alert](images/azure/adf-failed.png)

## 6. Optimization Results

An important engineering challenge was reducing the number of Delta operations during Bronze ingestion.

The initial implementation generated a high number of operations because data was written and updated repeatedly for individual players.

The optimization introduced:
- Batched Delta reads and writes.
- In-memory processing of player data.
- Cross-player match deduplication before writing.

### Results

| Metric | Before | After |
|---|---:|---:|
| Delta operations per run | ~1,200 | ~205 |
| Reduction | | **~83%** |

The comparison was measured for 200 tracked players.

A representative steady-state ingestion run with 240 tracked players and 10 new matches per player completed in approximately 1 hour and 5 minutes. The remaining runtime was largely constrained by Riot Games API rate limits.

![Delta Operations Optimization](images/optimizations/Impact_of_Ingestion_Optimization_chart.png)

![Ingestion Runtime](images/optimizations/Runtime_ingestion_infographic.png)

## 7. BI & Analytics

The Gold PBI datasets are consumed through Power BI dashboards designed around practical coaching questions.

The dashboard contains six pages:

- **Player Profile:** Role-specific statistics, recent-game trends, and patch comparisons.
- **Player Champion Pool:** Champion performance and win-rate analysis.
- **Champion Analysis:** Champion performance across patches and roles.
- **Item Analysis:** Item performance and purchase-related metrics.
- **Player Rankings:** Comparative player performance.
- **Additional analytical views:** Further breakdowns of player and match performance.



![Power BI Players Rankings](images/dashboards/player-ranking.png)

![Power BI Player Profile](images/dashboards/player-profile.png)

![Power BI Player Champion Pool](images/dashboards/Champion-Pool.png)

![Power BI Player Tilt Report](images/dashboards/mental-report.png)

![Power BI Champions Meta](images/dashboards/champion-meta.png)

![Power BI Items Meta](images/dashboards/item-meta.png)






## 8. Machine Learning

The project also explores machine learning applications using the Gold ML datasets.

Four experiments were developed:

| Experiment | Objective | Approach |
|---|---|---|
| Draft Prediction | Predict match outcomes from draft-related features | Binary classification |
| Win Prediction | Explore win/loss prediction using participant statistics | Binary classification |
| Champion Performance Forecasting | Forecast champion win rates in upcoming patches | Regression |
| Player Playstyle Clustering | Identify behavioral patterns across player roles | Unsupervised learning |

These experiments were exploratory. Their results and limitations were evaluated, including predictive performance close to chance in some tasks, data leakage concerns, sparse samples, and weak cluster separation.

![Machine Learning Results Clustering](images/ml/clustering/clusters.png)
![Machine Learning Results Support Cluster](images/ml/clustering/supp.png)

![Win Prediction Shap Per Role ](images/ml/shap-win/each-role.png)

## 9. Yuumi Case Study

The Yuumi case study demonstrates how the platform can be used to investigate a specific coaching question.

It compares performance indicators across players and role-level groups, examining metrics such as:
- Teammate combat output.
- Gold and damage.
- Vision and objective participation.
- Turret takedowns and dragon kills.
- Role-specific performance differences.

The analysis provides descriptive comparisons that can support coaching discussions. The observed differences do not establish causal relationships.

![Yuumi Case Study](images/yuumi-study/radar.png)

![Yuumi Case Study](images/yuumi-study/cs-gold.png)

![Yuumi Case Study](images/yuumi-study/vision.png)

![Yuumi Case Study](images/yuumi-study/summary.png)

## Conclusion

This project demonstrates the design and implementation of an Azure-based data engineering platform, from raw API ingestion to curated analytical datasets and business intelligence delivery.

It combines cloud data engineering, ELT pipeline development, data modeling, optimization, monitoring, Power BI, and exploratory machine learning in a practical esports analytics use case.

---

**Project Documentation**

This repository presents the architecture, technical decisions, implementation evidence, and analytical outputs of the project. It does not contain proprietary source code, credentials, or raw datasets.

*Screenshots and organization-related material should only be published where permission has been obtained.*
