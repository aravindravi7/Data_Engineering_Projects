# Data Profiling with Alteryx — Austin 311 Service Requests & SFO Air Traffic

Data profiling and quality assessment of two real-world public datasets using **Alteryx Designer**, focused on identifying data quality issues, enforcing schema compliance, and preparing data for downstream analytics.

## Datasets

| Dataset | Records | Columns | Source |
|---|---|---|---|
| Austin 3-1-1 Service Requests | 113,456 | 24 | [City of Austin Open Data](https://data.austintexas.gov/) |
| SFO Air Traffic Landing Statistics | — | — | [DataSF Open Data](https://datasf.org/) |

## Folder Structure

```
Alteryx/
├── workflows/
│   ├── SFO_AirTraffic_Profiling.yxmd       # SFO landing stats profiling workflow
│   └── Austin311_Profiling.yxmd             # Austin 311 profiling & transformation workflow
├── docs/
│   └── Austin311_DataProfiling_Report.pdf   # Full profiling report with findings
└── README.md
```

## Part 1 — SFO Air Traffic Landing Statistics Profiling

Replicated and extended a data profiling workflow for San Francisco International Airport's air traffic landing statistics dataset using Alteryx.

**What was done:**
- Ingested the landing statistics dataset and performed field-level profiling
- Added `Source_File_Name` as a lineage tracking column to support auditability
- Validated data types, distributions, and field-level quality metrics

**Tools:** Alteryx Designer (Input Data, Field Summary, Browse, Formula)

---

## Part 2 — Austin 3-1-1 Service Requests: Full Profiling & Schema Enforcement

Performed end-to-end data profiling on Austin's 311 public service request dataset (TSV format, 113K+ records) and documented data quality findings in a comprehensive report.

### Data Quality Issues Identified

| # | Issue | Columns Affected | Impact |
|---|---|---|---|
| 1 | Text truncation (44-char limit) | SR Location, Street Name | Loss of address detail; affects GIS/routing |
| 2 | Inconsistent date formats | Status Change Date, Created Date, Last Update Date, Close Date | Requires custom parsing; risk of conversion errors |
| 3 | NULL values across critical fields | Close Date, Street Number, City, Zip Code, Lat/Long | Impacts spatial analysis and SLA reporting |
| 4 | Schema mismatch — missing column | Owning Department (`sr_department_desc`) | Column in metadata but absent from source file |
| 5 | High cardinality in location fields | SR Location, Street Name | Inflated unique counts hinder aggregation |

### Transformations Applied

- **Type Conversions:** Date fields parsed from `V_String` → `DateTime`/`Date`; numeric fields converted via Auto Field
- **Metadata Enrichment:** Added `Source_File_Name`, `DI_Created_Date`, `DI_Created_By`, and `Record_ID` for lineage and traceability
- **Schema Alignment:** `Close Date` enforced as `Date` (yyyy-MM-dd); all other columns matched to profiled types
- **Uniqueness Validation:** Confirmed `Service Request (SR) Number` has zero duplicates — valid as primary key

### Key Insights

- Missing values in `Close Date` (~0.8%) represent **open/unresolved requests**, not data defects — NULLs were intentionally preserved
- Categorical inconsistencies (e.g., `Austin` vs `AUSTIN` vs `austin`) inflate cardinality and require downstream normalization
- All latitude/longitude values fall within valid Austin geographic bounds, confirming strong spatial data quality
- No duplicate service request records detected across the full dataset

## Tech Stack

- **Alteryx Designer** — Data ingestion, profiling, transformation, and validation
- **Alteryx Tools Used:** Input Data, Field Summary, Data Cleansing, Auto Field, Formula, Select, Browse, Basic Data Profile

## How to Use

1. Open the `.yxmd` workflow files in Alteryx Designer
2. Update the Input Data tool to point to your local copy of the dataset
3. Run the workflow to reproduce profiling results and output

## Data Sources

- **Austin 311:** [City of Austin — 311 Service Requests](https://data.austintexas.gov/Utilities-and-City-Services/Austin-311-Public-Data/xwdj-i9he)
- **SFO Air Traffic:** [DataSF — Air Traffic Landing Statistics](https://data.sfgov.org/Transportation/Air-Traffic-Landings-Statistics/fpux-q53t)
