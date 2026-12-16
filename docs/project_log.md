# Project Log – NHS GPAD Analytics Platform

---

## 2026-01-12 – Lakehouse Foundation (Bronze Setup)

### Environment Setup
- Created Microsoft Fabric Lakehouse with schemas enabled
- Built within existing workspace due to tenant-level restrictions (no workspace creation permissions)
- Confirmed OneLake-backed storage structure
- Documented that Lakehouse schemas are implicit and created upon first table write

### Bronze File Structure
- Created Bronze folder structure in Lakehouse Files:
  - `Files/bronze/appointments`
  - `Files/bronze/reference`
- Established separation between raw ingestion and transformed tables
- Design principle confirmed: Bronze = raw fidelity, Silver = typed and validated, Gold = dimensional model

---

## 2026-01-13 – Bronze Layer Ingestion

### Synthetic EMIS-style Dataset (Early Development)
- Generated synthetic EMIS-style appointment CSV to simulate operational primary care extract
- Used to validate pipeline logic before switching to real GPAD public data

### Delta Compatibility
- Identified Delta Lake restriction: column names cannot contain spaces or special characters
- Applied minimal mechanical column standardisation at Bronze ingestion
- Preserved original business semantics throughout
- Deferred logical standardisation to Silver layer

### Bronze Validation
- Confirmed all Bronze columns stored as STRING (raw layer principle)
- Validated row counts match source CSV
- Confirmed ingestion reproducibility

### Reference Data Ingestion
- Attempted Dataflow Gen2 ingestion — blocked by tenant licensing and OneDrive/SharePoint identity restrictions
- Implemented Spark notebook ingestion instead with Power Query-equivalent deterministic shaping
- Loaded output to `bronze.practice_reference_raw`

### Platform Observations
- Spark-created tables not immediately visible in SQL endpoint due to metadata propagation delay
- Validated table existence via Spark `SHOW TABLES` and Lakehouse UI
- Documented Spark vs SQL surface behaviour differences in Fabric tenant

---

## 2026-01-23 – Silver Layer Implementation

### Silver Schema
- Created explicit `silver` schema
- Formalised separation from Bronze layer

### Appointments Transformation
- Cast `age` to INT
- Parsed `appointment_date` to DATE
- Standardised gender values using `when/otherwise` conditional logic
- Enforced null filtering rules
- Standardised appointment statuses for analytical consistency

### Reference Transformation
- Applied deduplication within `gp_code` and `publication_month`
- Enforced null constraints on join keys
- Confirmed Silver tables join correctly

### Validation
- Null checks and value constraint validation passed
- Confirmed SQL endpoint visibility after propagation delay

---

## 2026-02-08 – Silver Hardening

- Confirmed Silver tables are dimension-ready and join-safe
- Standardised column naming conventions across layers
- Cleaned transformation notebooks
- Re-validated joins and constraints

---

## 2026-02-15 – Week 3: Gold Layer Engineering & Incremental Pipeline

### Objective
Transition from transformation notebooks to a production-style incremental Lakehouse architecture using dimensional modelling and controlled state management.

### Gold Star Schema
- Designed dimensional model:
  - `gold.dim_practice`
  - `gold.dim_date`
  - `gold.fact_appointments_monthly`
- Introduced surrogate keys: `practice_key`, `date_key`
- Partitioned fact table by `date_key` for performance optimisation
- Registered Delta tables in Lakehouse catalog
- Confirmed partition metadata via `DESCRIBE DETAIL`

### Infrastructure vs Operational Separation
- Created two distinct notebook types:
  - **Initialisation notebook** (`00_gold_model_initialisation`) — schema creation, initial fact build, metadata table creation, watermark seed. Run once per environment.
  - **Operational notebook** (`gold_incremental_pipeline`) — watermark read, sliding window filter, aggregation, MERGE, conditional watermark update. Run repeatedly.

