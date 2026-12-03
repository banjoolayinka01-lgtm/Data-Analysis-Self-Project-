README - Financial Performance Dashboard & Executive Report

Project Overview
This folder contains the automated ETL scripts, relational database schema, and executive reporting deliverables for the Financial Performance Dashboard & Executive Report. The project transforms fragmented, multi-sheet departmental accounting workbooks into a centralized MySQL Star Schema to streamline financial reporting, margin tracking, and budget variance analysis.

What Needed to Be Done (Part A & Part B)
- Part A — Automated Cleaning & Relational Warehousing: Ingest multi-sheet financial spreadsheets; standardize inconsistent account labels, date formats, and currency fields; validate trial-balance accuracy; and design a normalized Star Schema in MySQL separating financial transactions from account, department, region, and date dimensions.
- Part B — Financial KPI & Variance Reporting: Connect the relational warehouse to Power BI to track revenue, operating expenses, gross/net profit margins, and budget-vs-actual variances across business units for executive decision-making.

What Was Done
- Python ETL Pipeline & MySQL Star Schema: Built automated Python (pandas) cleaning scripts to consolidate raw departmental sheets and loaded the cleaned records into a MySQL Star Schema (fact_financials paired with dim_account, dim_department, and dim_date) with enforced primary/foreign key constraints.
- Executive BI Dashboarding: Connected Power BI directly to the MySQL database to create dynamic P&L scorecards, expense breakdown visuals, and department-level variance drill-downs, replacing manual spreadsheet consolidation with a single source of truth.