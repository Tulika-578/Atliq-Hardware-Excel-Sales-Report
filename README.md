# AtliQ Hardware – Sales & Finance Analytics in Excel

An end-to-end Excel analytics project for **AtliQ Hardware**, a company that sells computer hardware and peripherals (laptops, PCs, keyboards, mice and accessories) to customers across multiple countries. The project turns raw transactional data into interactive **Sales** and **Finance** reports using **Power Query, Power Pivot (Data Model) and DAX**.

---

## 📌 Business Context

AtliQ Hardware sells through three channels:

| Channel | Examples |
|---|---|
| **Retailers** | Amazon, Flipkart, Croma, BestBuy, Reliance Digital, Ebay |
| **Direct (own stores & e-store)** | AtliQ Exclusive, Atliq e Store |
| **Distributors** | Regional distributors in multiple markets |

Management needed a single, refreshable view of **customer performance**, **market performance against targets**, and **profitability (P&L)** that could be filtered by region, market, division and customer.

---

## 🎯 Objectives

1. Build a clean, refreshable data pipeline from raw files to reports.
2. Create a star-schema data model with proper relationships.
3. Write reusable DAX measures for sales, cost and margin KPIs.
4. Deliver interactive reports that answer key business questions with slicers and filters.

---

## 🛠️ Tools & Techniques

| Area | What was used |
|---|---|
| **Power Query (M)** | Importing raw data, cleaning, data-type fixes, merging and appending tables, creating a fiscal date table |
| **Power Pivot / Data Model** | Star schema with fact and dimension tables, one-to-many relationships |
| **DAX** | Measures for Net Sales, COGS, Gross Margin, GM %, YoY growth and target variance |
| **Excel features** | Pivot tables from the Data Model, slicers/filters, conditional formatting (heatmaps, icon sets), custom number formats |

### Data Model (Star Schema)

```
                 dim_customer
                      │
 dim_date ── fact_sales_monthly ── dim_product
                      │
                 dim_market / targets
```

- **Fact tables:** monthly sales (quantity, gross price, freight, manufacturing cost)
- **Dimension tables:** customer, product, market, and a fiscal **date table** (fiscal year starts in **September**)

### Key DAX Measures

```DAX
Net Sales      = SUM ( fact_sales_monthly[net_sales_amount] )
COGS           = SUM ( fact_sales_monthly[total_cogs_amount] )
Gross Margin   = [Net Sales] - [COGS]
GM %           = DIVIDE ( [Gross Margin], [Net Sales] )
Net Sales 2021 = CALCULATE ( [Net Sales], dim_date[fy] = 2021 )
Net Sales 2020 = CALCULATE ( [Net Sales], dim_date[fy] = 2020 )
21 vs 20 %     = DIVIDE ( [Net Sales 2021], [Net Sales 2020] )
Target Var     = [Net Sales 2021] - [Target 2021]
Target Ach %   = DIVIDE ( [Net Sales 2021], [Target 2021] )
```

> Column names above are representative; adjust them to match the model in the workbook.

---

## 📊 Reports

### 1️⃣ Sales Report – Customer Performance
- Customer-wise **Net Sales for FY 2019, 2020 and 2021**
- **2021 vs 2020** growth comparison
- **Heatmap** conditional formatting to spot strong and weak accounts
- Filters for **Region, Market and Division**

### 2️⃣ Sales Report – Market Performance vs Target
- Country-wise net sales trend
- **2021 Target vs Actual** with positive/negative variance
- **Target achievement %** with visual indicators

### 3️⃣ Finance Report – P&L by Fiscal Years
- **Net Sales, COGS, Gross Margin and GM %** for FY 2019–2021
- 2021 vs 2020 change
- Filters for Region, Market, Customer and Division

### 4️⃣ Finance Report – P&L by Fiscal Months
- Monthly P&L from **September to August** (fiscal calendar)
- Grouped by **quarters (Q1–Q4)**
- Fiscal-year selector to compare any year

---

## 📈 Key Insights (all values in USD)

| Metric | FY 2019 | FY 2020 | FY 2021 |
|---|---|---|---|
| **Net Sales** | 87.5 M | 196.7 M | 598.9 M |
| **COGS** | 51.2 M | 123.4 M | 380.7 M |
| **Gross Margin** | 36.2 M | 73.3 M | 218.2 M |
| **GM %** | 41.4 % | 37.3 % | 36.4 % |

- **Rapid growth:** Net sales grew about **3x in FY 2021** over FY 2020, and about **6.8x** over two years.
- **Margin pressure:** GM % fell from **41.4% to 36.4%**, so costs grew faster than revenue. This is a clear area for pricing or cost review.
- **Customer concentration:** **Amazon** (~82 M), **AtliQ Exclusive** (~61 M) and **Atliq e Store** (~53 M) are the top three accounts and make up about a third of FY 2021 sales.
- **Broad-based growth:** Most of the ~70 customers grew **2.5x–4x** in FY 2021, and several smaller accounts grew even faster.
- **Seasonality:** Monthly P&L shows sales peaking in **Q1–Q2 (Oct–Dec)**, in line with the festive and holiday season.

---

## 📁 Repository Structure

```
├── README.md
├── Sales Report -Sales View.pdf                 # Customer & market performance reports
├── P& L Month Wise Breakup-Finance View.pdf     # P&L by fiscal years and months
└── PPT For Excel Final Project.pptx             # Project presentation
```

---

## ▶️ How to View

1. Open **Sales Report -Sales View.pdf** for the customer and market performance reports.
2. Open **P& L Month Wise Breakup-Finance View.pdf** for the finance (P&L) reports.
3. Open **PPT For Excel Final Project.pptx** for the project walkthrough and business context.

> The original Excel workbooks (with the full Power Pivot data model) are not included because of their size.

---

## 💡 Skills Demonstrated

- Data cleaning and transformation with **Power Query**
- **Data modeling** with a star schema in **Power Pivot**
- Writing **DAX** measures for business KPIs
- Building **interactive, filter-driven reports** in Excel
- Translating numbers into **business insights** for decision-makers

---

## 🙋 About Me

Data Analyst skilled in **Excel, Power Query, Power Pivot, DAX and Power BI**.
Feel free to connect on LinkedIn or reach out with feedback!
