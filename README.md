# Retail Lakehouse on Databricks: Medallion Architecture (Bronze → Silver → Gold)

An end-to-end retail analytics pipeline built on **Databricks**, **Unity Catalog** and **Delta Lake**. Raw sales files are turned into clean, validated, analytics-ready tables, with every cleaning decision backed by a check in the code.

> Built during an industry-simulation fellowship. The source data belongs to the programme and is **not included** in this repository; it contains only my own notebooks.

## Architecture

```mermaid
flowchart LR
    A["Raw CSV files<br/>(9 files)"] --> B[("Bronze<br/>raw files in a volume")]
    B --> C[("Silver<br/>7 Delta tables")]
    C --> D[("Gold<br/>aggregates (planned)")]
    D --> E["Power BI<br/>dashboards (planned)"]
```

| Layer | What it holds | Status |
|---|---|---|
| **Bronze** | Raw CSV files, untouched, in a Unity Catalog volume | Done |
| **Silver** | Cleaned, typed, de-duplicated Delta tables: stores, customers, SKUs (with product hierarchy), bills, line items, a wide `sales` table and a date dimension | Done |
| **Exploratory analysis** | Coverage, customers, products, discounts and null profile on the `sales` table | Done |
| **Gold** | Aggregated business tables | Planned |
| **Dashboards** | Power BI report on the Gold layer | Planned |

## Notebooks

| Notebook | What it shows |
|---|---|
| [`01_bronze_setup`](notebooks/01_bronze_setup.ipynb) | Schemas and volume in Unity Catalog, upload verification |
| [`02_silver_layer`](notebooks/02_silver_layer.ipynb) | Read, profile, clean, write and validate each Silver table, with a decision log |
| [`03_exploratory_data_analysis`](notebooks/03_exploratory_data_analysis.ipynb) | EDA on the Silver `sales` table with shares and rates |

## What the data checks found (and what I decided)

| Finding | Decision |
|---|---|
| About 5% of bill rows were duplicates, all exact copies | Keep one row per bill with `ROW_NUMBER()` |
| About 8.6% of line items (roughly 17% of revenue) referenced SKUs missing from the SKU master, and the product could not be recovered | Exclude them from Silver, documented as a business decision |
| `discount_pct` is a **fraction** of the list price, not a percent | Tested two formulas against bill-level discounts; derived `discount_amount = (mrp − amount) × quantity` |
| About a quarter of the bills lost at least one line through that exclusion | Revenue is always `SUM(line_total)`; bill-level columns are never summed over lines |
| Walk-in customers carry one placeholder ID per bill | Placeholder becomes `NULL`; `is_loyalty` keeps the distinction |
| About half of the registered customers have no demographic profile | Kept as `NULL`, never guessed |
| Bill totals | Reconcile exactly with the source line totals |

## Skills demonstrated

PySpark and Spark SQL · Delta Lake tables · Unity Catalog (catalogs, schemas, volumes) · medallion architecture · window functions · anti-joins and referential-integrity checks · `TRY_CAST` for safe type conversion · reconciliation between fact tables · date-dimension generation with `SEQUENCE` and `EXPLODE` · data-quality profiling and documentation of decisions.

## How to run

1. Use a Databricks workspace with Unity Catalog (the Free Edition works).
2. Run `01_bronze_setup`, then upload the nine source CSV files to the `raw_data` volume (the files are not part of this repo).
3. Run `02_silver_layer` top to bottom in one session, then `03_exploratory_data_analysis`.

Every Silver table is built with `CREATE OR REPLACE`, so the notebooks can be re-run safely.

## Repository structure

```
├── README.md
├── .gitignore            # blocks data files from being committed
└── notebooks/
    ├── 01_bronze_setup.ipynb
    ├── 02_silver_layer.ipynb
    └── 03_exploratory_data_analysis.ipynb
```

## Roadmap

- Gold layer: aggregated tables for business reporting
- Power BI dashboards on top of the Gold layer
