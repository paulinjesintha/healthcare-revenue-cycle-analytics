# Healthcare-revenue-cycle-analytics
End-to-end Healthcare Revenue Cycle Analytics project using Google BigQuery, Azure Databricks, Medallion Architecture, automated ETL workflows, and BI reporting.



# Healthcare Revenue Cycle Analytics

End-to-end healthcare data engineering and
business intelligence project.

### Project Overview

Healthcare organizations generate large volumes of data related to patients, encounters, claims, billing, payments, and denials.

The objective of this project is to build a structured data pipeline that ingests healthcare datasets from Google BigQuery, processes them through Databricks, leverages **Genie AI** to fine tune the code, and delivers analytics-ready datasets for business intelligence reporting in Power BI.

### Key objectives:

- Integrated Google BigQuery with Azure Databricks using a Google Cloud service account and Databricks foreign catalog.
- Configured Databricks connections and a Unity Catalog foreign catalog to access external BigQuery datasets and tables.
- Designed and implemented a Medallion Architecture with Bronze, Silver, and Gold data layers for structured data processing.
- Developed SQL-based ETL pipelines to ingest, clean, standardize, transform, and prepare healthcare revenue cycle data.
- Created managed Delta tables in the Gold layer for downstream analytics.
- Implemented Row-Level Security (RLS) using a user-to-department access mapping table to support department-based data access.
- Built fact and dimension tables in the Gold layer to support analytical reporting and downstream consumption.
- Designed a Star Schema data model, defining fact-to-dimension relationships and optimizing the semantic model for Power BI reporting.
- Automated end-to-end ETL pipeline execution using Databricks Workflows, organizing Bronze, Silver, and Gold notebook tasks.
- Integrated Databricks Gold-layer tables with Power BI to build a centralized analytical reporting solution.
- Developed Power BI semantic models, established table relationships, and configured data transformations for reporting.

- Documented the data architecture, transformation logic, data model, and reporting workflows.

### Technology Stack

- Google Cloud Platform - Cloud data source environment
- Google BigQuery - Source data storage
- Azure Databricks - Data engineering and processing
- SQL - Data ingestion and transformation
- Medallion Architecture - Structured data processing
- Databricks Workflows - ETL orchestration and automation
- Power BI - Data modeling and visualization


### Solution Architecture

Data Flow: *Google BigQuery → Databricks Connection → Bronze → Silver → Gold → Power BI*

Healthcare source datasets are stored in Google BigQuery.
Databricks connects to BigQuery using service account authentication.

Source data is accessed through a Databricks foreign catalog.
Data is processed through Bronze, Silver, and Gold layers.

Databricks Workflows orchestrate and automate ETL execution.
Power BI consumes the Gold layer for analytical reporting.


### Source Data – Google BigQuery

