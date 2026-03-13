# Dimensional Modeling & Data Quality — Multi-City Business License Analytics

End-to-end data engineering project: profiling 1.65M+ business license records across three U.S. cities using Databricks DQX, documenting data quality issues, and designing a unified Kimball star schema to support cross-city business analytics.

## Overview

Business license data from **Chicago** (1.13M records, 34 columns), **Washington DC** (237K records, 44 columns), and **New York City** (281K records, 27 columns) was profiled, validated, and modeled into a single star schema capable of answering 10 business questions spanning license lifecycle, geographic distribution, industry analysis, and franchise ownership.

## Business Questions Addressed

1. Active vs. inactive license distribution — by city and aggregated
2. Predominant industries receiving business licenses
3. Top 5 geographic areas (by ZIP, by street) with most licenses per city
4. License issuance trends over time
5. License abandonment trends
6. Seasonal variations in license issuance
7. Urgency categorization (immediate/high/medium/low) across cities
8. Inactive businesses with contact details for renewal reminders
9. Top 10 franchise owners by city
10. Distribution of businesses by years since license issuance

## Data Quality Engineering (Databricks DQX)

Each city's dataset was profiled using Spark-native analysis and Databricks DQX with `inferSchema=True`. Profiling covered null counts, semantic nulls (space characters, 'None', 'N/A', '00' placeholders), distinct value counts, and field length ranges.

### Pipeline Results

| City | Total Records | Clean | Quarantined | Quarantine Rate |
|---|---|---|---|---|
| Chicago | 1,133,370 | 1,129,768 | 3,602 | 0.32% |
| Washington DC | 236,746 | 233,062 | 3,684 | 1.56% |
| New York City | 281,413 | 280,266 | 1,147 | 0.41% |

### Key Cross-City Data Quality Findings

- **Schema mismatch:** Column counts range from 27 (NYC) to 44 (DC) with no shared naming conventions
- **Date format incompatibility:** Chicago/NYC use MM/dd/yyyy (10 chars); DC uses 22-char timestamps requiring manual parsing
- **Status vocabulary divergence:** Chicago has 5 three-letter codes, DC has 29 statuses, NYC has 2 values (Active/Inactive) — all require mapping to a common Active/Inactive taxonomy
- **DC semantic nulls:** Space characters and '00' placeholders mask true missingness across 10 columns — AGENT_ENTITY's true missing rate is 47.8% vs. the reported 39.1%
- **DC has 3 entirely empty columns** (DCS_ADD_DATE, ZIPCODE, MAINSTREET — all 100% null), excluded from target model
- **NYC progressive null escalation:** Address fields ~34% null → geographic codes ~41% → census data 51%
- **Contact data gap:** Chicago has zero phone/email columns; DC phone is 56% null; NYC phone is 36% null

## Star Schema Design

The unified dimensional model integrates all three city datasets into a single fact constellation.

**Fact Table:**

| Table | Grain |
|---|---|
| fact_business_license | One row per license record across all cities |

**Dimension Tables:**

| Dimension | Purpose | Key Design Notes |
|---|---|---|
| dim_city | City-level attributes | Maps source city variants to standardized names |
| dim_business | Business/owner identity | Derived from LEGAL_NAME (CHI), ENTITY_NAME (DC), Business_Name (NYC) |
| dim_industry | Industry/license category | Maps 3 incompatible taxonomies (150 / 24 / 61 values) to unified categories |
| dim_location | Address and geocoordinates | Standardized from varying address structures across cities |
| dim_date | Calendar attributes (role-playing) | Used for both issue_date_key and expiry_date_key |
| dim_license_status | Active/inactive status | Maps Chicago's 5 codes, DC's 29 statuses, NYC's 2 values to common taxonomy |
| dim_urgency | Urgency level | Derived dimension — calculated from (expiry_date - current_date) |

**Design Decisions:**

- `dim_date` is a **role-playing dimension** — referenced as both `issue_date_key` and `expiry_date_key` on the fact table
- `expiry_date_key` and `urgency_key` are **nullable** (optional relationships) since not all records have expiry dates
- `dim_urgency` is a **derived dimension** — does not exist in any source dataset, calculated from license duration remaining
- `license_duration_years` stored as a fact measure (decimal) to support Q10 without runtime calculation
- Lineage columns (`record_id`, `source_file_name`, `created_by`, `created_at`) retained on the fact table for auditability

## Folder Structure

```
Business_License_Analytics/
├── notebooks/
│   └── Business_License_DQX_Profiling.ipynb   # Databricks profiling + DQX pipeline
├── models/
│   ├── Business_License_StarSchema.nmodel      # Navicat model file
│   └── Business_License_StarSchema.png         # Star schema diagram
├── docs/
│   ├── Inference_Document.pdf                  # Column-level data quality analysis (all 3 cities)
│   ├── Mapping_Document.xlsx                   # Source-to-target column mapping (3 sources → 1 model)
│   └── Column_Datatypes_Widths.xlsx            # Datatypes, widths, and distinct counts per column
└── README.md
```

## Tech Stack

- **Databricks** — Data profiling, DQX validation, clean/quarantine routing
- **PySpark** — Data ingestion, transformation, semantic null detection
- **Databricks DQX** — Auto-generated + custom YAML quality rules
- **ydata-profiling** — Automated exploratory profiling reports
- **Navicat Data Modeler** — Star schema E/R diagram design
- **Delta Tables** — Persistent storage for clean/quarantined outputs
