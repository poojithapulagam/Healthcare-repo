# Healthcare Operations Lakehouse (Databricks + Delta)

A production-style, end-to-end healthcare analytics project organized as a Lakehouse using Bronze  Silver  Gold layers on Databricks with Delta Lake storage (Azure Data Lake Storage). It ingests raw healthcare CSV datasets, curates them, and produces analytics-ready Gold data marts for patient demographics, revenue/billing, and doctors/departments analysis.

## Contents
- **Bronze ingestion**: 
otebooks/Bronze_notebook (1).ipynb
- **Gold transformations**: 
otebooks/Gold_notebook (1).ipynb
- **Sample datasets**: Dataset/

## Architecture at a glance
- **Storage**: Azure Data Lake Storage Gen2 via bfss://... URIs
- **Format**: Delta Lake tables
- **Catalog**: Unity Catalog catalog healthcare_operations_catalog
- **Layers**:
  - Bronze: Raw ingested Delta tables (one-to-one with source files)
  - Silver: Cleaned/conformed tables (referenced by the Gold notebook; defined by you)
  - Gold: Analytics aggregates and wide tables for BI

`
Source CSVs    Bronze (Delta)    Silver (Delta)    Gold (Delta)
                   notebooks/         (your ETL)       notebooks/
               Bronze_notebook                         Gold_notebook
`

## Datasets and Bronze targets
The Bronze notebook reads CSVs and writes managed Delta tables under healthcare_operations_catalog.bronze.

- Dataset/patient_records.csv  table: ronze.patient_raw
- Dataset/doctors_dataset.xlsx  table: ronze.doctors_raw (load as CSV in ADLS path Doctors_Dataset)
- Dataset/Encounter_DataSet_Final.xlsx  table: ronze.Encounter_raw (ADLS Encounter_Dataset)
- Dataset/Appointment_DataSet.xlsx  table: ronze.Appointment_raw (ADLS Appointment_Dataset)
- Dataset/Claim_DataSet.xlsx  table: ronze.Claim_raw (ADLS Claim_Dataset)
- Dataset/insurance_companies_india.xlsx  table: ronze.Insurance_Companies_raw (ADLS Insurance_Companies)
- Dataset/insurance_policies.xlsx  table: ronze.Insurance_Policies_raw (ADLS Insurance_Policies)
- Dataset/A directory: placeholder/unused

Note: The Bronze notebook expects files to be available in ADLS containers with folder names matching those comments above (e.g., bfss://bronze@healthcareoperationssa.dfs.core.windows.net/Appointment_Dataset). If you do not use those exact paths, update the .load(...) URIs in the notebook.

## Gold data marts
The Gold notebook reads from the Silver layer (you supply) and writes curated Delta tables under healthcare_operations_catalog.gold, also exporting Delta files into the gold ADLS container.

- gold.patient_demographics: ppointments + patients + encounters
- gold.revenue_billing: encounters + claims + policies + procedures
- gold.doctors_departments: ppointments + encounters + claims + doctors

The notebook references these Silver tables (must exist):
- healthcare_operations_catalog.silver.patients_data
- healthcare_operations_catalog.silver.appointment_data
- healthcare_operations_catalog.silver.encounter_data
- healthcare_operations_catalog.silver.doctors_data
- healthcare_operations_catalog.silver.procedures_data
- healthcare_operations_catalog.silver.claim_data
- healthcare_operations_catalog.silver.insurace_policy_data
- healthcare_operations_catalog.silver.insurance_company_data

If your Silver layer is not ready yet, see Option A.4 – Temporary Silver workaround.

---

## How to run
You can run this project in two ways:

### Option A) Databricks + ADLS (recommended)
1) Prerequisites
- A Databricks workspace with Unity Catalog enabled
- A cluster (DBR 12.2+ recommended) with access to ADLS Gen2
- An Azure Storage Account (e.g., healthcareoperationssa) with containers ronze and gold
- Unity Catalog catalog: healthcare_operations_catalog (or change in notebooks)
- Upload datasets into ADLS folders used by the Bronze notebook, for example:
  - bfss://bronze@<storage>.dfs.core.windows.net/patient_records/
  - bfss://bronze@<storage>.dfs.core.windows.net/Doctors_Dataset/
  - bfss://bronze@<storage>.dfs.core.windows.net/Encounter_Dataset/
  - bfss://bronze@<storage>.dfs.core.windows.net/Appointment_Dataset/
  - bfss://bronze@<storage>.dfs.core.windows.net/Claim_Dataset/
  - bfss://bronze@<storage>.dfs.core.windows.net/Insurance_Companies/
  - bfss://bronze@<storage>.dfs.core.windows.net/Insurance_Policies/

