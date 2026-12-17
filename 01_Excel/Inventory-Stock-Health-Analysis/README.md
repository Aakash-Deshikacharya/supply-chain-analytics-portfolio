# Inventory & Stock Health Analysis

**Status: 🚧 IN PROGRESS**

> This project is currently in progress. Sections marked *To be completed* will be filled in as the analysis is carried out. No findings or recommendations are published until the underlying work is done.

---

## Business Problem and Objectives

A warehouse needs to know which items are overstocked, understocked, or at risk of stocking out — and what action to take for each group.

Objectives:

- Segment items by stock health using days of cover and turnover
- Run an ABC analysis by demand value
- Check whether stated reorder points cover demand during lead time, including a simple safety stock estimate
- Identify where handling/holding cost is concentrated
- Produce a prioritised list of items to reorder and items to run down

## Dataset Source and Description

- **Source:** [Logistics Warehouse Dataset](https://www.kaggle.com/datasets/ziya07/logistics-warehouse-dataset) (Kaggle)
- **Description:** 3,204 records of 2024 warehouse operations, including item category, stock level, reorder point, lead time (days), daily demand, demand variability, handling cost, unit price, stockouts in the last month, order fulfilment rate, turnover ratio and last restock date.
- The dataset file itself will be added to `data/` when the analysis begins, with source credit.

## Tools and Technologies Used

**Excel skills already practised** (applied from previous learning):

- Excel Tables
- PivotTables and PivotCharts
- XLOOKUP
- IF, SUMIFS, COUNTIF
- Conditional formatting

**Excel skills planned for this project** (to be learned and applied during the project — not yet used):

- Power Query — not yet learned or used; will be learned and applied for data cleaning and preparation in this project
- Advanced KPI calculations
- Timelines
- Dashboard development

**SQL:** Not yet started. I have not begun learning or implementing SQL. The `sql/` folder is a placeholder for future work only; no SQL queries or scripts exist for this project, and no SQL skills are claimed as applied. SQL will be learned after the Excel analysis is complete, and the relevant analysis will then be reproduced using SQL.

## Data Cleaning and Preparation

*To be completed — cleaning steps and decisions will be documented here as they are made. Power Query will be learned and applied at this stage.*

## Analysis Methodology

Planned approach:

1. Learn Power Query and use it to profile and clean the data, documenting every decision
2. Calculate days of cover (stock level ÷ daily demand) and segment items into overstocked, healthy, at-risk and critical groups
3. ABC analysis by demand value (daily demand × unit price)
4. Compare stated reorder points against expected demand during lead time, with a simple safety stock estimate using demand variability
5. Review cost concentration, fulfilment rate and stockouts by category, and build a dashboard with KPI calculations and timelines
6. Later stage (not yet started): learn SQL, then reproduce the relevant analysis using SQL

## Key Findings and Visualisations

*To be completed — findings and charts will be added here only once the analysis is done. Visuals will be stored in `visuals/`.*

## Business Recommendations

*To be completed — recommendations will follow from the completed analysis.*

## Limitations and Assumptions

*To be completed — assumptions (for example, how demand variability is interpreted for safety stock) and dataset limitations will be recorded here.*

## Project Structure

```
Inventory-Stock-Health-Analysis/
├── README.md   <- this file
├── data/       <- dataset (to be added, with source credit)
├── excel/      <- Excel workbook(s)
├── sql/        <- placeholder only; SQL not yet started
└── visuals/    <- charts and screenshots
```
