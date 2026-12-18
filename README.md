# 📱 Mobile Sales Dashboard | Power BI

## 📌 Project Overview

The **Mobile Sales Dashboard** is an interactive Power BI report designed to analyze mobile sales performance across different dimensions, including brands, mobile models, cities, payment methods, customer ratings, and time periods.

The dashboard provides an overview of sales, quantities sold, transactions, and average prices, along with Month-to-Date (MTD) and Same Period Last Year analysis.

This project uses **DAX (Data Analysis Expressions)** to create calculated measures and support interactive sales analysis.

---

## 📊 Dashboard Pages

The Power BI report consists of three pages:

### 1. Dashboard

The main dashboard provides an overview of mobile sales performance.

**Key KPIs:**
- Total Sales
- Total Quantity
- Transactions
- Average Price

**Visualizations:**
- Map – Sales distribution by City.
- Line Chart – Quantity trend.
- Funnel Chart – Ratings by Rating Status.
- Pie Chart – Transactions by Payment Method.
- Clustered Bar Chart – Sales by Mobile Model.
- Area Chart – Sales by Day Name and Mobile Model.
- Table – Brand-wise Total Sales and Transactions.

**Slicers:**
- Mobile Model
- Payment Method
- Brand

### 2. MTD Report

This page focuses on Month-to-Date sales performance.

**Key KPIs:**
- Total Sales
- Total Quantity
- Transactions
- Average Price

**Visualizations:**
- Line Chart – Month-to-Date Sales over Date.
- KPI Cards – Sales performance metrics.

**Slicers:**
- Month
- Year
- Mobile Model
- Payment Method

### 3. Same Period Last Year

This page provides a comparison between current sales and sales from the corresponding period in the previous year.

**Key KPIs:**
- Total Sales
- Total Quantity
- Transactions
- Average Price

**Visualizations:**
- Table – Year-wise Total Sales and Same Period Last Year.
- Clustered Column Charts – Comparison of Total Sales and Same Period Last Year.

**Slicers:**
- Year
- Mobile Model
- Payment Method

---

## 📈 Key Analysis Areas

The dashboard supports the following analysis:

1. **Sales Performance:** Analyze total sales generated.
2. **Quantity Analysis:** Track the total units sold.
3. **Transaction Analysis:** Monitor transaction counts.
4. **Average Price Analysis:** Understand the average price per unit.
5. **Brand Analysis:** Compare sales and transactions across brands.
6. **Mobile Model Analysis:** Analyze sales across different mobile models.
7. **Geographical Analysis:** Explore sales distribution across cities.
8. **Payment Analysis:** Understand transaction distribution by payment method.
9. **Customer Rating Analysis:** Examine customer ratings and rating status.
10. **Time-Based Analysis:** Explore sales patterns by day, month, and year.
11. **MTD Analysis:** Track accumulated sales within the current month-to-date period.
12. **Year-over-Year Analysis:** Compare sales with the same period in the previous year.

---

## 🧮 DAX Measures

The following six DAX measures are defined in the Power BI report.

### 1. Total Quantity

```dax
Total_Quantity =
SUM(Sales_Data[Units Sold])
```

**Purpose:** Calculates the total number of units sold.

### 2. Total Sales

```dax
Total_Sales =
SUMX(
    Sales_Data,
    Sales_Data[Units Sold] * Sales_Data[Price Per Unit]
)
```

**Purpose:** Calculates total sales by multiplying units sold by price per unit for each row and summing the results.

### 3. Transactions

```dax
Transactions =
COUNTROWS(Sales_Data)
```

**Purpose:** Counts the total number of rows in the Sales_Data table within the current filter context.

### 4. Average Price

```dax
Average_Price =
AVERAGE(Sales_Data[Price Per Unit])
```

**Purpose:** Calculates the average value of Price Per Unit.

### 5. Month-to-Date (MTD)

```dax
MTD =
TOTALMTD(
    [Total_Sales],
    Custom_Calendar[Date].[Date]
)
```

**Purpose:** Calculates total sales from the beginning of the month up to the selected date context.

### 6. Same Period Last Year

```dax
Same Period Last Year =
CALCULATE(
    [Total_Sales],
    SAMEPERIODLASTYEAR(Custom_Calendar[Date].[Date])
)
```

**Purpose:** Calculates sales for the corresponding period in the previous year.

---

## 🔍 DAX Functions Explained

