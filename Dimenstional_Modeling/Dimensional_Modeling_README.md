# Dimensional Modeling & Data Warehouse Design

Kimball-style dimensional modeling projects — converting relational/transactional data into star schemas designed to answer specific business questions. Covers conceptual theory, relational-to-dimensional conversion, and end-to-end modeling from raw multi-source data through profiling to unified schema design.

## Projects at a Glance

| Project | Scope | Fact Tables | Dimensions | Key Challenge |
|---|---|---|---|---|
| [Sakila DVD Rental](./Sakila_DVD_Rental/) | Single-source relational → star schema | 2 (Fact_Rental, Fact_Payment) | 5 (Customer, Film, Date, Store, Staff) | Galaxy schema design with role-playing date dimension |
| [Business License Analytics](./Business_License_Analytics/) | Multi-source (3 cities) → unified star schema | 1 (fact_business_license) | 7 (City, Business, Industry, Location, Date, Status, Urgency) | Integrating 1.65M records across incompatible schemas, taxonomies, and date formats |

## What's Covered

### Sakila DVD Rental

Converted the MySQL Sakila sample database (relational model with 15+ normalized tables) into a fact constellation with two fact tables sharing conformed dimensions. The project also includes a conceptual theory document covering:

- **Ragged hierarchies** — 5 alternative approaches compared (N/A placeholders, parent backfill, bridge tables, recursive parent-child, NULL + reporting layer)
- **Outrigger vs. star schema** — address change tracking without SCD by placing Demography_DIM directly on the fact table
- **Role-playing dimensions** — single Address_DIM referenced as both Bill_Addr_SK and Ship_Addr_SK for WWI invoice dual-address requirements

### Business License Analytics

End-to-end project from raw data to warehouse-ready schema: profiled 1.65M+ business license records from **Chicago**, **Washington DC**, and **New York City** using Databricks DQX, documented column-level data quality issues across all 105 source columns, created source-to-target mapping documents, and designed a unified star schema to answer 10 business questions spanning license lifecycle, geographic distribution, industry trends, and franchise ownership.

Key integration challenges solved:
- Harmonized 3 incompatible status vocabularies (5 codes / 29 statuses / 2 values) into a common Active/Inactive taxonomy
- Unified 3 different industry taxonomies (150 / 24 / 61 categories) into a single dim_industry
- Handled DC's non-standard 22-char timestamp format vs. Chicago/NYC's 10-char dates
- Designed a derived `dim_urgency` dimension (not present in any source) calculated from license expiry proximity
- Role-playing `dim_date` for both issue and expiry date references

## Modeling Patterns Used

| Pattern | Where Applied |
|---|---|
| Star Schema | Both projects — all dimensions join directly to fact tables |
| Fact Constellation (Galaxy) | Sakila — two fact tables (Rental, Payment) sharing conformed dimensions |
| Role-Playing Dimension | Both — Dim_Date referenced multiple times with different semantic roles |
| Derived Dimension | Business License — dim_urgency calculated from business logic, not source data |
| Conformed Dimensions | Business License — dim_city, dim_date shared across 3 source datasets |
| Surrogate Keys | Both — `_key` suffix columns as synthetic primary keys on all dimensions |
| Nullable Foreign Keys | Business License — expiry_date_key and urgency_key are optional relationships |

## Folder Structure

```
Dimensional_Modeling/
├── Sakila_DVD_Rental/
│   ├── models/              # .nmodel + .png star schema diagram
│   ├── docs/                # Conceptual theory document (PDF)
│   └── README.md
├── Business_License_Analytics/
│   ├── notebooks/           # Databricks DQX profiling notebook
│   ├── models/              # .nmodel + .png star schema diagram
│   ├── docs/                # Inference doc, mapping doc, column datatypes
│   └── README.md
└── README.md                ← you are here
```

## Tools & Technologies

Navicat Data Modeler, Databricks, PySpark, Databricks DQX, ydata-profiling, Delta Lake
