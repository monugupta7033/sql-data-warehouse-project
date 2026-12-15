# SQL Data Warehouse and Analytics Project

An end-to-end data warehouse built in **SQL Server** using the **Medallion Architecture** (Bronze, Silver, Gold). It integrates CRM and ERP source data into a star schema ready for analytics.

## Architecture

```
CRM CSVs (3) + ERP CSVs (3)
        |
        v
   BRONZE  ->  SILVER  ->  GOLD  ->  Analytics (SQL)
   raw         cleaned     star schema
```

| Layer | Purpose | Objects |
|---|---|---|
| Bronze | Raw data loaded as-is from CSV using `BULK INSERT` | 6 tables |
| Silver | Cleaned and standardized data | 6 tables |
| Gold | Business-ready star schema | 2 dimension views, 1 fact view |

## What was done

- **Bronze:** full load (truncate and insert) through a stored procedure.
- **Silver:** removed duplicates, trimmed spaces, standardized codes (`M`/`F`/`S` to `Male`/`Female`/`Single`), converted integer dates to `DATE`, handled missing values.
- **Gold:** joined CRM and ERP data into `dim_customers`, `dim_products` and `fact_sales` with surrogate keys.
- **Quality checks:** duplicate keys, NULL keys and fact-to-dimension join integrity.

## Key results

- Total sales: 29.36M across 27,659 orders and 18,484 customers
- Top markets: United States and Australia
- Bikes account for about 96% of sales

## Project structure

```
datasets/                  Source CSV files (CRM and ERP)
scripts/
  init_database.sql        Creates the DataWarehouse database
  bronze/                  ddl_bronze.sql, proc_load_bronze.sql
  silver/                  ddl_silver.sql, proc_load_silver.sql
  gold/                    ddl_gold.sql
```

## How to run

1. Install SQL Server and SSMS.
2. Copy `datasets` to `C:\sql\dwh_project\01_datasets` (or edit the paths in `proc_load_bronze.sql`).
3. Create the `bronze`, `silver` and `gold` schemas:
   ```sql
   USE DataWarehouse;
   GO
   CREATE SCHEMA bronze;
   GO
   CREATE SCHEMA silver;
   GO
   CREATE SCHEMA gold;
   GO
   ```
4. Run the scripts in this order:
   1. `scripts/bronze/ddl_bronze.sql`
   2. `scripts/bronze/proc_load_bronze.sql`, then `EXEC bronze.load_bronze;`
   3. `scripts/silver/ddl_silver.sql`
   4. `scripts/silver/proc_load_silver.sql`, then `EXEC silver.load_silver;`
   5. `scripts/gold/ddl_gold.sql`

## Tech stack

SQL Server 2022 Express, T-SQL, SSMS

## Author

Monu Raj - [GitHub](https://github.com/monugupta7033)
