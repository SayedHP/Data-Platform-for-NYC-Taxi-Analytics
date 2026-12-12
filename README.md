@'
# End-to-End Data Platform for NYC Taxi Analytics

![Tech Stack](https://img.shields.io/badge/Databricks-Spark%20%7C%20Delta%20Lake-FF3621)
![Tech Stack](https://img.shields.io/badge/dbt-Databricks%20SQL-FF694B)
![Tech Stack](https://img.shields.io/badge/Medallion-Bronze%20%7C%20Silver%20%7C%20Gold-008080)
![Tech Stack](https://img.shields.io/badge/BI-Power%20BI-F2C811)

This project implements an end-to-end medallion data platform for New York City Taxi & Limousine Commission (TLC) trip records using **Databricks Unity Catalog** (`workspace`) and **dbt** (supporting both **local dbt via Rosetta dbt Studio / PowerShell** and **dbt Cloud** against Databricks SQL). Raw trip data is ingested into `workspace.bronze`, deduplicated and conformed into `workspace.silver`, and aggregated into monthly zone revenue marts in `workspace.gold`.

## Project Architecture

The platform follows an ELT (Extract, Load, Transform) workflow across Unity Catalog schemas in `workspace`:

**Data Flow:**
`Raw Parquet / CSV -> Databricks Volume & COPY INTO (workspace.bronze) -> dbt Silver Models (workspace.silver) -> dbt Gold Mart (workspace.gold) -> BI & Genie Reporting`

> **Architecture Diagram**
> ![Architecture Diagram](/assets/images/architecture-full-dark.png)

---

## Key Features & Highlights

* **Handling Evolving Data Schemas:** Incorporates 2025 NYC TLC trip fields including `cbd_congestion_fee` and `airport_fee` alongside standard fare, distance, timestamp, and location columns.
* **Adapting to New Business Rules:** Supports payment type mapping (including code `0` for Flex Fare trips) via custom dbt macros and seed/dimension mappings.
* **Medallion Architecture in Unity Catalog (`workspace`):**
  * **Bronze (`workspace.bronze`):** Raw ingested records (`yellow_tripdata_raw`, `green_tripdata_raw` — **11.34M** total rows: `11,198,026` yellow and `146,486` green) loaded via `COPY INTO`.
  * **Silver (`workspace.silver`):** Staging views (`stg_yellow_tripdata`, `stg_green_tripdata`), dimension/seed tables (`dim_zones`, `taxi_zone_lookup` — `265` zones), and deduplicated fact table (`fact_trips` — **6,677,466** rows on full run).
  * **Gold (`workspace.gold`):** Business-ready monthly zone revenue mart (`dm_monthly_zone_revenue` — **1,462** rows).
* **Incremental Fact Model (`fact_trips`):** Configured with `materialized="incremental"`, `incremental_strategy="merge"`, and `unique_key=["tripid"]`, gated by `is_incremental()` and controlled during development by `var("is_test_run", default=true)` (which caps rows at `100` unless `--vars '{"is_test_run": false}'` is passed).
* **Custom Schema Routing:** Uses `macros/generate_schema_name.sql` so models without a custom schema route to the default target schema (`silver`) while models specifying `schema='gold'` materialize in `workspace.gold`.

---

## Data Source & Q1 2025 Snapshot

This project uses publicly available **NYC Taxi and Limousine Commission (TLC) Trip Record Data** and the **Taxi Zone Lookup Table**:

* **Source:** [NYC TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)
* **Coverage:** Primarily **January–March 2025** Yellow and Green taxi trip records plus `taxi_zone_lookup.csv` (`265` zones).
* **Q1 2025 Highlights (from the Pipeline Report):**
  * Captured **$173.0M** in revenue across **6.68M** trips in Jan–Mar 2025, peaking in March at **$63.7M** (+19.4% MoM).
  * Manhattan accounted for **76%** of revenue (**$131.2M**) and **88%** of trips (**5.88M**); Yellow cabs generated **98%** of revenue (**$169.6M** across `6.53M` trips).
  * Flagged data-quality observations for follow-up: **36 stray records** outside Jan–Mar 2025 (29 dated 2007–2024 and 7 in April 2025), unmapped pickup zones (`Unknown` / `N/A`, ~$0.72M), and Green taxi distance outliers (`17.22` mi mean vs. `2.0` mi median).

---

## Core Concepts & Problem Solving

#### Challenge 1: Case-Sensitivity and Schema Drift
* **Problem:** Raw column casing (`VendorID` vs. `vendorid`) and header/schema differences across files caused ingestion and query friction.
* **Solution:** Standardized column names and types during ingestion and staging so downstream silver and gold models operate on consistent `snake_case` columns.

#### Challenge 2: Ensuring Global Uniqueness in `fact_trips`
* **Problem:** Combining Green and Yellow taxi trips required a surrogate key (`tripid`) that would not collide across services or vendors at matching timestamps.
* **Solution:** Generated `tripid` using `dbt_utils.generate_surrogate_key(["vendorid", "pickup_datetime", "service_type"])` and configured `unique_key=["tripid"]` with `merge` semantics.

#### Challenge 3: Routing Models to `silver` vs. `gold` in Databricks
* **Problem:** Default dbt schema naming can prefix custom schemas unexpectedly if `generate_schema_name` overrides custom schema names with the target schema.
* **Solution:** Configured `macros/generate_schema_name.sql` to fall back to `target.schema` (`silver`) when `custom_schema_name` is `none`, and use `custom_schema_name | trim` (`gold`) when a custom schema is specified on models such as `dm_monthly_zone_revenue`.

---

## dbt Project Structure & Execution Workflow

```text
├── dbt_project.yml
├── packages.yml
├── package-lock.yml
├── macros
│   ├── generate_schema_name.sql
│   ├── get_payment_type_description.sql
│   └── macros_properties.yml
├── models
│   ├── core
│   │   ├── dim_zones.sql
│   │   ├── dm_monthly_zone_revenue.sql
│   │   ├── fact_trips.sql
│   │   └── schema.yml
│   └── staging
│       ├── schema.yml
│       ├── stg_green_tripdata.sql
│       └── stg_yellow_tripdata.sql
└── seeds
    ├── seeds_properties.yml
    └── taxi_zone_lookup.csv

Execution & CI Workflow (Local dbt + Databricks)
------------------------------------------------
This repository currently runs locally via Rosetta dbt Studio / PowerShell against Databricks rather than dbt Cloud:

1. Install dbt packages & seed reference data:
   $dbt = "$env:APPDATA\rosetta-dbt-studio\venv\Scripts\dbt.exe"
   & $dbt deps
   & $dbt seed --vars '{"is_test_run": false}'

2. Run a quick development test build (limit 100 default):
   & $dbt build

3. Run a full build and test suite across workspace.silver and workspace.gold:
   & $dbt build --vars '{"is_test_run": false}'

4. CI Status & Option:
   Automated CI is not yet configured in .github/workflows/. Run dbt build / dbt test locally before pushing,
   add a GitHub Actions workflow using dbt deps + dbt parse / dbt build with repository secrets,
   or connect the repository to dbt Cloud for PR CI jobs.

Production Deployment with local dbt
------------------------------------
This project can run end-to-end in production using dbt Core (dbt-databricks) without dbt Cloud:

1. Databricks Jobs / Workflows (Native dbt Task):
   - Link this Git repository inside a Databricks Workflow using the built-in dbt task type against your
     SQL Warehouse or cluster.
   - Schedule the workflow to run:
       dbt deps
       dbt seed --vars '{"is_test_run": false}'
       dbt build --vars '{"is_test_run": false}'
   - Supply connection parameters via Databricks secrets / environment variables
     (${env:db-schema-Datbricks_taxi_demo} set to silver) so workspace.silver and workspace.gold materialize
     cleanly in Unity Catalog.

2. GitHub Actions CI/CD (.github/workflows/):
   - Pull Request CI Workflow: Trigger on pull requests to main to install dbt-databricks, authenticate via
     GitHub Encrypted Secrets (DATABRICKS_HOST, DATABRICKS_HTTP_PATH, DATABRICKS_TOKEN), and run dbt deps,
     dbt parse, and dbt build (or dbt test) before merging.
   - Scheduled / Merge Production Workflow: Trigger on push to main or a cron schedule to execute
     dbt build --vars '{"is_test_run": false}' and publish generated docs (dbt docs generate) as artifacts.

3. Local / Scheduled CLI Execution (Rosetta dbt Studio / Task Scheduler):
   - Execute the Rosetta dbt.exe virtual environment from PowerShell or Windows Task Scheduler using
     environment-backed profiles.yml variables:
       dbt build --vars '{"is_test_run": false}'

Production Deployment with dbt Cloud
------------------------------------
When connected to dbt Cloud, production runs and pull-request checks can be orchestrated natively against your
Databricks SQL Warehouse:

1. Production Job:
   - Trigger: Runs on a scheduled cadence (e.g., daily or after new TLC Parquet loads land in workspace.bronze).
   - Command: dbt build --vars '{"is_test_run": false}'
   - Action: Refreshes seeds, models, and data quality tests across workspace.silver and workspace.gold
     (with generate_schema_name.sql routing gold models to gold) and generates project documentation.

2. Continuous Integration (CI) Job:
   - Trigger: Runs automatically on every pull request targeting main.
   - Command: dbt build --select state:modified+ --defer
   - Action: Builds and tests only modified models and downstream dependencies in an isolated PR schema
     while deferring unchanged upstream models to production state.

Setup & Installation
--------------------
1. Prerequisites:
   - A Databricks workspace with Unity Catalog (workspace catalog) and a SQL Warehouse or cluster.
   - Local Python / Rosetta dbt Studio environment with dbt-databricks installed and connection credentials
     configured via environment variables (never commit tokens or plaintext secrets).
   - Git configured locally with your GitHub repository remote.

2. Clone or Link the Repository:
   git clone [https://github.com/SayedHP/Data-Platform-for-NYC-Taxi-Analytics.git](https://github.com/SayedHP/Data-Platform-for-NYC-Taxi-Analytics.git)
   cd Data-Platform-for-NYC-Taxi-Analytics

3. Prepare Bronze Data in Databricks:
   - Create workspace.bronze and load raw TLC trip data (yellow_tripdata_raw, green_tripdata_raw) via COPY INTO.
   - Keep unrelated demo tables in other schemas separate from workspace.silver and workspace.gold.

4. Build & Test with dbt:
   - Set your default target schema to silver (via ${env:db-schema-Datbricks_taxi_demo}), run dbt deps,
     dbt seed, and dbt build --vars '{"is_test_run": false}'.

Next Steps & Future Work
-----------------------
1. Data Quality Filtering:
   Filter stray out-of-window pickup timestamps (2007-2024 and partial 2025-04 rows) in staging models if
   analysis is strictly scoped to Q1 2025, and add a lookback buffer to fact_trips incremental merge runs.

2. BI & Reporting:
   Connect Power BI or Databricks SQL/Genie to workspace.gold.dm_monthly_zone_revenue and
   workspace.silver.fact_trips for monthly revenue, borough, and service-type reporting.