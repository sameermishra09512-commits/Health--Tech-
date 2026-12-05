# Healthcare Revenue Cycle Management (RCM) Claims Analytics Dashboard

An interactive two-page Power BI report built to analyze healthcare claims billing, payment collection, claim denial rates, and root-cause rejection drivers across payers and procedures.

## Business Problem & Objective
In healthcare Revenue Cycle Management, organizations lose revenue between submitting claims, collecting payments, and handling payer denials. High-level billing totals alone do not show where revenue leaks or which specific procedures and insurers drive rejections.

This dashboard bridges executive financial tracking and operational denial diagnostics:
- **Executive RCM Overview (Page 1):** Tracks overall financial health, monthly billed vs. paid trends, and payer-level denial performance.
- **Denial Root Cause (Page 2):** Isolates denied claims and denied dollars using a decomposition tree, a tabular CPT matrix, and cross-page payer drillthrough.

## Data Model & Architecture
The semantic model follows a **Star Schema** centered around `Fact_Claims`:

- **`Fact_Claims`:** Central transactional claim table containing financial amounts, claim/denial metrics, foreign keys, and date fields (`Service_Date`, `Payment_Date`).
- **`Dim_Payer`:** Insurance payer attributes (`Payer_Name`, `Plan_Type`, etc.) used for payer comparisons and cross-page drillthrough.
- **`Dim_Provider`:** Provider and clinical context (`Provider_Name`, `Specialty`, `Facility`).
- **`Dim_Procedure`:** Procedure metadata (`CPT_Code`, `Procedure_Desc`, `Category`) used for CPT-level denial analysis.
- **`Dim_Denial_Reason`:** Rejection classifications (`Denial_Code`, `Denial_Category`, `Preventable_Flag`) for root-cause diagnostics.
- **`Dim_Date`:** Calendar dimension with chronological sorting (`Year_Month`) for accurate time-series visuals.

### Key Modeling & DAX Choices
- **Centralized `_Measures` Table:** All core KPIs (`Total Billed`, `Total Paid`, `Net Collection Rate`, `Claim Denial Rate`, `Denied Claims`, and `Denied Amount`) are stored in a dedicated `_Measures` table for maintainability.
- **Role-Playing Dates (`USERELATIONSHIP`):** `Service_Date` remains the active relationship to `Dim_Date` by default, while an inactive relationship on `Payment_Date` is activated via `USERELATIONSHIP` inside payment-timing calculations without duplicating the date table.

## Dashboard Walkthrough

### Page 1: Executive RCM Overview
- **KPI Cards:** `Total Billed` ($23.89M), `Total Paid` ($13.25M), `Net Collection Rate` (72.05%), and `Claim Denial Rate` (12.58%)[cite: 3, 4].
- **Monthly Billed vs. Paid Trend:** Compares `Total Billed` and `Total Paid` chronologically across `Year_Month`[cite: 3, 4].
- **Claim Denial Rate by Payer:** Ranks payers (such as Aetna Health, UnitedHealthcare, Cigna, Medicare, and BlueCross BlueShield) by denial rate to highlight high-friction insurers[cite: 3, 4].

### Page 2: Denial Root Cause
- **Operational KPI Cards:** Highlights `Denied Amount` ($2.65M) and `Denied Claims` (3K)[cite: 1, 2].
- **Decomposition Tree:** Breaks down `Denied Amount` across dimensions (including high-value splits) to uncover top rejection drivers[cite: 2].
- **CPT Procedure Matrix:** Displays `CPT_Code`, `Procedure_Desc`, `Denied Claims`, `Denied Amount`, and `Claim Denial Rate` in a clean tabular view sorted by highest denied amount[cite: 2].
- **Cross-Page Drillthrough:** Configured on `Dim_Payer[Payer_Name]` so users can drill through from a payer on Page 1 directly into Page 2[cite: 2].

## Future Enhancements
- Surface top denial reasons directly alongside each procedure (`CPT_Code` / `Procedure_Desc`) so coding and billing teams can prioritize fixes per procedure.
- Add data-quality checks for duplicate claims, unmapped denial codes, and late-arriving payment or adjustment dates in live pipelines.
