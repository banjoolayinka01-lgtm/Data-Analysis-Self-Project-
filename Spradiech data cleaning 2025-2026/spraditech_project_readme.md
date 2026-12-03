# README - Spraditech Data Cleaning & Analytics Project

## Project Overview
This folder contains the data cleaning pipeline, relational data model, Excel pivot analytics, and executive presentation materials for **Spraditech**. The goal of the project was to consolidate fragmented exports (`Enquiries`, `Students`, `Courses`, and `Enrollments`) into a single analytical table (`Master_Data`) while preserving existing Excel pivot tables, charts, and dashboards.

---

## What Needed to Be Done
1. **Data Cleaning & Standardization (Part A):**
   * Clean inconsistent phone numbers, geographic state names, lead sources, preferred learning modes, and course codes.
   * Fix mixed data types—specifically text-stored dates and mixed `Attendance` values (`"96%"` strings alongside `0.93` floats)—so mathematical averages and pivot date grouping work properly.
   * Remove orphaned/incomplete rows missing core identifiers (`EnquiryId`, `FullName`) to avoid double-counting.
   * Build sequential relational joins (`Enquiries` $\rightarrow$ `Students` $\rightarrow$ `Enrollments` $\rightarrow$ `Courses`) without overwriting existing pivot sheets.
2. **Analytics & Executive Reporting (Part B):**
   * Evaluate course performance (average final scores, attendance rates, certification rates, and student satisfaction ratings).
   * Build an interactive KPI dashboard summarizing total enquiries, conversion rate, total students, revenue collected, outstanding balance, and completion rate with slicers (`Year`, `CourseName`, `LeadSource`).
   * Provide actionable management recommendations on acquisition channels and underperforming courses.

---

## What Was Done
1. **Automated Python Cleaning & Joining Pipeline (`pandas` & `openpyxl`):**
   * Standardized ID column headers (`EnquiryId`, `StudentId`, `CourseId`, `EnrollmentId`) and executed left joins starting from `Enquiries`.
   * Cleaned `PhoneNo` to 11-digit local format (`080...`) and mapped invalid/blank values to `'Unknown'`.
   * Normalized `State` variants (`F.C.T`, `Fct Abuja`, `ph`, `Lag`, `Rivers State`) into standardized names (`Abuja (Fct)`, `Port Harcourt`, `Lagos`, `Rivers`, `Unknown`).
   * Zero-padded course codes (`Crs001`–`Crs012`) to achieve 100% lookup accuracy between enquiries and courses.
   * Converted `Attendance` into true numeric floats formatted as percentages (`0.0%`) and formatted `EnquiryDate`, `EnrollmentDate`, and `DOB` as native Excel dates (`YYYY-MM-DD`).
   * Dropped **10 orphaned rows** and logged all transformations in a `Cleaning_Summary` sheet.
2. **Workbook Deliverables (`Spraditech_Project_Clean_Data_ALIGNED_MASTER11.xlsx`):**
   * **`Master_Data`:** Fully joined, clean analytical table powering all pivot tables and dashboards.
   * **`Cleaning_Summary`:** Audit log detailing identified data issues and remediation steps.
   * **Pivot & Dashboard Tabs:** Dynamic pivot tables and slicers covering acquisition channels, monthly trends, course scores/ratings, and completion funnels.
3. **Key Analytical Findings & Presentation Outline:**
   * **Funnel & Revenue:** **650** unique enquiries $\rightarrow$ **244** students (**37.54%** conversion), **₦58,012,000** collected revenue, and **₦6,399,500** outstanding balance.
   * **Completion & Certification:** **202** completed enrollments (**82.79%** completion rate); **136** certified (**67.33%**) and **66** uncertified due to score/attendance thresholds or pending balances.
   * **Actionable Insights:** Identified high-converting channels to invest in (`Whatsapp`, `Website`, `Referral`, `LinkedIn`) and flagged courses needing curriculum intervention (`SQL For Data Analysis`, `Data Analytics`, `Power BI Masterclass`, `Backend Development`).

---

## Folder Contents
* `Spraditech_Project_Clean_Data_ALIGNED_MASTER11.xlsx` — Final master workbook with `Master_Data`, `Cleaning_Summary`, source tabs, and pivot analyses.
* `Spraditech_Project_Data_ALIGNED_MASTER.xlsx` *(and iterative versions)* — Earlier aligned workbook builds.
* `README.md` — Project documentation explaining project scope, methodology, and deliverables.