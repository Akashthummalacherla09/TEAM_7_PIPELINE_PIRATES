📘 README – Telecom ETL Project (TEAM-7)
📌 Overview

This project is an end-to-end Telecom ETL pipeline built using Informatica Intelligent Cloud Services (IICS). It processes telecom data (like call records, customers, towers, and plans) to generate analytical KPIs and data warehouse tables.

🧱 Project Structure
📁 Main Folder
Explore/TEAM-7/

Contains all mappings, tasks, and data templates.

🔹 Key Components
1. 📥 Staging Layer (stg)

Handles raw data ingestion and initial cleaning.

M_LOAD_STG_TOWER
M_LOAD_STG_PLAN
M_LOAD_STG_CDR
M_LOAD_STG_CUST

👉 Purpose:

Load raw source data
Perform basic validation (NULL checks, formatting)
2. 🏗️ Dimension Tables
✅ Tower Dimension
MT_LOAD_STG_TOWER
MT_LOAD_TOWERS_DIM
m_tower_dim-load
✅ Customer Dimension
DIM_CUSTOMER
MT_DIM_CUSTOMER
✅ Plan Dimension
M_LOAD_DIM_PLAN
MT_LOAD_DIM_PLAN

👉 Purpose:

Store descriptive attributes
Used for reporting and joins with fact table
3. 📊 Fact Table
MT_FACT_LOAD
telecom_fact_table

👉 Source:

CDR (Call Detail Records)

👉 Contains:

Call duration
Call type
Tower ID
Plan ID
Metrics used for KPIs
4. 📈 KPI Modules

Located in:

KPI'S/

Includes:

KPI_1 → Basic KPI
KPI_2
KPI_3
KPI_4
M_DAILY_CALL_VOLUME_SUMMARY
M_USE_CASE_INTERNATIONAL_CALL_MONITORING

👉 Purpose:

Business insights
Aggregations and analytics
5. 🔄 Mapping Tasks (mapping_taskd)

Execution layer for mappings:

MT_LOAD_STG_CDR
MT_LOAD_STG_TOWER
MT_LOAD_STG_PLAN
MT_LOAD_STG_CUST
MT_DIM_CUSTOMER
MT_LOAD_TOWERS_DIM
MT_FACT_LOAD
MT_KPI1, MT_KPI2, MT_KPI3, MT_KPI4

👉 Purpose:

Orchestrate execution of mappings
6. 🔁 Taskflow
Telecom.TASKFLOW.xml

👉 Defines:

Execution sequence:
Staging → Dimension → Fact → KPI
7. 🔌 Connections (SYS/)
Source.Connection
head.Connection
MSI.AgentGroup

👉 Used for:

Source system connectivity
Target database connection
Runtime execution environment
⚙️ ETL Flow
Source Files (CSV)
      ↓
Staging Layer (Data Cleaning)
      ↓
Dimension Tables (Customer, Tower, Plan)
      ↓
Fact Table (CDR Data)
      ↓
KPI Calculations
      ↓
Reporting / Analytics
🧹 Data Quality Handling
NULL value filtering (Expression + Router)
Duplicate handling (Aggregator if used)
Valid vs Reject data separation
📊 Use Cases Implemented
📞 Daily Call Volume Summary
🌍 International Call Monitoring
📈 KPI Dashboards (1–4)
🚀 How to Use
Import the ZIP into IICS
Configure:
Source connection
Target database

Run Taskflow:

Telecom.TASKFLOW
Verify:
Staging tables
Dimension tables
Fact table
KPI outputs
🧠 Key Concepts Used
ETL Pipeline Design
Star Schema (Fact + Dimensions)
Data Validation (NULL checks)
KPI Aggregations
Taskflow Orchestration
⚡ Notes (Important for Hackathon)
Clean separation of layers ✔
Reusable mappings ✔
Proper naming conventions ✔
End-to-end pipeline ✔
