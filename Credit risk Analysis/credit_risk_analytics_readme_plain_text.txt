README - CREDIT RISK & LOAN PORTFOLIO ANALYTICS PROJECT
Author: Olayinka Banjo

================================================================================
1. PROJECT OVERVIEW
================================================================================
This folder contains the end-to-end data engineering, relational data modeling, SQL portfolio analytics, predictive risk modeling, and executive Power BI dashboard deliverables for the Credit Risk & Loan Portfolio Analytics Project. The objective was to transform raw loan application and borrower repayment records into a clean Star Schema model to evaluate default drivers, portfolio exposure, and baseline credit risk scoring.

Tools Used:
- Python (pandas, scikit-learn): Data cleaning, missing value imputation, feature engineering, and baseline logistic regression modeling.
- SQL: Relational querying, cohort default rate aggregations, and portfolio risk segmentation.
- Power BI: Executive Loan Portfolio & Default Risk Dashboard.

================================================================================
2. WHAT NEEDED TO BE DONE
================================================================================
1. Data Cleaning & Preprocessing (Python):
   - Audit raw borrower and loan tables for missing values, duplicate loan IDs, inconsistent categorical labels, and extreme financial outliers.
   - Standardize numerical features (loan amount, interest rate, debt-to-income ratio, annual income) and categorical attributes (loan grade, home ownership, loan purpose).

2. Relational Modeling & SQL Analysis:
   - Structure the cleaned dataset into a dimensional Star Schema (Fact_Loans linked to Dim_Borrowers, Dim_Loan_Details, and Dim_Date).
   - Write SQL queries to compute portfolio-wide default rates, Exposure at Default (EAD), Loss Given Default trends, and risk distributions across credit grades and income brackets.

3. Predictive Modeling & Executive Visualization:
   - Train and evaluate a baseline Logistic Regression classifier to estimate borrower probability of default (PD).
   - Build an interactive Power BI dashboard enabling risk managers to filter portfolio health by loan grade, term, verification status, and geographic region.

================================================================================
3. WHAT WAS DONE & KEY FINDINGS
================================================================================
1. Data Engineering & Star Schema Modeling:
   - Cleaned and validated borrower records, standardized categorical formats, and separated transactional loan metrics into a central Fact table surrounded by normalized Dimension tables for high-performance BI querying.

2. SQL Portfolio Risk Aggregations:
   - Quantified default rates segmented by credit grade, debt-to-income (DTI) tiers, loan purpose, and interest rate bands, identifying high-risk borrower profiles driving disproportionate portfolio losses.

3. Baseline Predictive Risk Model:
   - Built a Logistic Regression baseline model achieving a 0.7101 ROC-AUC / accuracy benchmark, establishing a solid quantitative foundation for credit underwriting thresholds and feature importance tracking.

4. Executive Power BI Dashboard:
   - Delivered an interactive risk monitoring dashboard tracking Total Funded Amount, Active Portfolio Balance, Overall Default Rate, Average Interest Rate, and Grade-by-Grade Risk Breakdowns.

================================================================================
4. FOLDER CONTENTS
================================================================================
- Cleaned Data & Star Schema Exports (.csv / .xlsx)
  Fact and Dimension tables prepared for SQL and Power BI ingestion.
- Python Cleaning & Modeling Scripts / Notebooks (.py / .ipynb)
  End-to-end preprocessing pipeline and 0.7101 baseline logistic regression model.
- SQL Analysis Scripts (.sql)
  Portfolio aggregation, default rate, and risk segmentation queries.
- Power BI Dashboard (.pbix)
  Interactive Credit Risk & Loan Portfolio Management Dashboard.
- Credit_Risk_README.txt
  Plain-text project documentation summarizing objectives, workflow, and outcomes.