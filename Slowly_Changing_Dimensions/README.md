# Slowly Changing Dimensions — SCD Type 1 & Type 2 with Databricks CDF

Implementation of **SCD Type 1** (overwrite) and **SCD Type 2** (versioned history) patterns using **Databricks Change Data Feed (CDF)** to track and propagate data changes across Bronze → Silver → Gold medallion architecture layers.

## Overview

Built a change data capture pipeline that detects inserts, updates, and deletes from a Delta table's Change Data Feed, then applies SCD logic to maintain a clean Gold-layer dimension table. The implementation handles real-world concerns like soft deletes, record archival, and clean column management across layers.

## Architecture

```
Bronze (Raw)          Silver (CDF Stream)           Gold (Dimension Tables)
─────────────         ────────────────────           ──────────────────────
Delta Table    →    Change Data Feed      →    SCD Type 1 Table (current state)
with CDF enabled     (inserts/updates/             + Archive Table (deleted rows)
                      deletes detected)
                                              →    SCD Type 2 Table (full history)
                                                    (versioned rows with date tracking)
```

## SCD Type 1 — Overwrite with Archive

SCD Type 1 maintains only the **current state** of each record. When a record is updated, the previous value is overwritten. When a record is deleted, it is moved to an archive table rather than being permanently lost.

**Key implementation details:**

- Deleted rows are archived to a separate Gold-layer archive table with CDF schema attributes (`_change_type`, `_commit_version`, `_commit_timestamp`) preserved for audit trail
- The main SCD Type 1 Gold table excludes all CDF-specific columns — contains only clean business attributes
- Updates overwrite existing records in place
- Inserts append new records

## SCD Type 2 — Versioned History

SCD Type 2 maintains the **full history** of every record. Each change creates a new version while marking the previous version as inactive, enabling point-in-time analysis.

**Key implementation details:**

- CDF schema attributes (`_change_type`, `_commit_version`, `_commit_timestamp`) are excluded from the Gold table
- `__start_date` and `__end_date` renamed to clean `start_date` and `end_date` columns
- Date columns cast to `date` type (date only, no timestamp component)
- Row status tracked as `A` (Active) and `I` (Inactive) instead of boolean or full-text values
- On update: previous active row is closed (`end_date` = change date, `row_status` = `I`), new row is inserted (`start_date` = change date, `end_date` = NULL, `row_status` = `A`)
- On delete: active row is closed with status `I`

## Folder Structure

```
Slowly_Changing_Dimensions/
├── notebooks/
│   ├── 01_Raw_to_Bronze.ipynb                    # Raw data ingestion into Bronze layer with CDF enabled
│   ├── 02_Bronze_Silver_Gold_SCD_Type1.ipynb     # CDF → Silver → Gold with SCD Type 1 + archive table
│   ├── 03_Bronze_Silver_Gold_SCD_Type2.ipynb     # CDF → Silver → Gold with SCD Type 2 versioned history
│   └── 04_SQL_Queries_Demo.ipynb                 # SQL queries validating SCD outputs
└── README.md
```

## Tech Stack

- **Databricks** — Notebook environment and Delta Lake storage
- **Delta Lake Change Data Feed (CDF)** — Captures row-level changes (insert/update/delete) from Delta tables
- **PySpark** — Data transformation, merge logic, and SCD operations
- **Delta Lake** — ACID-compliant storage across Bronze, Silver, and Gold layers

## Key Concepts

| Concept | Description |
|---|---|
| Change Data Feed (CDF) | Delta Lake feature that records row-level changes with `_change_type` metadata |
| Medallion Architecture | Bronze (raw) → Silver (cleaned/enriched) → Gold (business-ready) layered pattern |
| SCD Type 1 | Overwrite — current state only, no history preserved (deleted rows archived separately) |
| SCD Type 2 | Versioned — full history with start/end dates and active/inactive row status |
| Soft Delete | Records marked inactive rather than physically removed, preserving audit trail |
