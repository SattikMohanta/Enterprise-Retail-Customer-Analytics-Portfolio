# 📊 Enterprise Retail & Customer Analytics Portfolio — Consolidated Tableau Suite

> **Role:** Associate Business Analyst / Insight Analyst  
> **Architecture:** 11 Source Tableau Workbooks → **4 Verified Consolidated `.twbx` Suites**  
> **Zero-Error Guarantee:** Every consolidated `.twbx` passes strict ZIP integrity, Tableau 18.1 XML schema (`D2E8DA72`-free), `ns0:` namespace hygiene, parent-child corpus validation, and edge-to-edge `layout-flow` (`sizing-mode="automatic"`) checks.
**Case study for:** Hearthstone Supply Co.
**Company Brief:** a mid-market B2B/B2C workspace and office-outfitting supplier handling furniture, technology, and everyday supplies across four US regions—and consolidated 11 disconnected Tableau views into a unified 4-Hub Decision Suite.

---
<!-- BI, Data & Analytics -->
![Tableau](https://img.shields.io/badge/Tableau-Desktop%20%26%20Public-E97627?style=for-the-badge&logo=tableau&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-DAX%20%26%20Star%20Schema-F2C811?style=for-the-badge)
![SQL](https://img.shields.io/badge/SQL-Data%20Modeling%20%26%20KPIs-336791?style=for-the-badge)
![MySQL](https://img.shields.io/badge/MySQL-Relational%20Schema-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-VLOOKUP%20%7C%20Pivot%20%7C%20Slicers-217346?style=for-the-badge)

<!-- Agile, Diagramming & BA Methodology -->
![JIRA](https://img.shields.io/badge/JIRA-Epics%20%26%20User%20Stories-0052CC?style=for-the-badge&logo=jira&logoColor=white)
![Miro](https://img.shields.io/badge/Miro-State%20%26%20Wireframes-FFD02F?style=for-the-badge&logo=miro&logoColor=black)
![XMind](https://img.shields.io/badge/XMind-Fishbone%20Root%20Cause-E54D42?style=for-the-badge)
![BABOK](https://img.shields.io/badge/Framework-BABOK%20%7C%20BACCM-0A66C2?style=for-the-badge)
![Modeling](https://img.shields.io/badge/Modeling-UML%20%7C%20ER%20%7C%20DFD%20%7C%20BPMN-1E293B?style=for-the-badge)

## 🔗 Portfolio Hub Navigation (Interlinked Repositories & Tracks)

| Hub | Focus & Executive Stakeholder | Consolidated Tableau Deliverable | Visual Snapshot | Source Workbooks Merged |
| :--- | :--- | :--- | :--- | :--- |
| **[Repo 0: Flagship Scorecard](./README.md)** | **Regional Sales & Category Mix (`East` vs. `Central`)**<br>Quarterly Board Review | [`Tableau_Project_Sattik_Mohanta_Final_cut.twbx`](./Tableau_Project_Sattik_Mohanta_Final_cut.twbx)<br>[White Theme Variant](./Tableau_Project_Sattik_Mohanta_White_Refined.twbx) | [consolidated_dashboard_snapshot.png](./consolidated_dashboard_snapshot.png) | `Comparison of Region Based on Sales.twbx` |
| **[Hub 1: LEP 1](#-hub-1-lep-1--product-pricing-dynamic-parameter-explorer--cross-db-blend)** | **Product Pricing, Margin Mix & Cross-DB Blend**<br>*Mike Goodman, Head of Product Management* | [`LEP1_Product_Pricing_Dynamic_Consolidated.twbx`](./LEP1_Product_Pricing_Dynamic_Consolidated.twbx) | [lep1_product_pricing_consolidated.png](./lep1_product_pricing_consolidated.png) | `Product Analysis & Customer Analysis (Multi-Sheet Lab).twbx` • `Sub Category Analysis.twbx` • `Dynamic Dimension & Measures.twbx` • `Standalone Module--Cross-DB Data Blending (Complements Pricing).twbx` |
| **[Hub 2: LEP 2](#-hub-2-lep-2--customer-economics-return-risk-audit--parameter-benchmarking)** | **Customer Economics, Returns & Manager Audit**<br>*Head of Sales* | [`LEP2_Customer_Returns_Benchmarking_Consolidated.twbx`](./LEP2_Customer_Returns_Benchmarking_Consolidated.twbx) | [lep2_customer_returns_consolidated.png](./lep2_customer_returns_consolidated.png) | `Regional Returns & Manager Audit.twbx` • `Product Analysis & Customer Analysis (Multi-Sheet Lab).twbx` (Customer views) • `Sales Dashboard (Forecasting) + (Sets).twbx` (`FILTER `) • `Customer Analysis (Regional Benchmarking).twbx` |
| **[Hub 3: LEP 3](#-hub-3-lep-3--executive-sales-command-center-forecasting--dual-region-scorecard)** | **Executive Sales, Forecasting & Clustering**<br>*Natalie Mounier, CEO* | [`LEP3_Executive_Sales_Forecast_Consolidated.twbx`](./LEP3_Executive_Sales_Forecast_Consolidated.twbx) | [lep3_executive_sales_forecast_consolidated.png](./lep3_executive_sales_forecast_consolidated.png) | `Sales Dashboard (Core Match) + Bonus Clustering Lab.twbx` • `Sales Dashboard (Forecasting) + (Sets).twbx` • `Customer Analysis (Dual-Region Executive View).twbx` |
| **[Hub 4: Standalone](#-hub-4-standalone-module--chicago-6-month-store-pantry-scorecard)** | **Local Store 6-Month Category Mix (Jan–Jun)**<br>Regional Store Operations | [`Chicago_6M_Retail_Polished.twbx`](./Chicago_6M_Retail_Polished.twbx) | [chicago_6m_portfolio_consolidated.png](./chicago_6m_portfolio_consolidated.png) | `Sales for Chicago for last six months.twbx` |

---

## 🎯 Hub 1 (LEP 1): 📦 Product Pricing, Margin Mix & Cross-DB Costing (Product Studio + Dynamic Explorer)

### 📖 Story
- **Challenge:** Head of Product Management **Mike Goodman** needed to verify whether product SKUs across Categories and Sub-Categories were priced to balance revenue scale with sustainable `Profit Ratio`, while supporting interactive dimension/measure switching and unified pricing visibility across disconnected MS Access vendor tables and Excel customer sheets.
- **Action:** I consolidated 4 overlapping workbooks into `LEP1_Product_Pricing_Dynamic_Consolidated.twbx` (8 sheets, **2 Dark-Slate Dashboards**):
  1. **Page 1 (`LEP 1 - Product Pricing & Mix Studio`):** Combines `Scatter plot` (`SUM(Sales)` vs. `SUM(Profit)` across `Region`/`State` with `Product Name` SKU detail and `Category` color), `SUB CAT ANALYSIS` (`Region` × `Year` × `Sub-Category` matrix), `TOP & BOTTOM` (`Top 2 Sub-Category (group)` ∪ `Bottom 2 Sub-Category (group)` combined Set `[Set 1]`), and `US SALES PIE`.
  2. **Page 2 (`LEP 1B - Dynamic Explorer & Cross-DB Blend`):** Combines `Dynamic Dimension & Measures` (parameter controls `1..3` for Dimension & Measure), `Sales by Month and Category`, `Developing and the Emerging States`, and `Vendor Item Price Blend` (blending `CUSTOMER ANALYSIS.xlsx` `[CATEGORY$]` with `Sales_inventory_analysis.accdb` `[Category] ⋈ [Vendor_fact]` on `CATEGORY_NAME` across 11 verified categories: *Laptops, Cell Phones & Accessories, Cameras, Tablets, Condiments, Sauces and Spices, Beverages, Snacks & Cookies, Produce, Fresh Food, Women, Men*).
- **Result:** Replaced fragmented labs and redundant extracts (`Sub Category Analysis.twbx` absorbed with 0 redundant hypers) with a single cohesive product pricing workbench.

**Q&&A**
1. Where should leadership set higher regional sales targets, and what drives the gap? (East $678,781 vs. Central $501,240 — a +$177,541 / +35.4% lead driven by +22.6% order volume and +13.3% higher AOV $484 vs. $427.)
2. Which U.S. states generate true net profit vs. hidden losses? (Answered once cumulative running profit distortion is fixed to true state SUM(Profit).)
3. How concentrated is regional revenue across top product lines? (Top 4 sub-categories drive 49.3% of East sales and 52.0% of Central sales—showing high concentration risk.)
4. What is our projected monthly revenue trajectory with 95% confidence bounds, and where do Q4 peaks inflate growth assumptions?

### 🛠️ Engineering Fixes & QA Upgrades in `LEP1_Product_Pricing_Dynamic_Consolidated.twbx`
| Issue in Original Files | Technical Fix Implemented | Business Impact |
| :--- | :--- | :--- |
| **Broken `[States with 100+ Customers]` Set (`Dynamic Dimension & Measures.twbx`)** | Changed Set level from `[Customer Name]` and `COUNT([Category]) >= 100` to `level="[State]"` and `COUNTD([Customer Name]) >= 100`. | Correctly separates **Developing States (`SUM([Sales])*1.3`)** from **Emerging States (`100 * AVG({ INCLUDE [Customer Name]: SUM([Sales]) })`)**. |
| **Missing Median Reference Lines (`Scatter plot`)** | Added `<reference-line formula="median">` on both `sum:Sales:qk` and `sum:Profit:qk` axes inside `<pane>` (strictly before `<style>`). | Splits SKUs into crisp 4-quadrant performance zones ("Stars" vs. "Margin Leaks"). |
| **Distorted `SUM(V_Item_Price)` in Cross-DB Blend** | Added calculated field `[Avg Vendor Item Price] = AVG([V_Item_Price])` while preserving live `<datasource-relationships>`. | Prevents high-SKU categories from exaggerating unit item prices. |

### 🧩 Missing Data Points (Product & Pricing)
- **MSRP / List Price & Unit COGS Breakdown:** Needed alongside `Discount` and `Profit` to model true **Price Elasticity** and discount-erosion waterfalls.
- **Inventory Stock & Stockout Days:** Separates low demand in Bottom-2 sub-categories (*Labels*, *Fasteners*) from stockout bottlenecks.

> ⬅️ **Cross-Link:** Inspect how Bottom-2 sub-categories perform regionally in [Repo 0 (`East` vs. `Central`)](./README.md), or audit customer return drag in [Hub 2 (LEP 2)](#-hub-2-lep-2--customer-economics-return-risk-audit--parameter-benchmarking).


---

## 👥 Hub 2 (LEP 2): 👥 Customer Retention, Return Risk & Store Ops (Customer & Return Audit + Chicago 6M)

- **Challenge:** The **Head of Sales** needed to understand customer purchase frequency, isolate repeat high-return customers, trace return volume to State & Regional Managers, and dynamically benchmark any two geographic regions side-by-side without manually editing filters.
- **Action:** I built `LEP2_Customer_Returns_Benchmarking_Consolidated.twbx` (16 sheets, **2 Dark-Slate Dashboards**):
  1. **Page 1 (`LEP 2 - Customer Retention & Return-Risk Audit`):** Unifies `Histogram` (`{ FIXED [Customer Name]: COUNTD([Order ID]) }` and `Cust Rank = INDEX()`), `PRODUCTS RETURNED` (`COUNTD([Order ID (Returns)]) >= COUNTD([Order ID])/2`), `Returns & Profit by Manager`, and `Manager Audit Breakdown` (joined `Orders` + `People` + `Returns`).
  2. **Page 2 (`LEP 2B - Parameter-Driven Regional Benchmarking`):** Upgrades the 10-sheet regional benchmarking template (`Sheet 1..5(2)`) to responsive `sizing-mode="automatic"` layout-flow with live parameter filtering.
- **Result:** Paired verified return escalation evidence from **`Return Data.csv` (`296` distinct returned `Order ID`s rising monotonically from `53` in 2014 → `61` in 2015 → `77` in 2016 → `105` in 2017; `253` `CA-*` & `43` `US-*`)** with working side-by-side customer & regional scorecards.

***Q&A**
6. Which SKUs are high-revenue, high-margin "Stars" vs. high-revenue "Margin Leaks"? (Answered via Sales & Profit Median Quadrant lines.)
7. How do Top-2 vs. Bottom-2 sub-categories (Labels, Fasteners under 0.5% share) shift across Regions and Years?
8. Which states cross the 100+ customer threshold (Developing at 1.3× goal vs. Emerging volume-adjusted targets) for expansion planning?
9. How do vendor unit item costs compare across 11 product categories when blending procurement (Access) and customer (Excel) tables?


### 🛠️ Engineering Fixes & QA Upgrades in `LEP2_Customer_Returns_Benchmarking_Consolidated.twbx`
| Issue in Original Files | Technical Fix Implemented | Business Impact |
| :--- | :--- | :--- |
| **Unwired `Primary Region` & `Secondary Region` Parameters** | Replaced static `"Central"` / `"East"` filters (and added filters to previously unfiltered `Sheet 1` & `Sheet 5`) with `[Region] = [Parameters].[Primary Region]` and `[Region] = [Parameters].[Secondary Region]`. | Executives can switch any region pair dynamically across all 10 KPI, map, sub-category, and trend panels. |
| **Misleading Filename & Empty Sheet (`Item Price by Category.twbx`)** | Renamed `Sheet 1` → `Returns & Profit by Manager`, `Sheet 2` → `Manager Audit Breakdown`, and removed empty `Sheet 3`. | Eliminates stakeholder confusion and surfaces Regional Manager accountability immediately. |
| **Rigid `1366×768` Fixed Dashboard** | Migrated to responsive edge-to-edge `layout-flow` (`sizing-mode="automatic"`) with Dark-Slate header banding. | Zero collapsed cards or white row-header leaks across laptop/monitor resolutions. |

### 💡 Analyst Caution & Missing Data Points (Customer & Returns)
- **Small-Sample Return Bias:** Condition `COUNTD([Order ID (Returns)]) >= COUNTD([Order ID])/2` treats a `1/1` (`100%`) one-time returner identically to a `5/10` (`50%`) serial returner. In production SQL/Tableau, add a volume guard: `COUNTD([Order ID]) >= 3` sorted by **Returned Sales ($)**.
- **Join Integrity (`Orders ⋈ People`):** Changing the `People` inner join to a Left Join guarantees unmapped regions are never silently dropped.
- **Missing Fields:** Return reason codes (defective, late delivery, sizing/wrong item), reverse-logistics shipping cost, and customer acquisition date (`CAC` / `LTV` cohorts).

> ➡️ **Cross-Link:** Compare `East ($678,781)` vs. `Central ($501,240)` deep-dive metrics in [Repo 0](./README.md) or review `South` vs. `West` quarterly performance in [Hub 3 (LEP 3)](#-hub-3-lep-3--executive-sales-command-center-forecasting--dual-region-scorecard).

---

## 📈 Hub 3 (LEP 3): 📈 Executive Sales, Regional Benchmarking & Forecasting (Sales Command Center + East vs. Central Flagship)

### 📖 Story
- **Challenge:** CEO **Natalie Mounier** needed a quarterly Board of Directors executive view covering state profitability, category/sub-category margin balance, forward monthly revenue forecasting, multi-region head-to-head benchmarking, and global demographic context.
- **Action:** Consolidated 3 executive & forecasting workbooks into `LEP3_Executive_Sales_Forecast_Consolidated.twbx` (12 sheets, **3 Dark-Slate Dashboards**):
  1. **Page 1 (`LEP 3 - Executive Sales & Forecasting`):** State Profit map, `Region and State analysis` (`Sales`, `Profit`, `Profit Ratio`), `Sales and Profit by Subcategory` dual-axis view, `Monthly Sales trend (R^2 & p value)` (`auto-season` forecast with `95%` confidence band + average reference line), and `Sales by Sub-Category (Grouping, set, alias)`, connected via interactive `Action_Exec_Highlight` brushing.
  2. **Page 2 (`LEP 3B - Dual-Region Scorecard (South vs West)`):** Contrasts **Primary (`South`)** vs. **Secondary (`West`)** KPIs (`Avg Sales`, `Profit Ratio`, `Returns`), State maps, and Quarterly Sales trends—directly complementing Flagship `East` vs. `Central` (`$678,781` vs. `$501,240`, `+35.4%`).
  3. **Page 3 (`LEP 3C - Global Demographic Clustering`):** Isolates the bonus `World_Indicators` K-Means `[Country (clusters)]` & `Tourism Per Capita = SUM([Tourism Outbound])/SUM([Population Total])` view cleanly away from retail P&L sheets.

**Q&A**
10. Are returns escalating year-over-year, and which Regional Managers/States face the highest return-to-profit drag? (Returns nearly doubled from 53 in 2014 to 105 in 2017 across 296 audited orders.)
11. How concentrated are repeat purchases ({FIXED Customer: COUNTD(Order)}), and which accounts return ≥50% of orders? (With analyst guardrails against 1/1 = 100% small-sample bias.)
12. How do any two U.S. regions compare dynamically head-to-head when executives switch region parameters live?
13. In local store operations (Chicago 6M), which of the 12 Product Codes (HHC–PC) sustain cumulative revenue share across Jan–Jun?

### 🛠️ Engineering Fixes & QA Upgrades in `LEP3_Executive_Sales_Forecast_Consolidated.twbx`
| Issue in Original Files | Technical Fix Implemented | Business Impact |
| :--- | :--- | :--- |
| **`[cum:sum:Profit:qk]` Running-Total Bug (`Profit by State`)** | Replaced cumulative table calculation (`CumTotal` across `State`) with true `[sum:Profit:qk]` on Color & Size (`orange_blue_diverging_10_0`). | Unprofitable states show true red/orange intensity instead of being masked by running sums of prior states. |
| **Duplicate Worksheet Naming (`Simplilearn sales project type 2`)** | Renamed `Qtr wise Sales -primary region (2)` → `Qtr wise Sales - Secondary Region`. | Prevents misreading West quarterly charts as Primary (South) metrics. |
| **Missing Interactive Brushing** | Added `<action name="[Action_Exec_Highlight]">` (`on-select`, auto-clear) across `LEP 3 - Executive Sales & Forecasting`. | Selecting a region highlights correlated state/category performance instantly. |

### 💡 Analyst Caution & Missing Data Points (Executive Sales)
- **Exponential Trendline Overfit (`fit="exp"`):** Holiday Q4 spikes inflate exponential slopes; benchmark with a linear or seasonally adjusted YoY growth curve.
- **Missing Board Data:** Regional sales quotas/targets (to render target attainment bullet charts), marketing/promo calendar, and sales rep headcount.

---

## 🏪 Hub 4 (in case treated as Standalone): Chicago 6-Month Store Pantry Scorecard & Portfolio Map

- **Workbook:** [`Chicago_6M_Retail_Polished.twbx`](./Chicago_6M_Retail_Polished.twbx) (8 sheets → **2 Dark-Slate Dashboards**)
- **Scope:** Local store category revenue & cumulative Pareto mix across `12` verified Product Codes (`HHC`, `FH`, `BFI`, `FR`, `TAC`, `PS`, `BC`, `SN`, `HS`, `SSS`, `TAF`, `PC`) and 6 monthly tabs (`JAN` through `JUN`).
- **Enhancement:** Migrated loose floating zones to responsive `layout-flow` tiling on Page 1 (`Nested Sum Sales Bar` + `Nested % sum of total`) and exposed the 6 previously dashboard-hidden monthly tabs cleanly on **Page 2 (`Chicago 6M - Monthly Performance Grid`)**.

---

## 
**LEP 1 — Product Pricing, Dynamic Explorer & Cross-DB Blend**

Workbook: LEP1_Product_Pricing_Dynamic_Consolidated.twbx (8 sheets • 2 dashboards • 7 .hyper extracts)
Snapshot: lep1_product_pricing_consolidated.png
Sources Consolidated: Product Analysis & Customer Analysis (Multi-Sheet Lab).twbx (Product sheets) + Sub Category Analysis.twbx (deduplicated) + Dynamic Dimension & Measures.twbx + Standalone Module--Cross-DB Data Blending (Complements Pricing).twbx

Fixes Applied: 

Fixed [States with 100+ Customers] Set from level="[Customer Name]" + COUNT([Category]) >= 100 → level="[State]" + COUNTD([Customer Name]) >= 100 so Sales Goal accurately splits Developing vs. Emerging States.

Added <reference-line formula="median"> on both Sales and Profit axes of Scatter plot.

Added [Avg Vendor Item Price] = AVG([V_Item_Price]) to Vendor Item Price Blend while preserving <datasource-relationships> across the 11 blended categories.

**LEP 2 — Customer Economics, Return-Risk Audit & Parameter Benchmarking**

Workbook: LEP2_Customer_Returns_Benchmarking_Consolidated.twbx (16 sheets • 2 dashboards • 5 .hyper extracts)
Snapshot: lep2_customer_returns_consolidated.png
Sources Consolidated: Regional Returns & Manager Audit.twbx (Item Price by Category.twbx) + Product Analysis & Customer Analysis (Histogram, PRODUCTS RETURNED) + Sales Dashboard (Forecasting) + (Sets).twbx (FILTER) + Customer Analysis (Regional Benchmarking).twbx (Comparison of Region Based on Sales..twbx)

Fixes Applied: 

Wired [Region] = [Parameters].[Primary Region] and [Region] = [Parameters].[Secondary Region] condition filters across all 10 regional benchmarking sheets (Sheet 1..Sheet 5 (2)), eliminating static hardcoded "Central" / "East" locks.
Renamed Sheet 1 → Returns & Profit by Manager, Sheet 2 → Manager Audit Breakdown, and removed empty Sheet 3.
Converted the rigid 1366×768 fixed layout to responsive layout-flow (sizing-mode="automatic"), paired with verified Return Data.csv counts (296 returned Order IDs: 53 in 2014 → 61 in 2015 → 77 in 2016 → 105 in 2017).

**LEP 3 — Executive Sales Command Center, Forecasting & Dual-Region Scorecard**

- Workbook: LEP3_Executive_Sales_Forecast_Consolidated.twbx (12 sheets • 3 dashboards • 4 .hyper extracts)
Snapshot: lep3_executive_sales_forecast_consolidated.png
- Sources Consolidated: Sales Dashboard (Core Match) + Bonus Clustering Lab.twbx (Dashboard Sales.twbx) + Sales Dashboard (Forecasting) + (Sets).twbx (Monthly Sales trend.twbx) + Customer Analysis (Dual-Region Executive View).twbx (Simplilearn sales project type 2.twbx)
Fixes Applied: 
Fixed Profit by State map color/size encoding by replacing the distorting cumulative running sum ([cum:sum:Profit:qk]) with true state net profit ([sum:Profit:qk], orange_blue_diverging_10_0).
Renamed Qtr wise Sales -primary region (2) → Qtr wise Sales - Secondary Region, added interactive Action_Exec_Highlight brushing on Page 1, and isolated World_Indicators K-Means clustering onto dedicated Page 3.

**Standalone Module — Chicago 6-Month Store Pantry Scorecard & Portfolio Map**
Workbook: Chicago_6M_Retail_Polished.twbx (8 sheets • 2 dashboards • 1 .hyper extract)
Snapshot: chicago_6m_portfolio_consolidated.png


TL:DR
Most retail dashboards are built to make leadership feel good about top-line growth. The good ones make leadership slightly uncomfortable before the quarter closes.

I recently audited a representative 4-year transactional sample extract from Hearthstone Supply Co.(a mid-market B2B/B2C workspace and office-outfitting supplier handling furniture, technology, and everyday supplies across four US regions), and consolidated into a unified Decision Suite.
At the headline level, the business looked healthy (12.5% blended margin). The real story started when I fixed the silent logic bugs hiding inside the workbooks and looked at what was actually driving the P&L:
Growth without pricing discipline is just margin erosion. In the flagship $1.18M East vs. Central benchmark, East ($678.8K) leads Central ($501.2K) with a +13.6% higher average order value ($484 vs. $427) and nearly double the profit margin (13.5% vs. 7.9%). The gap isn’t demand—Central is discounting an average of 24% vs. East’s 14.5%.
A few bad actors drag the entire portfolio. Fixing a cumulative running-total map distortion exposed Texas, Ohio, Pennsylvania, and Illinois losing $70.9K combined on 32%–39% average discounts. With ~50% of revenue concentrated in the Top-4 categories, re-scoping broken threshold sets ([Customer] → [State]), layering median sales/profit quadrants, and blending MS Access + Excel vendor costing across 11 categories isolated exactly which SKUs (Tables and Bookcases) are underwater.
Return drag is quietly accelerating. Auditing 296 returned orders uncovered a ~2× jump in annual returns over the 4-year window—putting $180.5K in booked sales at risk, with nearly 60% concentrated in the West region alone. I paired that attribution with regional manager accountability, a monthly 95% CI forecast, and a 6-month Jan–Jun store Pareto view to pinpoint where to intervene first.
For a CFO, headline revenue without return-adjusted margin is fiction. For a VP of Sales, it’s a clear case to cap discretionary discounting in Central and kill loss-leading promo tiers on Tables. For Regional Ops, it’s a single territory to audit before chasing next year’s quota.
Pretty charts are easy to publish. Finding the leak inside a messy extract before the board meeting is the actual job.
🔗 Explore the Suite & audit notes: https://me-l.co/wrf9jb2b
In your experience, what’s harder to fix—a bad pricing policy everyone knows about, or a silent calculation bug nobody caught until the review?
#BusinessAnalysis #DataAnalytics #Tableau #BusinessIntelligence #RetailAnalytics #PricingStrategy

