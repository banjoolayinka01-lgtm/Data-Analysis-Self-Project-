README - Credit Risk & Loan Portfolio Analytics Project

Project Overview
This folder contains the data engineering, predictive modeling, and business intelligence deliverables for the Credit Risk & Loan Portfolio Analytics Project. The project consolidates normalized consumer lending tables (Customers, Loans, and Repayments) into a unified analytical master dataset (portfolio_master_dataset.csv) covering 4,200 loan facilities across 2,067 unique borrowers to evaluate portfolio exposure, default drivers, and collections performance.

What Needed to Be Done (Part A & Part B)
- Part A — Data Engineering & Risk Modeling: Consolidate separate relational tables into a clean Star Schema master dataset; validate referential integrity across loan and customer IDs; run a baseline predictive model to identify statistically significant default drivers; and engineer categorical credit score tiers (Bureau Risk Bands) to segment borrower risk without row-context bottlenecks.
- Part B — DAX Metrics & Executive Dashboarding: Build custom DAX measures for exposure, default rate, capital at risk, and baseline credit scores; design a two-page interactive Power BI dashboard with synchronized slicers; and deliver an executive presentation with actionable underwriting and collections recommendations.

What Was Done
- Relational Modeling & Master Dataset Generation: Joined customer, loan origination, and repayment records in SQL into a Star Schema architecture, producing a validated 4,200-row analytical dataset (portfolio_master_dataset.csv) across 11 core attributes.
- Predictive Validation & Feature Engineering: Built a baseline Logistic Regression classifier in Python achieving a 0.7101 ROC-AUC score (confirming bureau score and employment stability as primary default drivers), and engineered the Bureau Risk Band column in Power Query (High Risk <500, Medium Risk 500–649, Low Risk 650+).
- Key Analytical Findings & Executive Reporting: Quantified core portfolio KPIs (₦766.43M total exposure, ₦182.48K average loan size, 618.64 baseline bureau score, 45.64% default rate across 1,917 defaulted loans, ₦359.70M capital at risk, and ₦641.19M cash collected / 83.66% recovery rate), isolated the Medium Risk (500–649) tier and Informal employment segment as primary loss drivers, and delivered an interactive Power BI dashboard and 8-slide executive deck.