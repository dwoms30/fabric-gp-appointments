# Data Quality Rules – NHS GPAD Analytics Platform

This document defines what "good data" means at each layer of the medallion pipeline. Rules are implemented in the transformation notebooks and validated in the layer-specific quality check notebooks (01c, 02c, 04c) and the cross-layer validation notebook (99).

---

## Bronze Layer

### Principle
Bronze preserves source fidelity. No business logic is applied. The only transformations permitted are mechanical changes required for platform compatibility.

### Rules
- All columns stored as STRING — no casting at Bronze
- Column names standardised to snake_case for Delta Lake compatibility (spaces and special characters not permitted)
- Original business semantics preserved — renaming is mechanical, not interpretive
- Every ingested file recorded in `metadata.gpad_bronze_processed_files` for idempotency
- Empty files raise an exception — zero-row ingestion is not permitted
- Required columns must be present: `APPOINTMENT_MONTH_START_DATE`, `GP_CODE`, `COUNT_OF_APPOINTMENTS`

### Validation Checks (01c)
- Total row count and distinct month coverage confirm expected volume
- Row count per appointment month to identify missing or sparse months
- Duplication check on full business key — duplicates expected and handled downstream in Silver
- Appointment count range check — minimum should be positive, maximum should not be implausibly large
- Multi-file publication check — October 2025 and similar months verified across correct number of distinct ZIP members
- Processed files control table count confirms total files recorded matches files ingested

---

## Silver Layer

### Principle
Silver is a typed, validated, deduplicated analytical layer. It is a full deterministic rebuild from Bronze on every run. All business interpretation and constraint enforcement happens here.

### Appointments Rules (`silver.gpad_practice_appointments_clean`)
- `month_start_date` cast to DATE — nulls not permitted
- `gp_code` must not be null
- `appointment_count` cast to BIGINT — must be positive
- `hcp_type`, `appt_mode`, `national_category`, `appt_status`, `time_between_book_and_appt` stored as STRING
- Deduplicated on full business key: `gp_code`, `month_start_date`, `hcp_type`, `appt_mode`, `national_category`, `time_between_book_and_appt`, `appt_status`
- Records with null `gp_code` or null `month_start_date` are excluded

### Mapping Rules (`silver.gpad_practice_mapping_clean`)
- Deduplicated within `gp_code` and `publication_month` — preserves historical mapping across months
- `gp_code` and `publication_month` must not be null
- One row per practice per publication month after deduplication
- Silver may have equal to or fewer rows than Bronze due to deduplication — a significant unexplained drop warrants investigation

### Validation Checks (02c)
- Month coverage range and distinct month count confirm expected span
- Row count per month to identify missing or unexpectedly sparse months
- Bronze-to-Silver row count comparison per publication month — confirms no unexplained row loss during transformation

---

## Gold Layer

### Principle
Gold is an incrementally maintained dimensional star schema. It is the analytical serving layer for Power BI. Referential integrity must be enforced at all times.

### Fact Table Rules (`gold.fact_appointments_monthly`)
- Grain: one row per `gp_code` × `publication_month` × `hcp_type` × `appt_mode` × `national_category` × `time_between_book_and_appt` × `appt_status`
- `practice_key` must not be null — practices not found in dim_practice are assigned `practice_key = -1`
- `month_start_date_key` must not be null — all dates must resolve to a key in dim_date
- `appointment_count` must be a positive BIGINT
- Maintained via Delta MERGE — no duplicates permitted at grain level
- Partitioned by `date_key` for query performance
- Watermark in `metadata.gpad_publication_control` advances only after successful MERGE

### Dimension Rules
- `gold.dim_practice` — one row per `gp_code` per `publication_month`, surrogate key assigned via hash
- `gold.dim_date` — full calendar coverage spanning all publication months, no gaps permitted
- UNKNOWN practice row (`practice_key = -1`) must exist in dim_practice to catch unmatched fact rows

### Validation Checks (04c)
- Null surrogate key counts — both `practice_key` and `month_start_date_key` must be zero
- Orphan practice check — fact rows with no matching dim_practice record must be zero
- Orphan date check — fact rows with no matching dim_date record must be zero
- Cross-layer appointment count reconciliation — Gold `SUM(appointment_count)` must equal Silver `SUM(CAST(appointment_count AS INT))`

---

## Cross-Layer Validation (99)

Notebook 99 runs end-to-end checks across all three layers:

- Bronze completeness — confirms expected months and row volumes present
- Silver integrity — confirms typing, deduplication and null rules applied correctly
- Gold referential integrity — confirms all foreign keys resolve correctly
- Grain duplication — confirms no duplicate rows at fact grain
- Appointment count reconciliation — confirms Silver and Gold totals agree

---

## Fail-Fast Principle

The pipeline is designed to fail loudly rather than silently propagate bad data. Quality checks are embedded before MERGE operations so that:

- Invalid data never enters the Gold layer
- The watermark never advances on a failed or partial run
- Every failure is traceable to a specific layer and rule
- The pipeline is safe to re-run after any failure without producing duplicates or inconsistencies
