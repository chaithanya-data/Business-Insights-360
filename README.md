# Business Insights 360 | AtliQ Hardware Power BI Project

> An end-to-end Power BI solution that replaces manual Excel reporting with one interactive 5-view dashboard covering **Finance, Sales, Marketing, Supply Chain and Executive** performance.

<img width="898" height="480" alt="Home_view" src="https://github.com/user-attachments/assets/8c492dcf-e43c-460f-9fc9-a96f845acb16" />


## 🎯 Business Problem

AtliQ Hardware (a fictional company) is a consumer electronics company operating in multiple countries. The business is growing rapidly but still relies on **Excel files for analytics**, which are hard to consume and ineffective at generating insights. Because of this lack of analytics, the company suffered **a major loss in Latin America**.

Senior executives decided to invest in a data analytics project to get fast, reliable and consistent insights across the business.

## 🧭 Project Objectives

- Replace scattered Excel reports with a **single source of truth** in Power BI.
- Give each function (Finance, Sales, Marketing, Supply Chain, Executives) its own view with the metrics it cares about.
- Compare performance against **Last Year (LY) and Targets**.
- Surface risks early, such as low forecast accuracy, stock-out / excess-inventory risk and loss-making markets.

## 🗄️ Data Sources & Model

**Source databases (MySQL):**

| Database | Tables |
|---|---|
| `gdb041` | `dim_customer`, `dim_market`, `dim_product`, `fact_sales_monthly`, `fact_forecast_monthly` |
| `gdb056` | `freight_cost`, `gross_price`, `manufacturing_cost`, `post_invoice_deductions`, `pre_invoice_deductions` |

**Additional data I created / imported:**
- `dim_date` table (date, month, fiscal year) built by me
- Excel files: **targets**, **market share**, **operational expenses**
- Custom tables for the **P&L statement visual** and **benchmark figures**
- A large set of **DAX measures** (Net Sales, Gross Margin %, Net Profit %, Forecast Accuracy, Net Error, Absolute Error, etc.)

**Data model:** 

<img width="540" height="478" alt="Screenshot 2026-12-14 185753" src="https://github.com/user-attachments/assets/a81dac51-0444-4953-b3e8-922847420708" />


**Global slicers:** Market, Region, Customer, Fiscal Year, Quarter, YTD / YTG, and **Vs LY / Vs Target** . Every view has page navigation.

---

## 📊 Dashboard Walkthrough

### 1. Home / Navigation
Landing page with navigation to all views, a user manual, a support link, last refresh date and currency note.

### 2. Finance View
<img width="955" height="501" alt="Finance view" src="https://github.com/user-attachments/assets/dc1aedaf-df61-4238-b866-b5f4480b014c" />

- **P&L statement** (Gross Sales → Pre-invoice deductions → Net Invoice Sales → Post-invoice deductions → Net Sales → COGS → Gross Margin → Operational Expenses → Net Profit), with **Benchmark, Change and Change %** columns. Drillable by market, product, region and customer.
- **KPI cards** for Net Sales, Gross Margin % and Net Profit % vs benchmark.
- **Performance over time visual**.
- **Top / Bottom** products and customers.

### 3. Sales View
<img width="1033" height="499" alt="Sales view" src="https://github.com/user-attachments/assets/2c8beca7-7e5c-446c-8906-b2ddd62477a8" />

- **Customer performance:** Net Sales, Gross Margin $, GM %.
- **Product performance** by segment.
- **Performance matrix:** Net Sales vs GM % benchmark by market and customer, with a target-gap tolerance slider.
- **Unit economics doughnuts:** Net Sales vs Pre/Post-invoice deductions, and COGS vs Gross Margin.

### 4. Marketing View
<img width="942" height="491" alt="Marketing view" src="https://github.com/user-attachments/assets/72da06e8-409a-480e-a1c0-f59e7ff3dfd1" />

- **Product performance** with Net Sales, GM, GM %, Net Profit and NP %.
- **Region / Market / Customer performance** table.
- **Performance matrix** with a **GM % / NP % toggle**.
- **Unit economics** doughnut plus a waterfall-style view of Gross Margin → Operational Expenses → Net Profit.

### 5. Supply Chain View
<img width="912" height="477" alt="Supply_chain view" src="https://github.com/user-attachments/assets/8e3210fe-d60d-4bb1-b3f2-42b85dd332c2" />

- **KPI cards:** Forecast Accuracy, Net Error, Absolute Error, each vs last year.
- **Key metrics by customer and by product:** FA %, FA LY %, Net Error, Net Error %, **Risk flag** (EI = Excess Inventory, OOS = Out of Stock).
- **Accuracy / Net Error trend** over time.

### 6. Executive View
<img width="940" height="495" alt="Executive view" src="https://github.com/user-attachments/assets/54a5109d-9f7c-45cd-a88d-bd98e0cdc030" />

- **KPI cards:** Net Sales, GM %, Net Profit %, Forecast Accuracy (with benchmarks).
- **Key insights by sub-zone:** Net Sales, revenue contribution, GM %, AtliQ market share %, NP %, Net Error %, Risk, with conditional formatting on GM variance.
- **Ribbon chart:** PC market share of AtliQ vs competitors.
- **Doughnuts:** revenue by division and by channel.
- **Yearly trend:** Revenue, GM %, NP %, PC market share %.
- **Top 5 customers and products** by revenue.

## ✅ Recommendations

- Review and control **operational expenses**, which are the main driver of the negative net profit.
- Renegotiate or optimise **pre/post-invoice discounts** to protect gross margin.
- Improve the **demand forecasting process**, starting with customers and products flagged OOS / EI.
- Reduce dependence on a few large customers.

## 👤 About Me

**Chaithanya Nalla** | Data Analyst
- LinkedIn: [linkedin.com/in/chaithanya-nalla-8181ab32b]
- Email: [chaithanyanalla29@gmail.com]
