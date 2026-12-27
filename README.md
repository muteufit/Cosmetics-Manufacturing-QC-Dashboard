# 🧴 Cosmetics Manufacturing QC Dashboard

## 📌 Project Overview
This project involves end-to-end data cleaning, transformation, and visualization for a cosmetics manufacturing plant. The goal was to analyze Quality Control (QC) metrics across 3 production lines, identifying defects, monitoring physical properties (pH, Viscosity, Temperature), and tracking batch statuses.

## 🧹 Data Cleaning & Transformation (Power Query)
The raw dataset contained 1,038 rows with significant data quality issues. Using **Power BI Power Query**, I performed the following transformations to produce a clean dataset of 1,000 unique batches:
* **Deduplication:** Identified and removed 30 duplicate `Batch_ID` entries.
* **Logical Error Handling:** Neutralized impossible sensor readings (e.g., `-99°C` temperatures, `-200g` fill weights) and logical impossibilities (e.g., `Defective_Units` > `Units_Produced`).
* **Data Standardization:** 
  * Normalized `Shift` (Morning, Evening, Night).
  * Extracted numeric `Line` IDs from messy text (e.g., "Ln-2", "LINE 1" → 1, 2, 3).
  * Standardized `QC_Status` to lowercase (`passed`, `failed`, `hold`).
  * Fixed product/category typos (e.g., "Scurb" → "Scrub", "Creem" → "Cream").
* **Numeric Parsing:** Stripped text units (like `"g"` and `"cP"`) and fixed locale-specific decimal errors (e.g., `"6,59"` → `6.59`).
* **Missing Values:** Replaced meaningless placeholders (`null`, `-`, `N/A`) in the `Inspector` column with `"Unknown"`.

## 📊 Dashboard Highlights
<img width="1206" height="697" alt="image" src="https://github.com/user-attachments/assets/c0e6b8f4-5bd9-41cd-a750-f06dd3d2ab2d" />
<img width="1189" height="673" alt="image" src="https://github.com/user-attachments/assets/91665827-c0f7-49bd-8cee-b9903399b157" />


**Key Insights Visualized:**
1. **Defect Rates by Product:** Which cosmetic line (Gel, Cream, Scrub, etc.) has the highest failure rate.
2. **Shift Performance:** Comparing QC pass/fail ratios across Morning, Evening, and Night shifts.
4. **Line Efficiency:** Analyzing `Units_Produced` vs `Defective_Units` across Line 1, 2, and 3.

## 🛠️ Tools Used
* **Data Cleaning & Modeling:** Power BI (Power Query Editor, DAX)
* **Visualization:** Power BI Desktop
* **Data Source:** CSV (Manufacturing QC Logs)

## 📂 How to View the Report
*Because GitHub does not render `.pbix` files natively, you can view the interactive dashboard here:*
🔗 **[Link to Power BI Web / PDF Version]** *(Note: Publish it to Power BI Service and paste the public link here, or upload a PDF export to the repo and link to it).*
