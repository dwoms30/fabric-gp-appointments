# NHS GPAD Analytics Platform

An end-to-end data engineering platform built on **Microsoft Fabric** that ingests, transforms and models public NHS GP appointment data, surfacing practice-level variation and outlier detection through a **Power BI dashboard**.

---

## Contents

- [Project Overview](#project-overview)
- [Data Source](#data-source)
- [Architecture](#architecture)
- [Pipeline](#pipeline)
- [Gold Star Schema](#gold-star-schema)
- [Dashboard](#dashboard)
- [Key Design Decisions](#key-design-decisions)
- [Technology Stack](#technology-stack)
- [Quality Assurance](#quality-assurance)
- [Repository Structure](#repository-structure)

---

## Project Overview

This project demonstrates a production-style **medallion lakehouse architecture** (Bronze → Silver → Gold) built entirely within Microsoft Fabric. It automates the discovery, ingestion, transformation and modelling of monthly NHS GPAD publications, producing an analytics-ready dimensional model that powers a Power BI outlier and variation report across GP practices in England. It processes publications from April 2024 onwards and grows automatically as new months are released.

**Key engineering capabilities demonstrated:**

- Automated publication discovery and incremental orchestration
- Append-only Bronze ingestion with file-level idempotency control
- Full Silver rebuild from Bronze on every run
- Incremental Delta MERGE with watermark-driven state management
- Month-aware slowly changing dimension handling
- Cross-layer data quality validation
- Star schema dimensional modelling with surrogate keys

---

## Data Source

**NHS GPAD (GP Appointments Data)** is a monthly statistical publication produced by [NHS England](https://digital.nhs.uk/data-and-information/publications/statistical/appointments-in-general-practice). It reports appointment activity at GP practice level across England, covering appointment counts broken down by healthcare professional type, appointment mode, national category, booking lead time and attendance status.

Publications are released monthly, approximately four to six weeks after the reference period, as ZIP files containing practice-level Crosstab CSVs and a Mapping CSV with practice reference attributes. Some months — notably October 2025 — are split across multiple regional CSV files within a single ZIP.

The data is **publicly available** and contains no patient-identifiable information. All records are aggregated at practice level before publication.

---

## Architecture

![Pipeline Architecture](architecture/architecture_diagram.svg)

The platform follows a **medallion lakehouse architecture** across three layers stored in OneLake as managed Delta tables:

| Layer | Purpose |
|---|---|
| **Bronze** | Raw append-only ingestion from NHS Digital ZIPs, preserving source fidelity |
| **Silver** | Typed, validated, deduplicated analytical layer rebuilt fully on each run |
| **Gold** | Incrementally maintained dimensional star schema serving Power BI |

A metadata layer governs orchestration across three control tables:

- `metadata.gpad_practice_publication_index` — tracks available NHS publications
- `metadata.gpad_bronze_processed_files` — file-level idempotency for Bronze ingestion
- `metadata.gpad_publication_control` — pipeline-level state tracking per publication month

---

## Pipeline

The pipeline is orchestrated by **00c** which compares the publication index against the control table to identify unprocessed months, runs Bronze ingestion for each new month, then runs Silver and Gold once across all newly ingested months.

| Notebook | Layer | Purpose |
|---|---|---|
| `00_gpad_discover_practice_level_publications` | Discovery | Scrapes NHS Digital to build publication index |
| `00a_update_publication_index` | Discovery | Updates index with new publication URLs |
| `00b_gpad_backfill_runner` | Discovery | One-off historical backfill (Apr 2024 onwards) |
| `00c_gpad_monthly_orchestrator` | Orchestration | Production entry point — detects and processes new months |
| `01_bronze_gpad_practice_ingest` | Bronze | Downloads ZIP, extracts and appends Crosstab CSVs |
| `01b_bronze_gpad_practice_mapping_ingest` | Bronze | Extracts Mapping CSV, derives publication month |
| `02_silver_gpad_practice_transform` | Silver | Standardises, types and deduplicates appointment fact |
| `02b_silver_gpad_practice_mapping_transform` | Silver | Deduplicates mapping within practice and month |
| `03_gold_dim_practice_build` | Gold | Builds month-aware dim_practice with surrogate keys |
| `03a_gold_dim_date_build` | Gold | Builds dim_date calendar and NHS financial year dimension |
| `04a_gold_fact_appointments_monthly_init` | Gold | One-time full build of partitioned fact table |
| `04b_gold_fact_appointments_monthly_incremental` | Gold | Rolling 3-month watermark MERGE into fact table |
| `05_gold_model_health_summary` | Observability | Appends pipeline health row with row counts and coverage |
| `99_gpad_model_validation` | Validation | Cross-layer referential integrity and grain checks |

**Quality check notebooks** (`01c_bronze_gpad_quality_checks`, `02c_silver_gpad_quality_checks`, `04c_gold_gpad_quality_checks`) sit alongside their respective layers and can be run independently to inspect Bronze, Silver and Gold health.

---

## Gold Star Schema

![Gold Star Schema](architecture/data_model.svg)

The Gold layer implements a **star schema** with surrogate keys and a partitioned fact table:

- **`gold.fact_appointments_monthly`** — grain: practice × publication month, partitioned by `date_key`, maintained via incremental Delta MERGE
- **`gold.dim_practice`** — month-aware dimension capturing practice attributes at the point of each publication
- **`gold.dim_date`** — calendar and NHS financial year dimension

### Metric Definitions

| Metric | Derived From | Column |
|---|---|---|
| Same-day rate | Appointments booked and attended on the same day | `time_between_book_and_appt` |
| DNA rate | Did not attend appointment status | `appt_status` |
| General consultation rate | General consultation routine and acute categories | `national_category` |
| Face to face rate | Face to face appointment mode | `appt_mode` |
| GP-led rate | GP as session holder | `hcp_type` |

---

## Dashboard

GP practices across England vary significantly in appointment activity, DNA rates and access patterns. This dashboard enables commissioners, PCN leads and practice managers to identify which practices are performing as statistical outliers relative to their peers, understand whether variation is systematic or driven by specific appointment types, and track whether access metrics are improving or deteriorating over time.

The dashboard is designed to support prioritisation decisions — both identifying which metrics show the most variation across the system and highlighting which practices appear as outliers across multiple measures simultaneously. It is intentionally not a performance management tool. Positive and negative outliers carry no value judgement; they simply indicate statistical deviation from the peer group. The dashboard is intended to be used alongside qualitative knowledge of the organisation, so that support and intervention can be targeted appropriately rather than driven by data alone.

Outlier detection uses **funnel plots** to account for differences in practice list size, distinguishing genuine signal from noise. **Run charts** provide time-series context to assess whether patterns are stable, improving or deteriorating over time.

A dashboard demo recording is available in the `screen_recordings_and_images/` folder: **`Dashboard DEMO.mp4`**

> The Power BI file (.pbix) exceeds GitHub's 100MB file size limit and is not included in this repository. The dashboard demo recording demonstrates the report in full.

### Pipeline recordings and evidence

The `screen_recordings_and_images/` folder also contains evidence of the pipeline running against a new publication month:

- Screenshots of the NHS Digital publication page taken before the run, showing March 2026 as the latest available data
- `Running 00a_update_publication_index.mov` shows the publication index detecting the new month
- `Running 00c orchestrator.mp4` shows the orchestrator processing the new month through Bronze, Silver and Gold
- `Running metadata.gpad_publication_control.mov` shows the control table recording the completed month
- `Running 05_gold_model_health_summary.mov` shows the model health summary after the run

---

## Key Design Decisions

**dim_practice is month-aware**
Practices change PCN membership, supplier and other attributes over time. Joining the fact table to dim_practice on both `gp_code` and `publication_month` ensures historically accurate attribute assignment rather than applying the latest known attributes to all historical records.

**Silver overwrites, Gold merges**
Silver is a deterministic full rebuild from Bronze on every run. This means any change to cleaning or transformation logic is automatically applied across all historical data. Gold uses incremental Delta MERGE because it is the analytical serving layer — rebuilding it fully on every run would be unnecessarily expensive at scale.

**Three-month rolling reprocessing window**
NHS Digital occasionally revises figures for previous months when a new publication is released. The Gold MERGE reprocesses the current month plus the two immediately preceding months on every run, ensuring corrections are picked up without reprocessing the entire history.

**Missing practice keys assigned -1**
Approximately 1,395 rows reference Y-codes and closed practices that do not appear in the mapping file. Rather than dropping these rows, they are assigned `practice_key = -1` with a corresponding UNKNOWN row in dim_practice, preserving all appointment activity in the fact table.

**Multi-file publication handling**
Some GPAD publications contain multiple Crosstab CSVs within a single ZIP (for example October 2025 split by region). The Bronze ingestion notebook iterates over all eligible files within each ZIP rather than assuming one CSV per publication, ensuring complete ingestion regardless of how NHS Digital structures the release.

**Idempotent pipeline design**
Every layer is safe to rerun. Bronze tracks processed files in a control table and skips already-ingested ZIPs. Silver overwrites deterministically. Gold uses MERGE which updates existing rows rather than appending duplicates. The watermark only advances after a successful run.

---

## Technology Stack

| Technology | Role |
|---|---|
| **Microsoft Fabric** | Unified lakehouse platform — compute, storage, orchestration and BI |
| **OneLake** | Single cloud storage layer backing all Delta tables |
| **Apache Spark / PySpark** | Distributed data processing across all transformation layers |
| **Delta Lake** | ACID-compliant table format enabling MERGE, time travel and schema enforcement |
| **Fabric Data Factory** | Pipeline orchestration and notebook chaining |
| **Power BI** | Dashboard and semantic model layer |
| **Python** | Notebook logic, NHS Digital HTTP ingestion, ZIP handling |
| **SQL** | Validation queries, control table management, Gold quality checks |
| **Git / GitHub** | Version control and portfolio hosting |

---

## Quality Assurance

The platform includes multiple layers of data quality control:

- **Bronze QC (01c)** — row counts, month coverage, duplication checks, appointment count range validation, multi-file publication verification
- **Silver QC (02c)** — month coverage, row counts per month, Bronze-to-Silver comparison to confirm no unexplained row loss
- **Gold QC (04c)** — null surrogate key checks, referential integrity against both dimensions, cross-layer appointment count reconciliation between Silver and Gold
- **Model health (05)** — appends a health summary row after every pipeline run recording row counts, month coverage and missing key counts across all layers
- **Cross-layer validation (99)** — end-to-end referential integrity, grain duplication and completeness checks across Bronze, Silver and Gold

---

## Repository Structure

```
fabric-gp-appointments/
│
├── README.md
│
├── notebooks/
│   ├── 00_gpad_discover_practice_level_publications.ipynb
│   ├── 00a_update_publication_index.ipynb
│   ├── 00b_gpad_backfill_runner.ipynb
│   ├── 00c_gpad_monthly_orchestrator.ipynb
│   ├── 01_bronze_gpad_practice_ingest.ipynb
│   ├── 01b_bronze_gpad_practice_mapping_ingest.ipynb
│   ├── 01c_bronze_gpad_quality_checks.ipynb
│   ├── 02_silver_gpad_practice_transform.ipynb
│   ├── 02b_silver_gpad_practice_mapping_transform.ipynb
│   ├── 02c_silver_gpad_quality_checks.ipynb
│   ├── 03_gold_dim_practice_build.ipynb
│   ├── 03a_gold_dim_date_build.ipynb
│   ├── 04a_gold_fact_appointments_monthly_init.ipynb
│   ├── 04b_gold_fact_appointments_monthly_incremental.ipynb
│   ├── 04c_gold_gpad_quality_checks.ipynb
│   ├── 05_gold_model_health_summary.ipynb
│   └── 99_gpad_model_validation.ipynb
│
├── architecture/
│   ├── architecture_diagram.svg
│   └── data_model.svg
│
├── screen_recordings_and_images/
│   ├── Dashboard DEMO.mp4
│   ├── Running 00a_update_publication_index.mov
│   ├── Running 00c orchestrator.mp4
│   ├── Running metadata.gpad_publication_control.mov
│   ├── Running 05_gold_model_health_summary.mov
│   ├── Pre_Pipeline_Run_NHS_Digital_GPAD_publication_picture_1.png
│   ├── Pre_Pipeline_Run_NHS_Digital_GPAD_publication_picture_2.png
│   └── Pre_Pipeline_Run_NHS_Digital_GPAD_publication_picture_3.png
│
└── docs/
    ├── project_log.md
    └── data_quality_rules.md
```

---

*Data source: [NHS England — Appointments in General Practice](https://digital.nhs.uk/data-and-information/publications/statistical/appointments-in-general-practice). Public dataset, no patient-identifiable information.*
