# Data Profiling & Quality Engineering

Data profiling and quality validation across multiple tools, datasets, and paradigms — from GUI-based profiling in **Alteryx Designer** to automated quality engineering pipelines in **Databricks DQX** with PySpark.

## Projects at a Glance

| Project | Tool | Datasets | Records | Approach |
|---|---|---|---|---|
| [Alteryx Profiling](./Alteryx/) | Alteryx Designer | Austin 311 Service Requests, SFO Air Traffic | 113K+ | Field summary, type conversion, schema enforcement, lineage metadata |
| [Databricks DQX Profiling](./Databricks/) | Databricks + PySpark | Seattle Pet Licenses, SFO Air Traffic (modified) | 45K+ | Automated rule generation, YAML expectations, clean/quarantine routing |

## What's Covered

**Alteryx** — Ingested TSV data, profiled field-level statistics, identified 5+ data quality issues (truncation, date format inconsistencies, NULL patterns, schema mismatches, high cardinality), converted data types to match target schema, and added audit/lineage columns. Deliverables include Alteryx workflow files and a comprehensive profiling report.

**Databricks DQX** — Built an end-to-end data quality pipeline: automated profiling → rule generation → safe type parsing via `try_cast` helper columns → YAML-based expectation definitions → DQX validation → clean/quarantine routing to Delta tables. Detected null violations, duplicates (SHA2 row-level hashing), future dates, invalid categoricals, and type mismatches. Achieved a 91.56% clean rate on a deliberately corrupted dataset.

## Progression of Skills

```
Alteryx (GUI-based)                         Databricks DQX (programmatic)
├── Manual field summary profiling          ├── Spark-native automated profiling
├── Visual workflow for transformations     ├── PySpark transformations at scale
├── Browse-based output validation          ├── YAML rule definitions (null, type, domain, range)
├── Single-dataset profiling                ├── Non-destructive parsing (try_cast helper columns)
└── Schema enforcement via Select tool      ├── Clean/quarantine split with Delta persistence
                                            └── Metrics reporting (quarantine rate, top failing rules)
```

## Folder Structure

```
Data_Profiling/
├── Alteryx/
│   ├── workflows/           # .yxmd Alteryx workflow files
│   ├── docs/                # Profiling report (PDF)
│   └── README.md
├── Databricks/
│   ├── notebooks/           # .ipynb Databricks notebooks
│   ├── docs/                # DQX report (PDF)
│   └── README.md
└── README.md                ← you are here
```

## Tools & Technologies

Alteryx Designer, Databricks, PySpark, Databricks DQX, ydata-profiling, Delta Lake
