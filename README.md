\# SQL Data Warehouse and Analytics Project



An end-to-end data warehouse built in \*\*SQL Server\*\* using the \*\*Medallion Architecture\*\* (Bronze, Silver, Gold). It integrates CRM and ERP source data into a star schema ready for analytics.



\## Architecture



```

CRM CSVs (3) --+

&#x20;              +--> BRONZE --> SILVER --> GOLD --> Analytics (SQL)

ERP CSVs (3) --+    raw        cleaned    star schema

```



| Layer | Purpose | Objects |

|---|---|---|

| Bronze | Raw data loaded as-is from CSV using `BULK INSERT` | 6 tables |

| Silver | Cleaned and standardized data | 6 tables |

| Gold | Business-ready star schema | 2 dimension views, 1 fact view |



\## What was done



\- \*\*Bronze:\*\* full load (truncate and insert) through a stored procedure.

\- \*\*Silver:\*\* removed duplicates, trimmed spaces, standardized codes (`M`/`F`/`S` to `Male`/`Female`/`Single`), converted integer dates to `DATE`, handled missing values.

\- \*\*Gold:\*\* joined CRM and ERP data into `dim\_customers`, `dim\_products` and `fact\_sales` with surrogate keys.

\- \*\*Quality checks:\*\* duplicate keys, NULL keys and fact-to-dimension join integrity.



\## Key results



\- Total sales: 29.36M across 27,659 orders and 18,484 customers

\- Top markets: United States and Australia

\- Bikes account for about 96% of sales



\## Project structure



```

datasets/   Source CSV files (CRM and ERP)

scripts/

&#x20; init\_database.sql        Creates the DataWarehouse database and schemas

&#x20; bronze/                  ddl\_bronze.sql, proc\_load\_bronze.sql

&#x20; silver/                  ddl\_silver.sql, proc\_load\_silver.sql

&#x20; gold/                    ddl\_gold.sql

```



\## How to run



1\. Install SQL Server and SSMS.

2\. Copy `datasets` to `C:\\sql\\dwh\_project\\01\_datasets` (or edit the paths in `proc\_load\_bronze.sql`).

3\. Run the scripts in this order:

&#x20;  1. `scripts/init\_database.sql`

&#x20;  2. `scripts/bronze/ddl\_bronze.sql`

&#x20;  3. `scripts/bronze/proc\_load\_bronze.sql`, then `EXEC bronze.load\_bronze;`

&#x20;  4. `scripts/silver/ddl\_silver.sql`

&#x20;  5. `scripts/silver/proc\_load\_silver.sql`, then `EXEC silver.load\_silver;`

&#x20;  6. `scripts/gold/ddl\_gold.sql`



\## Tech stack



SQL Server 2022 Express, T-SQL, SSMS



\## Author



Monu Raj - \[GitHub](https://github.com/monugupta7033)

