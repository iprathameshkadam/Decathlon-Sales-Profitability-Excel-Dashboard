# Decathlon-Sales-Profitability-Excel-Dashboard
Raw Decathlon sales data is hard to track across regions and channels—built an interactive Excel dashboard using PivotTables and slicers to turn it into clear revenue, profit, and margin insights.

# 📊 Decathlon Sales & Profitability Excel Dashboard

## 📌 Problem Statement

Raw sales spreadsheets are difficult to track across multiple regions, countries, product categories, and sales channels. Managers often struggle to spot profitability leaks, compare monthly revenue against profit, or filter performance in real time without manually sifting through thousands of rows.

**Solution:** This dashboard centralises raw sales data into an interactive, executive-ready reporting view using **Excel Tables, PivotTables, formulas, map charts, and dynamic slicers**—giving leadership instant visibility into revenue, margins, and regional performance at a glance.

---

## 📈 Dashboard KPIs Tracked

- **Total Revenue:** Overall sales generated across all orders
- **Total Gross Profit:** Total profit after deducting cost of goods sold
- **Gross Profit Margin (%):** `Total Gross Profit / Total Revenue`
- **Total Units Sold:** Total quantity of products sold
- **Total Transactions / Orders:** Count of unique order entries
- **COGS (Cost of Goods Sold):** Total direct cost of products sold

---

## 🔧 Project Workflow

### 1. Data Preparation & Transformation
- Structured the raw sales dataset into a dynamic **Excel Table** so new rows automatically update downstream PivotTables.
- Extracted time-intelligence columns from `Order Date` using Excel formulas:
  - **Year:** `=YEAR([@[Order Date]])`
  - **Month Number:** `=MONTH([@[Order Date]])`
  - **Month Name:** `=TEXT([@[Order Date]], "mmm")`
  - **Quarter:** `="Q" & ROUNDUP(MONTH([@[Order Date]])/3, 0)`

### 2. PivotTable Analysis
- Created dedicated, named PivotTables on a separate **Pivot Tables** sheet for each KPI card and visual.
- Disabled `Generate GetPivotData` for clean cell referencing in KPI cards.
- Applied custom sorting (`Jan` to `Dec`) for accurate chronological trend analysis.

### 3. Interactive Dashboard Visuals
- **KPI Cards:** Rounded executive summary cards linked directly to PivotTable outputs
- **Monthly Revenue & Profit Trend:** Line chart with markers comparing monthly revenue against gross profit
- **Top 5 Countries by Revenue:** Horizontal bar chart highlighting top-performing markets
- **Revenue Share by Channel:** Pie chart showing sales channel contribution
- **Region-Wise Comparison:** Donut chart breaking down regional performance
- **Country-Wise Map Chart:** Filled map visualising global revenue distribution

### 4. Dynamic Slicers & Navigation
- Connected **Product Category**, **Country**, and **Quarter** slicers across all PivotTables via **Report Connections** for real-time cross-filtering.
- Added quick-navigation hyperlink buttons to jump between the **Dashboard**, **Raw Sales Data**, and **Pivot Tables** sheets.

## 🛠️ How to Use This Project

1. **Download the repository**
2. **Open the Excel workbook** (`.xlsx`) in Microsoft Excel.
3. **Click Enable Editing / Enable Content** if prompted.
4. Use the **interactive slicers** (Product Category, Country, Quarter) on the **Dashboard** sheet to filter KPIs and charts dynamically.

## 👨‍💻 About the Author

Hey, I’m **Prathamesh Kadam** — an aspiring Data Analyst & AI/Data Science Engineer.

- 💼 **LinkedIn:** [Prathamesh Kadam](https://www.linkedin.com/in/iamprathamz/)
- 💻 **GitHub:** [@iprathameshkadam](https://github.com/iprathameshkadam)

---
