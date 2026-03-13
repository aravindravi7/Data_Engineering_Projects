# Data Profiling & Quality Engineering with Databricks DQX

Automated data quality validation framework built on **Databricks Data Quality Expectations (DQX)**, applied to two real-world datasets. The pipeline profiles raw data, defines quality rules, detects bad records, routes failures to quarantine, and measures data quality metrics.

## Datasets

| Dataset | Records | Columns | Source |
|---|---|---|---|
| Seattle Pet Licenses | — | — | [City of Seattle Open Data](https://data.seattle.gov/) |
| SFO Air Traffic Landing Statistics | 44,994 | 17 | [DataSF Open Data](https://datasf.org/) (modified with intentional quality violations) |

## Folder Structure

```
Databricks/
├── notebooks/
│   ├── Seattle_PetLicenses_DQX_Profiling.ipynb      # Part 1: Profiling + rule generation
│   └── SFO_AirTraffic_DQX_Pipeline.ipynb            # Part 2: Full DQX pipeline
├── docs/
│   └── SFO_AirTraffic_DQX_Report.pdf                # Detailed report with screenshots
└── README.md
```

## Part 1 — Seattle Pet Licenses: Profiling & Quality Rules

Replicated and extended a Databricks DQX workshop to profile the Seattle Pet Licenses dataset, generate automated quality check rules, and implement custom validation rules.

**What was done:**
- Profiled the dataset using Databricks' built-in profiling capabilities
- Generated automated DQX quality check rules from profiling results
- Executed rules to identify records failing validation
- Defined and ran additional custom rules for domain-specific checks

**Tools:** Databricks, PySpark, Databricks DQX, ydata-profiling

---

## Part 2 — SFO Air Traffic Landings: Full DQX Quality Engineering Pipeline

Built an end-to-end data quality engineering pipeline on a deliberately corrupted air traffic dataset containing real-world data issues (nulls, duplicates, future dates, invalid categories, type mismatches).

### Pipeline Architecture

```
Raw CSV → Data Profiling → Safe Type Parsing → DQX Rule Definition → Validation
                                                                         ├── Clean (Delta Table)
                                                                         └── Quarantine (Delta Table)
```

### Data Quality Issues Detected

| Category | Evidence | Impact |
|---|---|---|
| Null violations | "None" strings masquerading as values | Hidden missing data |
| Duplicate rows | 4 exact duplicate records (8 rows) | Entity integrity failure |
| Invalid date format | `12/31/2099` entries | Schema violation |
| Future dates | Year 2099 timestamps | Temporal validation failure |
| Invalid categorical | `INVALID_TEXT` in domain fields | Domain violation |
| Invalid numeric codes | `-999999` in code fields | Out-of-range violation |
| Type inconsistency | Comma-formatted numbers (e.g., `618,000`) | Numeric parsing failure |

### DQX Validation Results

| Metric | Value |
|---|---|
| Total Records | 44,994 |
| Clean Records | 41,198 (91.56%) |
| Quarantined Records | 3,796 (8.44%) |
| Total Rules Executed | 34 |

### Top Failing Rules

| Rule | Failed Count | Root Cause |
|---|---|---|
| Aircraft Version null/empty | 3,285 | Missing metadata — upstream reference lookup failure |
| Operating Airline IATA Code missing | 583 | Standardized identifier absent despite airline name existing |
| Published Airline IATA Code missing | 554 | Same pattern as operating code |
| True duplicate detection | 8 | Exact row-level duplicates via SHA2 hash |

### Key Design Decisions

- **Non-destructive parsing layer:** Created helper columns via `try_cast` for type validation without modifying original data — ensures the pipeline performs detection, not cleaning
- **Row-level duplicate detection:** Switched from business-key uniqueness (too many false positives in airline data) to full-row SHA2 hashing excluding system-generated noise columns
- **Metadata enrichment:** Added `record_id`, `created_at`, `created_by`, and `source_file_name` for lineage and auditability
- **YAML-based rule definitions:** Combined auto-generated profiling rules with custom YAML expectations for null checks, type validation, domain rules, range constraints, and temporal checks

### Quarantine Analysis

| GEO Summary | Clean | Quarantine | Quarantine Rate |
|---|---|---|---|
| Domestic | 19,363 | 2,616 | 11.90% |
| International | 21,835 | 1,179 | 5.12% |

Domestic flights showed a higher quarantine rate, primarily driven by missing `Aircraft_Version` values — likely reflecting incomplete metadata for older domestic carrier records.

## Tech Stack

- **Databricks** — Notebook environment and Delta Lake storage
- **PySpark** — Data manipulation and transformations
- **Databricks DQX** — Rule definition, validation execution, clean/quarantine routing
- **ydata-profiling** — Automated profiling report generation
- **Delta Tables** — Persistent storage for clean and quarantined outputs

## How to Use

1. Import the `.ipynb` notebooks into a Databricks workspace
2. Ensure Databricks DQX and ydata-profiling libraries are installed on the cluster
3. Update file paths in the notebook to point to your dataset location
4. Run cells sequentially — profiling → rule definition → validation → routing