| DAX Function | Purpose |
|---|---|
| SUM() | Adds values from a column. |
| SUMX() | Evaluates an expression row by row and sums the results. |
| COUNTROWS() | Counts the rows in a table. |
| AVERAGE() | Calculates the arithmetic average. |
| TOTALMTD() | Calculates month-to-date values. |
| CALCULATE() | Evaluates an expression in a modified filter context. |
| SAMEPERIODLASTYEAR() | Returns the corresponding period from the previous year. |

### Understanding Filter Context

Power BI slicers and visual interactions dynamically filter the underlying data.

The DAX measures recalculate based on the selected:
- Brand
- Mobile Model
- Payment Method
- City
- Month
- Year

This allows users to explore sales performance across different reporting dimensions.

---

## 🗂️ Data Fields

The `Sales_Data` table contains the following fields referenced by the saved data profiling query:

| Column Name | Description |
|---|---|
| Transaction ID | Transaction identifier |
| Date | Transaction date |
| Brand | Mobile brand |
| Units Sold | Number of units sold |
| Price Per Unit | Price per unit |
| Customer Name | Customer name |
| Customer Age | Customer age |
| City | City |
| Payment Method | Payment method |
| Customer Ratings | Customer rating |
| Mobile Model | Mobile model |
| Rating Status | Customer rating status |

### Calendar Table

The time-intelligence measures reference the `Custom_Calendar` table.

Fields referenced in the report include:
- Date
- Month
- Year
- Day Name

---

## 🧪 Data Profiling

The PBIX also contains a saved DAX profiling query for examining the columns in the `Sales_Data` table.

The profiling query includes statistical calculations such as:

- COUNT
- DISTINCTCOUNTNOBLANK
- Null Count
- MIN
- MAX
- MEDIAN
- AVERAGE
- STDEV.P
- Zero Count
- Even Count
- Odd Count
- 25th Percentile
- 75th Percentile
- Date Difference in Days, Months, and Years

These calculations support column-level data profiling and statistical inspection.

---

## 🛠️ Tools & Technologies
## Tools & Technologies

- **Power BI Desktop:** Dashboard development and visualization
- **DAX:** Measures, KPIs and time intelligence calculations
- **Microsoft Excel:** Dataset storage and initial data inspection
- **Power Query:** Data cleaning and transformation (if used)
- **Data Modelling:** Calendar table and date relationships

---

## 🚀 How to Use

1. Download or clone this GitHub repository.
2. Open `MS_Dashboard -.pbix` using Microsoft Power BI Desktop.
3. Navigate through the three report pages:
   - Dashboard
   - MTD Report
   - Same Period Last Year
4. Use the available slicers to filter the report.
5. Explore the KPI cards, charts, maps, and tables.
6. Compare sales performance across different dimensions and periods.

---

## 📁 Repository Structure

Mobile-Sales-Dashboard/
│
├── README.md
│
├── MS_Dashboard -.pbix
│
├── Mobile Sales Data.xlsx
│
├── Dashboard.jpg
├── Dashboard Preview.jpg
├── MTD Report.jpg
├── Same Period Last Year report.jpg
│
├── Average.png
├── Quanity.png
├── Transactions.png
├── Filter.png
│
├── Background.jpg
└── Max Icon.png

---

## 📝 Important Notes

- `Transactions` uses `COUNTROWS(Sales_Data)` and therefore counts rows rather than distinct Transaction IDs.
- `Average_Price` calculates the arithmetic average of unit prices, not a weighted average.
- `Total_Sales` is calculated using Units Sold multiplied by Price Per Unit.
- MTD and Same Period Last Year calculations depend on the calendar table and its date configuration.
- Actual sales values and performance findings should be obtained from the Power BI report.
- The original data source and refresh schedule are not documented in the supplied PBIX.

---

## 👨‍💻 Project Information

**Project:** Mobile Sales Dashboard  
**Platform:** Microsoft Power BI  
**Language:** DAX  
**Report Pages:** 3  
**DAX Measures:** 6  

---
## 📸 Dashboard Preview

### 1. Main Dashboard
![Main Dashboard](Dashboard.jpg)

### 2. Dashboard Preview
![Dashboard Preview](Dashboard%20Preview.jpg)

### 3. MTD Report
![MTD Report](MTD%20Report.jpg)

### 4. Same Period Last Year Report
![Same Period Last Year](Same%20Period%20Last%20Year%20report.jpg)

---

## Author
Shubham Rajput



