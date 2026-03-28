# Chinook OLTP to Data Warehouse Pipeline

## Azure Data Factory + Snowflake End-to-End Data Engineering Project

A complete data warehouse implementation that extracts data from an Azure SQL Database (Chinook OLTP), stages it through Azure Blob Storage as Parquet files, and loads it into a Snowflake dimensional model using Azure Data Factory (ADF) pipelines and data flows.

---

## Architecture Overview

```
┌─────────────────┐      ┌──────────────────┐      ┌─────────────────────────────┐
│  Azure SQL DB   │      │  Azure Blob      │      │        Snowflake            │
│  (Chinook OLTP) │─────▶│  Storage         │─────▶│                             │
│                 │ ADF  │  (Parquet Files)  │ ADF  │  STAGE Schema  │  DW Schema │
│  - Artist       │ Copy │  - Artist.parq   │ Copy │  - Artist      │  - DATE_DIM│
│  - Album        │      │  - Album.parq    │      │  - Album       │  - TIME_DIM│
│  - Genre        │      │  - Genre.parq    │      │  - Genre       │  - ARTIST  │
│  - Customer     │      │  - Customer.parq │      │  - Customer    │    _DIM    │
│  - Invoice      │      │  - Invoice.parq  │      │  - Invoice     │  - CUSTOMER│
│  - InvoiceLine  │      │  - InvoiceLine   │      │  - InvoiceLine │    _DIM    │
│                 │      │    .parq         │      │                │  - SALES   │
└─────────────────┘      └──────────────────┘      │                │    _FACT   │
                                                   └─────────────────────────────┘
```

## Key Features

- **Parameterized Linked Services**: SQL Server and Snowflake connections are fully parameterized for reusability across environments
- **Secure Credential Management**: All passwords stored in Azure Key Vault, accessed via managed identity — no hardcoded credentials
- **Dynamic Pipeline Design**: ForEach loop with array-driven table list extracts all 6 tables with a single reusable Copy activity
- **Parquet Staging**: Data lands as Parquet files in Azure Blob Storage before loading to Snowflake, preserving source data for reprocessing
- **Hash-Based Change Detection**: CUSTOMER_DIM uses MD5 hashing for efficient incremental load — compares a single hash value instead of all columns
- **Dimensional Modeling Best Practices**: SALES_FACT references DATE_DIM_KEY (surrogate key) instead of storing raw dates, enabling efficient date-based analysis
- **Dual Implementation**: CUSTOMER_DIM loaded via both SQL MERGE and ADF Data Flow to demonstrate two ETL approaches

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Source Database | Azure SQL Database |
| Orchestration | Azure Data Factory V2 |
| Credential Management | Azure Key Vault |
| Staging Storage | Azure Blob Storage (Parquet) |
| Data Warehouse | Snowflake |
| Staging Method | Snowflake COPY INTO via SAS |
| Change Detection | MD5 Hash Comparison |
| Dimension Loading | SQL MERGE + ADF Data Flows |

## Project Structure

```
Chinook_OLTP_to_DW/
├── README.md
├── SQL_Scripts/
│   ├── 01_Azure_Chinook_DataLoadScript.sql    # Source data load (Azure SQL)
│   ├── 02_Snowflake_Setup.sql                 # Warehouse, DB, schemas, role, user
│   ├── 03_Snowflake_Stage_Tables.sql          # STAGE schema table definitions
│   ├── 04_DW_Tables.sql                       # DW dimension & fact tables + sequences
│   ├── 05_Load_DATE_TIME_DIM.sql              # DATE_DIM (30 yrs) & TIME_DIM (1440 min)
│   ├── 06_Merge_ARTIST_DIM.sql                # ARTIST_DIM incremental load
│   ├── 07_Merge_CUSTOMER_DIM.sql              # CUSTOMER_DIM with MD5 hash detection
│   └── 08_Merge_SALES_FACT.sql                # SALES_FACT with DATE_DIM join
├── ADF_Exports/
│   ├── pl_sql_to_snowflake_stage.json         # Main extraction pipeline
│   ├── pl_dataflow_customer_dim.json          # Data flow pipeline
│   ├── df_customer_dim.json                   # Customer dimension data flow
│   ├── ds_sql_server.json                     # Parameterized SQL Server dataset
│   ├── ds_parquet.json                        # Parameterized Parquet dataset
│   ├── ds_snowflake_stage.json                # Parameterized Snowflake dataset
│   ├── ds_stage_customer.json                 # Fixed dataset for data flow
│   └── ds_dw_customer_dim.json                # Fixed dataset for data flow
├── Screenshots/
│   └── (57 screenshots documenting each step)
└── ChinookOLTPtoDW_Report.pdf                 # Full documentation with screenshots
```

## Snowflake Schema Design

### STAGE Schema (Landing Zone)
Mirrors source tables without transformation — 6 tables: `Artist`, `Genre`, `Album`, `Customer`, `Invoice`, `InvoiceLine`

### DW Schema (Dimensional Model)

