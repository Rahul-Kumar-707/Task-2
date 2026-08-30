# Superstore Sales & Profit Performance Dashboard

## Project Overview
**Task 2: Data Visualization and Storytelling**. The objective is to build an interactive Power BI dashboard using the Superstore dataset to uncover revenue patterns, identify loss-making categories, and provide actionable business recommendations.

---

## Key Performance Indicators (KPIs)
* **Total Sales:** $2.30M
* **Total Profit:** $286.40K
* **Overall Profit Margin:** 12.47%

---

## Business Insights & Data Storytelling

* **Loss-Leader Identification:** 
  * **Tables** generates **$207K** in revenue but operates at a net negative profit of **-$18K**, making it the primary drain on total profitability.
  * **Bookcases** also generates a slight net loss.
* **Top Revenue Drivers:** 
  * **Technology** is the highest revenue-generating category (**$0.84M**), driven strongly by high-margin products like **Phones** and **Copiers**.
* **Regional Market Distribution:** 
  * The **West (31.58%)** and **East (29.55%)** regions represent over **61%** of total company sales. The **South** region holds the smallest market share at **17.05%**.
* **Seasonality Trends:** 
  * Monthly sales remain consistent throughout Q1–Q3 (~$0.15M–$0.20M/month) followed by a sharp surge in **November and December**, driven by peak Q4 holiday demand.

---

## Strategic Recommendations
1. **Optimize Discounting Strategy:** Restrict steep promotional discounts and reassess logistics/shipping costs on Tables and Bookcases to bring margins back into positive territory.
2. **Q4 Inventory Preparation:** Increase inventory and supply chain bandwidth for top performers (Phones, Chairs, Storage) starting in September to capture full holiday demand.
3. **Regional Expansion:** Implement targeted promotional campaigns in the South region to improve market penetration.

---

## Tools Used
* **Business Intelligence:** Microsoft Power BI
* **Data Source:** Superstore Dataset (`Superstore.csv`)
* **Measures Created:**
  ```DAX
  Profit Margin = DIVIDE(SUM(SuperStore_data[Profit]), SUM(SuperStore_data[Sales]), 0)
