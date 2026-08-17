# Executive Sales Performance & YoY Growth Analytics

## Overview
This repository contains an end-to-end Power BI analytics project designed to evaluate multi-year sales performance, profitability, customer demographics, and regional breakdown. The report features dynamic DAX measures for Year-over-Year (YoY) metrics, custom matrix dynamic visual setups, and custom visual tooltips.

---

## Key Dashboard Views

### Dashboard Overview
[Dashboard Overview] <img width="1313" height="746" alt="Walmart executive overview" src="https://github.com/user-attachments/assets/5da66048-ff00-48b1-a754-e0d79c3c2687" />


### Regional & Category Breakdown
[Regional & Category Breakdown] <img width="1323" height="743" alt="Walmart Product   customer insight" src="https://github.com/user-attachments/assets/976baa35-3f30-46c6-aa19-60b82b45a92b" />


---

## Core Features & Functionality
* **Executive KPI Tracking:** Instant summary of Total Revenue, Transactions, Unique Customers, Average Order Value, and Profit Margins.
* **Time Intelligence Analytics:** Dynamic DAX calculations for Prior Year (PY) comparisons and percentage variances across key metrics.
* **Categorical & Demographic Breakdown:** Interactive matrix and horizontal bar views segmenting performance by product categories, consumer age groups, and payment methods.
* **Custom Visual Tooltips:** Hover-over context cards providing historical comparisons and variance details across visual data points.

---


## Tools & Technologies
### BI Tool:
* Power BI Desktop
* Data Modeling: Star Schema / Relational Modeling
* Calculations: DAX (Data Analysis Expressions)
* Data Prep: Power Query


## Key DAX Measures

### Revenue Prior Year Calculation
```dax
Revenue PY = 
CALCULATE(
    [Total Revenue],
    SAMEPERIODLASTYEAR('Calendar'[Date])
)
```

### Total Profit Calculation
```dax
Total Profit = 
SUM(
    Sales_Fact[Profit])
```