| Table | Type | Key | Description |
|-------|------|-----|-------------|
| `DATE_DIM` | Dimension (Type 0) | `DATE_KEY` (YYYYMMDD) | 30 years of dates with day, week, month, quarter, weekend attributes |
| `TIME_DIM` | Dimension (Type 0) | `TIME_KEY` (HHMM) | 1,440 minute-level entries for 24-hour day |
| `CUSTOMER_DIM` | Dimension (Type 1) | `CUSTOMER_KEY` (sequence) | Customer attributes with MD5 `HASH_VALUE` for change detection |
| `ARTIST_DIM` | Dimension (Type 1) | `ARTIST_KEY` (sequence) | Artist name with surrogate key |
| `SALES_FACT` | Fact (Transaction) | `SALES_KEY` (sequence) | Invoice-level aggregated sales, references `DATE_DIM_KEY` and `CUSTOMER_KEY` |

## ADF Pipeline Design

### Pipeline: `pl_sql_to_snowflake_stage`
```
ForEach (parallel) over ["Artist","Genre","Album","Customer","Invoice","InvoiceLine"]
  └── Copy_to_Parquet (SQL Server → Blob Storage)
       └── Copy_to_Snowflake_Stage (Parquet → Snowflake STAGE via SAS staging)
```

### Data Flow: `df_customer_dim`
```
StageCustomer ──► SourceHash ──► JoinCustomer ──► SelectColumns ──► GenKey ──► FinalKey ──► AlterRow ──► Sink
                  (MD5 hash)     (Left Outer)     (Deduplicate)    (Surrogate)  (Key Logic)  (Insert/   (CUSTOMER
CustomerDim ─────────────────────────┘                                                       Update)     _DIM)
```

## Azure Resource Configuration

| Resource | Name | Configuration |
|----------|------|--------------|
| Resource Group | DAMG7370 | North Central US |
| SQL Server | damg7370-sqldbserver | Chinook dataset, chinook_user |
| Storage Account | damg7370chinookstore | General Purpose V2, LRS, HNS disabled |
| Key Vault | damg7370chinookkv | Stores sql-server-password, snowflake-password |
| Data Factory | damg7370chinookadf | V2, system-assigned managed identity |

### Linked Services

| Name | Type | Auth Method |
|------|------|-------------|
| `ls_keyvault` | Azure Key Vault | System Assigned Managed Identity |
| `ls_blob_storage` | Azure Blob Storage | System Assigned Managed Identity |
| `ls_blob_storage_sas` | Azure Blob Storage | SAS URI (for Snowflake COPY INTO) |
| `ls_azure_sql_db` | Azure SQL Database | SQL Auth (parameterized, password from KV) |
| `ls_snowflake` | Snowflake V2 | Basic Auth (parameterized, password from KV) |

## Data Validation

| Table | Expected Rows | Verified |
|-------|--------------|----------|
| STAGE.ARTIST | 275 | ✅ |
| STAGE.GENRE | 25 | ✅ |
| STAGE.ALBUM | 347 | ✅ |
| STAGE.CUSTOMER | 59 | ✅ |
| STAGE.INVOICE | 412 | ✅ |
| STAGE.INVOICELINE | 2,240 | ✅ |
| DW.DATE_DIM | 10,950 | ✅ |
| DW.TIME_DIM | 1,440 | ✅ |
| DW.ARTIST_DIM | 275 | ✅ |
| DW.CUSTOMER_DIM | 59 | ✅ |
| DW.SALES_FACT | 412 | ✅ |

## How to Reproduce

### Prerequisites
- Azure subscription (Azure for Students works)
- Snowflake account (free trial)
- VS Code with SQL Server extension

### Steps
1. **Azure SQL Setup**: Run `01_Azure_Chinook_DataLoadScript.sql` against Azure SQL DB as a non-admin user
2. **Snowflake Setup**: Run `02_Snowflake_Setup.sql` as ACCOUNTADMIN, then switch to CHINOOK_USER
3. **Create Stage Tables**: Run `03_Snowflake_Stage_Tables.sql` as CHINOOK_USER
4. **Create DW Tables**: Run `04_DW_Tables.sql` as CHINOOK_USER
5. **Azure Resources**: Create Storage Account (no HNS), Key Vault, and ADF V2
6. **ADF Configuration**: Import linked services, datasets, and pipelines from `ADF_Exports/`
7. **Run Pipeline**: Execute `pl_sql_to_snowflake_stage` to load stage tables
8. **Load Dimensions**: Run `05_Load_DATE_TIME_DIM.sql`, `06_Merge_ARTIST_DIM.sql`, `07_Merge_CUSTOMER_DIM.sql`
9. **Load Facts**: Run `08_Merge_SALES_FACT.sql`
10. **Data Flow (Optional)**: Execute `pl_dataflow_customer_dim` for the ADF Data Flow approach

## Course
DAMG7370 — Designing Advanced Data Architectures for Business Intelligence  
Northeastern University | Spring 2026
