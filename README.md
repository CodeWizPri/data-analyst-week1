# Skill Nexis Data Analyst Internship — Week 1 Deliverables

This repository contains the Week 1 Excel data cleaning, statistical analysis, Pivot Table, and dashboard deliverables built in Microsoft Excel.

## Contents

### 1. Practice Set Workbook
- **Data Cleaning:** Removed duplicate records and handled missing numeric and categorical values on a cleaned copy of the dataset.
- **Pivot Table Analysis:** Summarized region-wise sales totals.
- **Summary Statistics:** Calculated **Mean** (`AVERAGE`), **Median** (`MEDIAN`), and **Mode** (`MODE.SNGL`) using Excel formulas.
- **Conditional Formatting:** Highlighted the **Top 10** sales entries.
- **Visualization:** Created a bar chart showing category-wise revenue.

### 2. Week 1 Project — Sales Performance Dashboard (`global_superstore_2016.xlsx`)
- **Source Data (`Orders`):** Working dataset used to power the Pivot Tables and visuals.
- **Pivot Tables (`Pivots`):**
  - **Sales by Category:** *Furniture*, *Office Supplies*, and *Technology*
  - **Yearly Sales Trends:** Grouped by order year (*2012–2015*)
  - **Department-Wise Revenue:** Mapped using the **Segment** field (*Consumer*, *Corporate*, *Home Office*) to represent business departments
- **Dashboard (`Dashboard`):**
  - **Total Revenue KPI Card:** Dynamically linked to the Pivot Table grand total (`$1,26,42,501.91`)
  - **Charts:** Category sales column/bar chart, yearly sales trend line chart, and segment-wise revenue chart

## Notes
- Where a literal `Department` column is not present in the dataset, **Segment** is used to represent business departments.
