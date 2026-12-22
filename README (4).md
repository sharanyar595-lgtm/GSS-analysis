# 📊 GSS Analysis Dashboard (Power BI)

An interactive Power BI dashboard that analyzes **Sales, Profit, Profit Margin and Orders** for the GSS dataset. It uses dynamic slicers, button and bookmark navigation, drill-down and drill-through pages, tooltips, and custom DAX measures.

**Tools:** Power BI Desktop · DAX · Data Modeling

---

## 🔑 Headline KPIs

| Total Sales | Total Profit | Profit Margin | Orders |
|:-----------:|:------------:|:-------------:|:------:|
| 12.64M | 1.47M | 11.61% | 25K |

Each KPI card also shows the previous-month (PM) value and the % change.

---

## 🖼️ Dashboard Walkthrough

### 1. Overview: KPIs and Trends
KPI cards with previous-month comparison, daily trend charts for Sales, Profit Margin, Orders and Profit, and a monthly Profit Margin vs. YOY trend chart with a metric selector.

![Overview](images/01-overview-kpis-trends.png)

### 2. Dynamic Slicers: switch dimension, metric and time grain
Buttons let the user switch the chart between **Market, Region, Category, Sub-Category, Segment, Ship Mode and Order Priority**. A metric selector switches between Profit, Profit Margin and Sales. The time-grain buttons switch between **Year, Quarter, Month and Week**.

![Dynamic slicers](images/02-dynamic-slicers-region.png)

> Example: by Region, Canada has the highest profit margin (0.266) and Southeast Asia the lowest (0.020).

### 3. Drill Down with Custom Tooltips
The drill-down page goes from Year to Category and compares Total Sales, Previous Quarter Sales and Previous Month Sales, with a drill-up option in the tooltip.

![Drill down](images/03-drill-down-tooltip.png)

### 4. Geo Hierarchy
A Market → Region → Country → State → City hierarchy for geographic analysis of sales.

![Geo hierarchy](images/04-geo-hierarchy.png)

### 5. Buttons and Bookmarks
Navigation buttons (**Sales, Market, Region**) swap visuals using bookmarks, so one page can hold several views.

![Buttons and bookmarks](images/05-buttons-bookmarks.png)

> Example: Central has the highest sales (2.8M) and Canada the lowest (0.1M).

### 6. DAX Measures
Measures written for period-over-period analysis, for example the quarter-over-quarter sales growth:

```DAX
QOQ%(SALES) =
VAR CQ_SALES = SUM ( GSS[SALES] )
VAR PQ_SALES =
    CALCULATE (
        SUM ( GSS[SALES] ),
        PARALLELPERIOD ( 'Calendar'[Date], -1, QUARTER )
    )
RETURN
    DIVIDE ( CQ_SALES - PQ_SALES, PQ_SALES, 0 )
```

![DAX measures](images/06-dax-measures.png)

---

## 🧮 Measures and Techniques Used

- **Time intelligence:** MoM, QoQ and YoY growth; YTD; 3- and 6-month rolling values; last X period orders
- **Ranking and filtering:** `TOPN` sales, `RANKX` on total sales, `ISINSCOPE`
- **Dynamic calculations:** dynamic running total, dynamic metric and dimension selectors
- **Conditional indicators:** up/down arrows on KPI cards
- **Report interactivity:** bookmarks, buttons, drill down, drill through, tooltip pages

---

## 📁 Repository Structure

```
├── GSS_Analysis.pbix     # Power BI report file (add your file here)
├── README.md
└── images/               # Dashboard screenshots
```

## 🚀 How to Open

1. Download `GSS_Analysis.pbix`.
2. Open it in **Power BI Desktop**.
3. Refresh the data if prompted.

---

## 👤 Author

**Your Name** · [LinkedIn](https://www.linkedin.com/in/your-profile)
