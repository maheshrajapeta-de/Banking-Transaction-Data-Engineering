
# Banking Transaction Data Engineering Project

## Project Overview

This is a hands-on end-to-end Banking Transaction Data Engineering project developed using Microsoft Fabric, PySpark, Delta Lake, SQL and Power BI.

The objective is to ingest customer, account and transaction data, perform data quality checks and transformations, maintain customer history, and provide business-level reporting.

## Architecture

We follow the Medallion Architecture:

**Source Files → Bronze → Silver → Gold → Power BI**

### 1. Bronze Layer – Raw Data Ingestion
- Ingested customer, account and transaction source files into Microsoft Fabric Lakehouse.
- Stored raw data in Delta tables.
- Preserved source data for further processing.

### 2. Silver Layer – Data Transformation
- Used PySpark for data cleansing and transformation.
- Performed null validation and duplicate removal.
- Applied business-rule validations.
- Moved invalid records into quarantine tables for investigation.

### 3. Gold Layer – Business Reporting
Created business-level reporting tables:
- `transactions_gold`
- `account_reporting`
- `transaction_type_report`

These tables support business reporting and analytics.

## Slowly Changing Dimensions (SCD)

Practised customer history management using:

- **SCD Type 1:** Overwrites existing attribute values.
- **SCD Type 2:** Maintains full historical versions using effective dates and current flags.
- **SCD Type 3:** Maintains limited history using current and previous values.
- **SCD Type 4:** Separates current customer records and historical records.

## Incremental Processing

- Practised incremental data processing using Delta Lake MERGE.
- Used batch IDs and idempotent processing concepts.
- Focused on safe reruns and duplicate prevention.

## Power BI Reporting

Connected Gold reporting tables to a Power BI semantic model and developed a dashboard containing:
- Total transaction count.
- Total transaction amount.
- Account-wise credit and debit analysis.
- Transaction-type reporting and filtering.

## Technology Stack

- Microsoft Fabric
- Fabric Lakehouse
- PySpark
- Delta Lake
- SQL
- Power BI
- GitHub

## Project Notebooks

| Notebook | Purpose |
|---|---|
| `NB_Bronze_Load.ipynb` | Raw data ingestion |
| `NB_Silver_Transform.ipynb` | Data cleansing and validation |
| `NB_Gold_Reporting.ipynb` | Gold reporting tables |
| `NB04_SCD_Customer_Dimension.ipynb` | Customer SCD implementation |

## Key Learning Outcomes

- End-to-end data engineering workflow.
- Medallion Architecture.
- Data quality and reconciliation.
- Incremental processing and idempotency.
- Customer history management using SCD.
- Business reporting using Power BI.

**Note:** This is a hands-on learning project built using Microsoft Fabric.
