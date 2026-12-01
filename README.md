# Power BI Portfolio & Practice Projects

A curated collection of **Microsoft Power BI (`.pbix`)** reports, data models, DAX exercises, Power Query transformations, and real-world analytical dashboards—covering the complete business intelligence workflow from raw data cleaning to interactive dashboard design.

---

## Featured Dashboards

### 1. End-to-End Call Center Analytics Dashboard (`endtoendproject.pbix`)
- **Dataset:** `Call_Center_Real_Dataset_500.csv`
- **Pages:** `Home`, `Grid`
- **Data Model:** `Fact_Call Center`, `Date Table`, `Analysis DAX` (dedicated measures table), plus custom Bangladesh district GeoJSON mapping
- **Key Insights & KPIs:**
  - Total call volume, call duration (minutes), and average response time across regional call centers (Dhaka, Chattogram, Rajshahi, Khulna, Sylhet, Barishal, Rangpur, Mymensingh)
  - SLA compliance breakdown (`Within SLA`, `Near SLA`, `Delayed`) by channel (`Inbound Call`, `Outbound Call`, `Web Chat`, `Email`)
  - Customer sentiment (`Positive`, `Neutral`, `Negative`), call reasons, and CSAT score analysis

### 2. Financial & Sales Performance Dashboard (`f.pbix`)
- **Datasets:** `Financial_Analysis_Dashboard_Dataset.csv`, `Financial_Analysis_Dashboard_Data_Dictionary.csv`
- **Data Model:** Star schema with `FactFinancial`, `DimCustomer`, `DimProduct`, `DimRegion`, `DimSalesperson`, `DimPaymentstatus`, and `Analysis dAX`
- **Key Insights & KPIs:**
  - Gross Sales, Discounts, Net Sales, Total Cost, Profit, and Profit Margin %
  - Order & delivery tracking (`Completed`, `Returned`, `Cancelled`) and return value impact
  - Breakdown by customer segment (`Consumer`, `Small Business`, `Enterprise`, `Government`), sales team, channel, payment method, and shipping mode

---

## Learning & Practice Modules

| File | Topic | Overview |
| :--- | :--- | :--- |
| `powe1.pbix` | **Power BI Fundamentals** | Introductory sales report (`Sales`, `SalesData`) exploring core visuals and report layout. |
| `day3.pbix` | **Power Query Data Cleaning** | Cleaning `PowerBI_Lesson3_Messy_Sales.xlsx`: handling duplicate `OrderID`s, missing regions/quantities, casing & whitespace issues, text-in-numeric fields, and column pruning. |
| `d4.pbix` | **Power Query Transformations & Joins** | Practice with `Lesson4_Practice_Dataset.xlsx`: Merge/Split columns, Conditional & Custom columns, Fill Down, Group By, Append Queries (`Jan_Sales` + `Feb_Sales`), and Merge Queries (Left Outer, Left Anti, Right Anti joins). |
| `datamodeling1.pbix` | **Data Modeling (Star/Galaxy Schema)** | Multi-fact schema linking `FactSales`, `FactInventory`, `FactPurchase`, and `FactReturns` with shared dimensions (`DimCustomer`, `DimDate`, `DimProduct`, `DimStore`, `DimSupplier`) and DAX queries. |
| `daxtime.pbix` | **DAX Time Intelligence** | Date-table modeling (`DimDate`, `FactSales`, `DimProduct`, `DimRegion`) and time-based DAX calculations. |
| `dax2.pbix` | **DAX Measures & Multi-Page Reporting** | 4-page analytical report (with mobile layout view) built on `FactSales`, `DimCustomer`, `DimProduct`, and `DimRegion`. |

---

## Datasets Included

| Dataset | Format | Description |
| :--- | :--- | :--- |
| `Call_Center_Real_Dataset_500.csv` | CSV | 500 customer support records with timestamps, channels, SLA status, sentiment, duration, and CSAT scores. |
| `Financial_Analysis_Dashboard_Dataset.csv` | CSV | Multi-region order, revenue, discount, cost, profit, return, and shipping transaction records. |
| `Financial_Analysis_Dashboard_Data_Dictionary.csv` | CSV | Column definitions and business formulas for the financial analysis dataset. |
| `PowerBI_Lesson3_Messy_Sales.xlsx` | Excel | Intentionally messy sales dataset designed for Power Query data-cleaning practice. |
| `Lesson4_Practice_Dataset.xlsx` | Excel | Multi-sheet workbook (`Sales`, `Products`, `Regions`, `Employees`, `Jan_Sales`, `Feb_Sales`, etc.) for Power Query joins and transformations. |

---

## How to Open

1. Install [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Clone or download this repository:
   ```bash
   git clone https://github.com/shihab-iiuc/PowerBi.git
   ```
3. Open any `.pbix` file in Power BI Desktop to explore the visuals, Power Query steps, relationships, and DAX measures.
   > **Note:** If refreshing data sources locally in Power Query, update the file path parameters under **Transform data -> Data source settings** to point to your local folder.

---

## Author

**Md. Shihab Uddin**  
GitHub: [@shihab-iiuc](https://github.com/shihab-iiuc)