Cloud Platform: Google Cloud Platform
Source: Google BigQuery (which refers to [link]([url](https://www.kaggle.com/datasets/rajkumarpadmanabhan/ca-hospital-dataset-q1-2025?resource=download))
Dataset: california_hospitals



### Project Architecture
<img width="797" height="407" alt="Screenshot 2026-12-13 at 5 00 31 PM" src="https://github.com/user-attachments/assets/7d466d97-c383-4626-8619-d5d6a5ce8eb4" />


## Project Implementation


### 1. Google BigQuery


<img width="1448" height="555" alt="Screenshot 2026-12-13 at 4 44 04 PM" src="https://github.com/user-attachments/assets/cd7765d9-8367-4499-b081-d65a83c55877" />

Established connectivity between Google BigQuery and Azure Databricks using service account authentication.

Implementation steps:

- Configured a Google Cloud service account.
- Set up the required authentication and permissions.
- Created a Google BigQuery connection in Databricks.
- Created a foreign catalog named googlebigquery_catalog.
- Accessed external BigQuery datasets through Databricks.
- Validated connectivity by querying source tables using SQL.


### 2. Databricks Integration

<img width="807" height="390" alt="Screenshot 2026-12-13 at 4 51 05 PM" src="https://github.com/user-attachments/assets/029036a9-90b2-48c8-acf5-63dd481f8e57" />

<img width="1047" height="457" alt="image" src="https://github.com/user-attachments/assets/64412b27-2d4e-4424-a805-0902b0b6c5a7" />


<img width="927" height="648" alt="image" src="https://github.com/user-attachments/assets/4a295d02-3db7-4f23-ba4d-a712af822678" />


#### ETL Development
- [Bronze Notebook]([url](https://github.com/paulinjesintha/healthcare-revenue-cycle-analytics/blob/44129c3bb2018907809f107df0eb1a071015cfb1/02_Silver_Transformation_cali_ETL.ipynb))
- [Silver Notebook]([url](https://github.com/paulinjesintha/healthcare-revenue-cycle-analytics/blob/44129c3bb2018907809f107df0eb1a071015cfb1/02_Silver_Transformation_cali_ETL.ipynb))
- [Gold Notebook]([url](https://github.com/paulinjesintha/healthcare-revenue-cycle-analytics/blob/8065e17c5ad1de69f8da91d4ff6bc24db390d9cf/03_Gold_Model_cali_ETL.ipynb))

### 3. Medallion Architecture

Implemented the Medallion Architecture to organize healthcare data processing into three layers.

#### Bronze Layer – Raw Data Ingestion

Purpose: Store raw source data from BigQuery in Databricks.

Implementation:
Ingested healthcare source tables.
Created Bronze tables for source datasets.
Preserved the source data structure for downstream processing.

Source tables include but not limited to:
ClaimsandBilling
Patients
Encounters
Denials

#### Silver Layer – Data Cleaning and Transformation

Purpose: Prepare standardized and reliable datasets.

Implementation:

Cleaned and standardized source data.
Handled null values and inconsistent data.
Applied data type standardization.
Prepared datasets for analytical modeling.

#### Gold Layer – Business-Ready Data Modeling

Purpose: Create analytics-ready datasets for reporting.

Implementation:
Created fact and dimension tables.
Applied business logic using SQL.
Developed calculated fields and derived metrics.
Prepared structured datasets for Power BI.

### 4. Star Schema – Dimensional Data Modeling

Implemented a Star Schema data model in the Gold layer to organize healthcare revenue cycle data for analytical reporting.

The objective was to separate transactional data from descriptive attributes, improve query performance, and simplify reporting in Power BI.

#### Fact and Dimension Tables

**Fact Table: `fact_claims`**

The fact table stores claim-level billing and payment transactions.

Key attributes include:
- Billing ID
- Claim ID
- Patient ID
- Encounter ID
- Claim Billing Date
- Insurance Provider
- Payment Method
- Claim Status
- Billed Amount
- Paid Amount
- Outstanding Amount

**Dimension Tables:**

Dimension tables provide descriptive context for analyzing the fact data.

Examples:
- `dim_patients` – Patient demographic and descriptive attributes.
- `dim_encounters` – Encounter-level information.
- Additional dimensions can be introduced for dates, insurance providers, and claim status depending on reporting requirements.

#### Data Modeling Approach

- Identified the fact table and its business grain.
- Identified primary and foreign key relationships.
- Separated measurable transactional data from descriptive attributes.
- Established one-to-many relationships between dimension and fact tables.
- Designed the model to support filtering, aggregation, and drill-down analysis.

#### Example Star Schema

The `fact_claims` table acts as the central fact table, connected to relevant dimension tables through common keys.

<img width="765" height="520" alt="Screenshot 2026-12-13 at 5 12 14 PM" src="https://github.com/user-attachments/assets/a463c195-d447-4403-8a00-2e3a58ae441d" />


##### Business Metrics

The model supports analysis of:
- Total Billed Amount
- Total Paid Amount
- Outstanding AR
- Claim Volume
- Claims by Status
- Claims by Insurance Provider
- Claims by Patient and Encounter

##### Benefits

- Simplified analytical queries.
- Improved Power BI semantic model organization.
- Reduced unnecessary complexity in table relationships.
- Enabled flexible slicing and filtering across business dimensions.
- Supported scalable healthcare revenue cycle reporting.

## Row-Level Security (RLS) – Department-Level Data Access

Implemented a department-level Row-Level Security (RLS) approach to control access to healthcare analytics data based on user permissions.

The objective was to ensure that users can access only the department-level information authorized for them.

### Security Table: `user_department_access`

Created a dedicated security mapping table in the Gold environment.

**Table:** `ca_hospital_etl.security.user_department_access`

| Column | Description |
|---|---|
| user_email | Email address identifying the report user |
| department | Department the user is authorized to access |

### Implementation Approach

1. Created a dedicated security schema and access mapping table in Databricks.
2. Defined user-to-department mappings.
3. Connected the security table to the Power BI semantic model.
4. Configured dynamic Row-Level Security using the logged-in user's email.
5. Applied department-level filtering to restrict data visibility.

### Example Security Mapping

| user_email | department |
|---|---|
| manager_a@example.com | Cardiology |
| manager_b@example.com | Oncology |
| manager_c@example.com | Emergency |

*Illustrative data only.*

### Dynamic RLS Logic – Power BI

Used the `USERPRINCIPALNAME()` DAX function to identify the currently logged-in user.

Example DAX filter expression:

```dax
VAR CurrentUser = USERPRINCIPALNAME()

RETURN
    'user_department_access'[user_email] = CurrentUser
```

The security mapping is used to identify the departments authorized for the logged-in user.

### Access Control Flow

1. User signs in to Power BI.
2. Power BI identifies the user through `USERPRINCIPALNAME()`.
3. The security mapping table retrieves the user's authorized department.
4. The department filter propagates through the appropriate model relationships.
5. The user sees only authorized department-level records.

### Benefits

- Dynamic, user-based access control.
- Department-level data visibility.
- Centralized user-to-department mapping.
- Easier maintenance of access permissions.
- Reduced exposure of unauthorized business data.

**Note:** RLS enforcement is configured in the Power BI semantic model. The Databricks security mapping table stores the access permissions; creating the table alone does not enforce RLS.


## 4. ETL Automation

<img width="1252" height="667" alt="Screenshot 2026-12-13 at 4 41 23 PM" src="https://github.com/user-attachments/assets/beab6503-14b9-4d2f-b502-0b863d86df9d" />

Automated the ETL pipeline using Databricks Jobs and Workflows.

Created three separate notebook tasks:

Task 1 - Bronze for Raw data ingestion

Task 2 - Silver for Data cleaning and transformation

Task 3 - Gold for Fact and dimension table creation


- Configured task dependencies to control execution order.
- Configured a scheduled trigger for automated execution.
- Established sequential pipeline execution.

Execution sequence:

*Scheduled Trigger → Bronze → Silver → Gold*

Each downstream task depends on the successful completion of its upstream task.

## 5. Power BI Reporting
<img width="1469" height="516" alt="Screenshot 2026-12-13 at 4 55 37 PM" src="https://github.com/user-attachments/assets/a7ba67b0-55ba-41c2-8512-5886bfd5af0a" />


Link : https://app.powerbi.com/view?r=eyJrIjoiNGU0ZDdiNjQtNmZkMC00MGRkLTgwY2YtYTBjNTljYjY1N2I4IiwidCI6ImQ1N2QzMmNjLWMxMjEtNDg4Zi1iMDdiLWRmZTcwNTY4MGM3MSIsImMiOjN9

Connected Power BI to the analytics-ready Gold datasets in Databricks.

Implementation:
- Connected Power BI to Databricks by sharing host id and path.
- Loaded Gold fact and dimension tables.
- Created relationships between tables.
- Developed the semantic data model.
- Designed interactive dashboards for healthcare revenue cycle reporting.



## Technologies used
- Google Cloud Platform
- BigQuery
- Databricks
- SQL
- Power BI


#### Skills Demonstrated

- Cloud Data Integration
- Google BigQuery
- Azure Databricks
- SQL Development
- ETL Pipeline Development
- Medallion Architecture
- Data Cleaning and Transformation
- Fact and Dimension Modeling
- Workflow Orchestration
- ETL Automation
- Power BI Semantic Modeling
- DAX and Data Visualization
- Healthcare Revenue Cycle Analytics

## 6.  Project Outcome

Developed an end-to-end healthcare analytics pipeline that integrates cloud-based source data, transforms it through structured data engineering layers, automates ETL execution, and delivers analytics-ready datasets for business intelligence reporting.

The project demonstrates the complete data lifecycle, from source system integration to business-facing analytics.

#### Security and Data Disclaimer

This project is intended for educational and portfolio demonstration purposes.
No real patient information or Protected Health Information (PHI) is published.
