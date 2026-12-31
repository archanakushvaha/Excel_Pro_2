# Sales & Customer Data Analyzer (Excel Project)
**File Name:** `EXCEL_PR_2_Analyzer.xlsx`  
**Tool Used:** Microsoft Excel (with Data Analysis ToolPak)  

---

## 📌 Project Overview
This project is a comprehensive sales and customer analysis workbook built in Microsoft Excel. It analyzes **200 sales transactions** across multiple regions and product categories using advanced Excel techniques including **Conditional Formatting**, **What-If Analysis**, **Linear Regression**, **Descriptive Statistics**, **Monthly Growth Tracking**, **Pivot Summaries**, and an interactive **Data Storytelling Dashboard**.

---

## 📂 Workbook Structure
The workbook contains **9 structured sheets**:
1. **`Project Instructions`** – Lists core Excel topics covered (Conditional Formatting, What-If Analysis, Linear Regression, Data Analysis Feature, Data Storytelling).
2. **`Dataset`** – Raw transactional data (200 rows × 10 columns: `Customer_ID`, `Customer_Name`, `Region`, `Product_Category`, `Sales`, `Quantity`, `Discount`, `Order_Date`, `Profit`, `Timestamp`).
3. **`Top Customers`** – Ranks customers by total purchase value, order count, and profit, identifying high-value customers above the average purchase cutoff (`$6,507.26`).
4. **`What-If Analysis`** – Evaluates the impact of changing discount rates on total profit and revenue.
5. **`Regression`** – Linear regression model analyzing the relationship between **Profit (Y)** and **Sales (X)**.
6. **`Descriptive Stats`** – Summary statistics (Mean, Standard Error, Median, etc.) for `Sales`, `Quantity`, `Discount`, and `Profit`.
7. **`Monthly Growth`** – Tracks total monthly sales and Month-over-Month (MoM) growth percentage starting from April 2024.
8. **`Pivot Summary`** – Cross-tabulation of total sales by **Region** and **Product Category**.
9. **`Dashboard`** – Executive summary highlighting key KPIs and business insights.

---

## 📊 Key Metrics & Insights
* **Total Sales:** `195,217.76`
* **Total Profit:** `68,287.01`
* **Overall Profit Margin:** `34.98%`
* **Highest Sales Region:** **West** (`44,084`)
* **Best Product Category:** **Books** (`47,002`)
* **Best Performing Month:** **September 2024** (`20,534`)
* **Top Customer by Purchase:** `CUST015` (Total Purchase: `11,611.06`, Total Profit: `4,201.59`)
* **Sales Before Discount:** `218,027.19` | **Average Discount:** `9.73%`

---

## 📈 Statistical Analysis Highlights
### 1. Descriptive Statistics
| Metric | Sales | Quantity | Discount | Profit |
| :--- | :---: | :---: | :---: | :---: |
| **Mean** | 976.09 | 10.00 | 0.0973 | 341.44 |
| **Median** | 976.72 | 10 | 0.10 | 332.26 |
| **Standard Error** | 21.16 | 0.40 | 0.0051 | 9.60 |

### 2. Linear Regression (Profit vs. Sales)
* **Multiple R:** `0.7734`
* **R Square ($R^2$):** `0.5982` (~59.8% of the variation in Profit is explained by Sales)
* **Adjusted R Square:** `0.5961`

Video link : https://drive.google.com/file/d/1FK7JpbeIa2s50V1s2_KQihQVW2Vom3Sy/view?usp=sharing

---

## 🚀 How to Use This Workbook
1. Open `EXCEL_PR_2_Analyzer.xlsx` in **Microsoft Excel**.
2. Start at the **`Dashboard`** sheet to view high-level KPIs and key insights.
3. Explore **`Top Customers`**, **`Monthly Growth`**, and **`Pivot Summary`** for detailed breakdowns.
4. Review **`What-If Analysis`**, **`Descriptive Stats`**, and **`Regression`** for statistical modeling and scenario testing.
5. Note: To re-run Regression or Descriptive Statistics, ensure the **Analysis ToolPak** add-in is enabled in Excel (*File → Options → Add-ins*).