2) Run Bronze ingestion
- Import 
otebooks/Bronze_notebook (1).ipynb into Databricks
- Set catalog to healthcare_operations_catalog
- Attach a cluster and run all cells
- Validate managed tables like ronze.patient_raw exist

3) Prepare Silver layer (your transformations)
- Create your Silver ETL to read from Bronze, clean/standardize, and write to healthcare_operations_catalog.silver.* tables with the names referenced above

4) Run Gold transformations
- Import 
otebooks/Gold_notebook (1).ipynb
- Ensure the Silver tables exist
- Attach a cluster and run all cells
- Gold tables are saved both as managed tables and as Delta files in bfss://gold@<storage>.dfs.core.windows.net/...

A.4 – Temporary Silver workaround (for testing)
If you want to run Gold before you build Silver, you can create views/tables in silver directly from ronze with minimal renaming so the Gold notebook can resolve them.

Example (run in a Databricks notebook cell before Gold):
`sql
USE CATALOG healthcare_operations_catalog;
CREATE SCHEMA IF NOT EXISTS silver;

-- Map bronze to silver with expected names/columns
CREATE OR REPLACE VIEW silver.patients_data AS SELECT * FROM bronze.patient_raw;
CREATE OR REPLACE VIEW silver.appointment_data AS SELECT * FROM bronze.Appointment_raw;
CREATE OR REPLACE VIEW silver.encounter_data AS SELECT * FROM bronze.Encounter_raw;
CREATE OR REPLACE VIEW silver.doctors_data AS SELECT * FROM bronze.doctors_raw;
-- Create empty shells where data is not provided in this repo
CREATE OR REPLACE TABLE silver.procedures_data AS SELECT * FROM bronze.procedures_raw WHERE 1=0;
CREATE OR REPLACE TABLE silver.claim_data AS SELECT * FROM bronze.Claim_raw;
CREATE OR REPLACE TABLE silver.insurace_policy_data AS SELECT * FROM bronze.Insurance_Policies_raw;
CREATE OR REPLACE TABLE silver.insurance_company_data AS SELECT * FROM bronze.Insurance_Companies_raw;
`
Adjust columns to match real schemas when you implement a proper Silver layer.

### Option B) Local PySpark + Delta (no Databricks)
This is for functional testing only and does not use ADLS/Unity Catalog.

1) Prerequisites
- Java 8 or 11 installed and on PATH (java -version)
- Python 3.9+
- Install packages:
`ash
pip install pyspark delta-spark pandas pyarrow
`

2) Minimal local runner (example)
Create a local script like local_bronze_to_gold.py that reads from Dataset/ and writes Delta to a local folder (e.g., ./delta/bronze, ./delta/gold). You will need to:
- Replace Databricks %sql/dbutils calls with standard PySpark
- Replace bfss://... with ile://... paths
- Implement the joins shown in the Gold notebook directly in PySpark

Note: The provided notebooks are Databricks-native and assume Unity Catalog; they will not run locally as-is.

---

## Repository structure
`
Healthcare-Project/
 Dataset/
   patient_records.csv
   doctors_dataset.xlsx
   Encounter_DataSet_Final.xlsx
   Appointment_DataSet.xlsx
   Claim_DataSet.xlsx
   insurance_companies_india.xlsx
   insurance_policies.xlsx
 notebooks/
    Bronze_notebook (1).ipynb
    Gold_notebook (1).ipynb
`

## Configuration you may need to change
- Catalog and schemas in notebooks (defaults):
  - Catalog: healthcare_operations_catalog
  - Schemas: ronze, silver, gold
- ADLS storage account and container names in the bfss:// paths
- Folder names in ADLS for each dataset

## Troubleshooting
- Cannot run %sql/dbutils locally: These are Databricks-only. Use Option B for local testing or run in Databricks.
- bfss:// access errors: Ensure your cluster has the right Spark configs and credentials to access ADLS Gen2 containers.
- Missing Silver tables when running Gold: Either build Silver or use the temporary workaround to map Bronze  Silver views.
- Schema mismatches on joins: Standardize column names and types in your Silver layer to match Gold expectations.

## License
If you plan to publish publicly, choose a license and add it (e.g., MIT). For private/internal use, you may omit.

---

## Quick start (Databricks)
1) Upload raw files to ADLS ronze container under the expected folders
2) Run Bronze notebook  validates ronze.*_raw tables
3) Create Silver tables/views (or use workaround)
4) Run Gold notebook  confirms gold tables and Delta files in gold container
