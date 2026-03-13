# Dimensional Modeling — Sakila DVD Rental Database

Converted the Sakila DVD rental relational database (MySQL) into a Kimball-style dimensional model (star schema) to support business analytics around customer lifecycle, rental transactions, and payment revenue.

## Business Processes Modeled

- **Customer Lifecycle** — onboarding trends by day/week/month/quarter/year
- **Rental Transactions** — film popularity, rental frequency, customer ranking
- **Payments** — store-level revenue, daily/monthly comparisons

## Business Questions Addressed

- How many customers onboarded per day/week/month/quarter/year?
- What are the most frequently rented films?
- How much revenue did each store generate (daily)?
- Monthly revenue comparison between stores
- DVD rental counts this month vs. last by store
- Top 5 most frequent renters (privileged customer identification)

## Star Schema Design

The model uses a **fact constellation (galaxy schema)** with two fact tables sharing conformed dimensions:

**Fact Tables:**

| Table | Grain | Purpose |
|---|---|---|
| Fact_Rental | One row per rental transaction | Rental counts, duration, film/customer/store analysis |
| Fact_Payment | One row per payment transaction | Revenue tracking, daily/monthly store comparisons |

**Dimension Tables:**

| Dimension | Key Attributes |
|---|---|
| Dim_Customer | Customer_ID, Name, Email, Address, District, City, Country |
| Dim_Film | Film_ID, Title, Category, Language, Rental_Rate, Length, Rating |
| Dim_Date | Full_Date, Day_of_Week, Month, Quarter, Year, Is_Weekend, Is_Holiday |
| Dim_Store | Store_ID, Manager Name, Address, District, City, Country |
| Dim_Staff | Staff_ID, Name, Email, Store_ID, Active, Username |

**Design Decisions:**

- Two separate fact tables instead of one merged fact — Fact_Payment allows payments without a rental (nullable rental_id in OLTP), so merging would risk mixed-grain or data loss
- Dim_Date is a role-playing dimension: referenced as `Date_Key` (rental date) and `Return_Date_Key` in Fact_Rental
- All Dimension → Fact relationships are 1:M
- Surrogate keys (`_Key` suffix) used throughout; natural keys retained as attributes

## Conceptual Theory (Part 1)

The accompanying document covers three dimensional modeling concepts with detailed analysis:

1. **Ragged Hierarchy Alternatives** — five approaches compared: N/A placeholders, parent value backfill, bridge tables, recursive parent-child, and NULL + reporting layer handling
2. **Outrigger vs. Star Schema for Address Tracking** — analysis of placing Demography_DIM on Customer_DIM (outrigger) vs. directly on Sales_Fact, with address change tracking implications
3. **Role-Playing Dimensions for WWI Invoice Data** — designing a star schema with a single Address_DIM referenced twice (Bill_Addr_SK, Ship_Addr_SK) to handle dual billing/shipping addresses per transaction

## Folder Structure

```
Sakila_DVD_Rental/
├── models/
│   ├── Sakila_StarSchema.nmodel           # Navicat model file
│   └── Sakila_StarSchema.png              # Star schema diagram
├── docs/
│   └── Dimensional_Modeling_Concepts.pdf  # Ragged hierarchies, outriggers, role-playing dims
└── README.md
```

## Tools

- **Navicat Data Modeler** — E/R diagram creation and star schema design