### Incremental Processing
- Replaced full overwrite logic with Delta MERGE upsert pattern
- Implemented `gold.pipeline_metadata` control table for watermark state
- Added 7-day sliding window to handle late-arriving data
- Verified idempotent pipeline behaviour — re-running produces no duplicates

### Data Quality Safeguards
Added defensive checks prior to MERGE:
- Referential integrity: assert no null surrogate keys
- Business rule: status counts must sum to total appointments
- Logical constraint: prevent zero or negative appointment totals
- State protection: watermark only advances if valid data was processed

### Engineering Improvements
- Removed duplicate aggregation logic
- Structured notebook cells with clear stage headings
- Confirmed Delta partitioning and catalog registration
- Separated setup logic from operational execution logic

### Outcome
Gold layer functions as a production-style incremental pipeline with controlled state management, partitioned Delta tables, MERGE-based upserts, sliding window reprocessing, and defensive validation.

---

## 2026-02-20 – Switch to Public GPAD Data

- Replaced synthetic data with real NHS GPAD public data from NHS Digital
- Redesigned Bronze ingestion to handle ZIP-based publication structure
- Implemented multi-file handling for publications split across multiple regional CSVs (e.g. October 2025)
- Added publication discovery notebook (00) scraping NHS Digital series page
- Built `00c_gpad_monthly_orchestrator` as production entry point
- Orchestrator compares `metadata.gpad_practice_publication_index` against `metadata.gpad_publication_control`
- Runs Bronze per publication month, then Silver and Gold once across all new months
- Records Bronze, Silver and Gold completion timestamps per month in control table

---

## 2026-03-01 – Production Pipeline First Full Run

- Full pipeline executed end to end against real GPAD data for all months from April 2024 onwards
- Backfill runner (00b) used to process historical publications
- All Bronze, Silver and Gold layers populated successfully
- Model health summary (05) and cross-layer validation (99) confirmed clean run

### Key Platform Constraints Encountered
- Dataflow Gen2 blocked in NHS tenant — Spark used throughout instead
- Workspace creation restricted — all assets built within existing workspace
- Metadata propagation delay between Spark writes and SQL endpoint visibility
- Multi-account GitHub authentication friction resolved via credential cache clearing

---

## 2026-03-20 – Portfolio Preparation and Documentation

- Notebooks reviewed, outputs cleared and header comments added
- Architecture diagrams produced covering full pipeline flow and Gold star schema
- README drafted covering project overview, data source, pipeline, design decisions, technology stack and quality assurance
- Project log and data quality rules documents finalised
- All artefacts committed and pushed to GitHub

---

## 2026-05-18 – March 2026 Publication Processed

- Returned to project after break. NHS Digital published March 2026 GPAD data on 30 April 2026
- 00a updated publication index with new ZIP URL
- 00c orchestrator detected new month and processed automatically through Bronze, Silver and Gold
- Pipeline recording captured showing incremental run processing March 2026 as the newest publication month
- Validation confirmed zero null surrogate keys, zero orphan records, Silver and Gold appointment totals reconciled
- October 2025 multi-file publication confirmed ingested across correct number of distinct ZIP members
- GitHub repository updated with final artefacts and recordings

---

## Architecture Notes

### Why dim_practice is month-aware
Practices change PCN membership, supplier and other attributes over time. Joining on both `gp_code` and `publication_month` ensures historically accurate attribute assignment.

### Why Silver overwrites and Gold merges
Silver is a deterministic full rebuild — any change to cleaning logic applies automatically across all history. Gold uses incremental MERGE because rebuilding the full analytical model on every run would be unnecessarily expensive at scale.

### Why the three-month rolling window exists
NHS Digital occasionally revises figures for previous months. The rolling window ensures corrections are picked up without reprocessing the entire history.

### Why missing practice keys are assigned -1
Approximately 1,395 rows reference Y-codes and closed practices not present in the mapping file. Assigning `practice_key = -1` preserves all appointment activity rather than silently dropping rows.
