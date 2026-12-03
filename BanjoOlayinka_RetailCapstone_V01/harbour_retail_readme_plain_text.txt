README - HARBOUR RETAIL: RETAIL SALES AND CUSTOMER PERFORMANCE ANALYSIS
Project Period: 2024 - 2025 | Author: Olayinka Banjo

================================================================================
1. PROJECT OVERVIEW
================================================================================
This folder contains the end-to-end data profiling, business intelligence dashboards, and executive presentation materials for the Harbour Retail Capstone Analysis. Evaluating 19,941 transaction line items totaling EUR 3,007,335.20 in Net Sales across 2024 and 2025, this project examines top-line revenue growth, product category dynamics, channel friction (online vs. physical stores), and customer retention behavior.

Tools Used:
- Excel & Python: Initial data profiling, date anomaly reconciliation, and financial auditing.
- Power BI: Executive Sales Performance Dashboard.
- Tableau: Customer Analytics Dashboard.
- PowerPoint: Executive Management Review Deck (HARBOUR RETAIL REPORT.pptx).

================================================================================
2. WHAT NEEDED TO BE DONE
================================================================================
1. Data Profiling & Reconciliation:
   - Audit raw sales transaction logs for formatting inconsistencies, cancelled orders, and return entries.
   - Standardize date fields and quarantine malformed records to guarantee zero revenue leakage in aggregations.
   - Define clear financial metrics separating gross Booked Sales, Refunds/Returns, and realized Net Sales.

2. Sales, Channel & Customer Analytics:
   - Evaluate year-over-year (2024 vs. 2025) revenue growth and seasonal monthly trends.
   - Measure category revenue contribution, discount impact, and refund rates across Electronics, Home, Sports, and Stationery.
   - Compare Online vs. Physical Store performance across order volume, cancellations, and returns.
   - Segment Individual vs. Business/Corporate accounts to analyze repeat purchase rates and Customer Lifetime Value (LTV).

3. Executive Reporting & Strategy:
   - Synthesize findings into interactive Power BI and Tableau dashboards and deliver prioritized management recommendations.

================================================================================
3. WHAT WAS DONE & KEY FINDINGS
================================================================================
1. Data Reconciliation:
   - Identified and quarantined 12,027 date format anomalies (logged in Quarantine_log.csv) and standardized valid records across all 19,941 line items.

2. Core Financial & Operational KPIs:
   - Booked Sales: EUR 3,240,835.60 (total order value after line-item discounts, excluding cancellations).
   - Refunds / Returns: EUR 233,500.40 (7.20% revenue refund rate; 7.10% unit return rate across 3,795 returned units).
   - Net Sales: EUR 3,007,335.20 (+11.89% YoY growth from EUR 1,419,277.20 in 2024 to EUR 1,588,058.00 in 2025).
   - Average Order Value (AOV): EUR 427.73 per completed order | Net Units Sold: 49,669 units.

3. Segment & Channel Insights:
   - Category Dominance: Electronics leads with EUR 1,460,987.85 in Net Sales (48.6% of total) and EUR 122,757.10 in refunds, followed by Home (EUR 761,001.90), Sports (EUR 579,972.25), and Stationery (EUR 205,373.20).
   - Channel Split: Online drives ~EUR 2.11M in Net Sales but suffers high friction (783 cancellations, 914 returns) compared to Physical Stores (~EUR 0.90M Net Sales; 284 cancellations, 418 returns).
   - Customer Loyalty: 836 of 1,016 tracked customers are repeat buyers (82.28% repeat rate). Individual accounts generate EUR 2,072,365.65 (800 accounts), while Business accounts generate EUR 915,442.95 (214 accounts) with higher order frequency (8.20 vs. 7.71 orders/account).

4. Strategic Recommendations:
   - Deploy localized geo-targeted ads (5-10 km radius) around physical stores to grow lower-friction foot traffic.
   - Replace blanket discounts in lagging categories (Stationery) with targeted hero-product ads to protect gross margins.
   - Audit online product descriptions, sizing guides, and return policies (especially in Electronics) to reduce cancellations and returns.
   - Scale B2B account acquisition and retention through dedicated corporate loyalty tiers and volume incentives.

================================================================================
4. FOLDER CONTENTS
================================================================================
- HARBOUR RETAIL REPORT.pptx
  Executive management presentation containing KPI definitions, Power BI & Tableau dashboard visuals, and strategic recommendations.
- Harbour_Retail_README.txt
  Plain-text project documentation summarizing project scope, data cleaning, and key findings.