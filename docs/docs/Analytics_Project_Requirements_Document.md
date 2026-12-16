# E-Commerce Sales & Customer Analysis

## Analytics Project Requirements Document

Prepared by Tanushree Verma  |  Version 1.0  |  Draft

End-to-end data analytics portfolio project • Retail and e-commerce • Excel, PostgreSQL and Power BI

## 1. Project overview

Transform historical retail transactions into actionable insights for a simulated retail management team. The project evaluates sales, product demand, customer purchasing behaviour, geographical performance and returns. It is a portfolio exercise, not a commissioned engagement.

## 2. Business problem statement

The online retail business needs to understand its sales performance, customer purchasing behaviour, product demand, geographical revenue distribution, and order cancellations to identify growth opportunities and support data-driven business decisions.

## 3. Business objectives

| Area | Objective |
| --- | --- |
| Sales | Evaluate revenue, order volume and trends. |
| Products | Identify demand, product performance and bundling opportunities. |
| Customers | Understand spending, frequency, repeat purchasing and segments. |
| Geography | Assess domestic and international markets. |
| Returns | Quantify cancellations and their financial impact. |

## 4. Dataset description

Source: UCI Online Retail dataset — https://archive.ics.uci.edu/dataset/352/online+retail

UK-based non-store online retailer selling all-occasion gifts; many customers are wholesalers. Coverage: 1 December 2010 to 9 December 2011. Reported size: 541,909 records and eight fields. Currency: GBP (£). Each row represents a transaction line, not necessarily an entire order.

| Field | Proposed type | Analytical use |
| --- | --- | --- |
| InvoiceNo | Text | Order identification; cancellation indicator |
| StockCode | Text | Product identification and demand |
| Description | Text | Product label |
| Quantity | Integer | Units and negative adjustments |
| InvoiceDate | Timestamp | Time trends |
| UnitPrice | Decimal | Unit price and revenue |
| CustomerID | Nullable text | Identified customers and repeat purchases |
| Country | Text | Market analysis |

The UCI dataset description reports no missing values; this must be verified against the downloaded workbook. InvoiceNo is not a unique line-item key. Product-code consistency and candidate keys must be assessed.

## 5. Project scope

In scope: historical data profiling, cleaning, Excel exploration, SQL analysis, customer segmentation (RFM), product co-purchase analysis, Power BI reporting and evidence-based recommendations. Out of scope: profit estimation, causal attribution, live systems, predictive modelling and inventory balance estimation.

## 6. Business questions

The following 29 business questions define the core analytical requirements. Questions involving cancellation linkage or seasonality are conditional on data adequacy.

### A. Sales & revenue

| ID | Business question |
| --- | --- |
| S01 | What is the total sales revenue? |
| S02 | How many orders were placed? |
| S03 | How many units were sold? |
| S04 | What is the average order value? |
| S05 | How does revenue change month over month? |
| S06 | Which months generate the highest and lowest revenue? |
| S07 | Are there seasonal patterns in sales? |

Business benefit: Sales planning, demand planning and promotion scheduling.

### B. Product performance

| ID | Business question |
| --- | --- |
| P01 | Which are the top 10 products by quantity sold? |
| P02 | Which products generate the highest revenue? |
| P03 | Which products have the lowest recorded sales? |
| P04 | Which products are frequently purchased together? |
| P05 | Which products have the highest return or cancellation quantities? |

Business benefit: Inventory planning, promotions and product bundling.

### C. Customer behaviour

| ID | Business question |
| --- | --- |
| C01 | How many identifiable unique customers are there? |
| C02 | Who are the top customers by revenue? |
| C03 | How frequently do customers place orders? |
| C04 | How many customers are repeat purchasers? |
| C05 | What is the repeat customer rate? |
| C06 | What is the average customer spending? |
| C07 | Can customers be segmented using RFM analysis? |

Business benefit: Retention, targeted marketing and loyalty programmes.

RFM = Recency, Frequency and Monetary Value; rule-based segmentation does not require machine learning.

## 6. Business questions (continued)

### D. Geographical analysis

| ID | Business question |
| --- | --- |
| G01 | Which countries generate the highest revenue? |
| G02 | Which countries have the most identifiable customers? |
| G03 | Which countries place the most orders? |
| G04 | What percentage of revenue comes from the UK? |
| G05 | Which international markets demonstrate strong sales performance? |

Business benefit: International marketing and market expansion decisions.

### E. Returns & cancellations

| ID | Business question |
| --- | --- |
| R01 | How many orders were cancelled? |
| R02 | What is the cancellation rate? |
| R03 | Which products have the highest recorded returns? |
| R04 | Which countries have the highest cancellation rates? |
| R05 | What is the monetary value associated with returns and cancellations? |

Business benefit: Investigate operational issues and opportunities to reduce returns.

Supplementary analytical requirements: compare country-level AOV, international revenue contribution, individual customer AOV, and the proportion of gross revenue reversed by returns.

## 7. KPI definitions

Provisional calculation rules. Use consistent valid transaction classifications and filter context across Excel, SQL and Power BI. Revenue is expressed in GBP; order counts use distinct purchase invoices.

| Metric | Calculation / definition |
| --- | --- |
| Line amount | Quantity × UnitPrice |
| Gross sales revenue | Sum of valid positive purchase line amounts |
| Return value | Absolute sum of valid negative return amounts |
| Net sales revenue | Gross sales revenue − return value |
| Total purchase orders | Distinct valid purchase InvoiceNo values |
| Gross units sold | Sum of valid positive purchase quantities |
| Net units sold | Gross units less valid returned units |
| Gross AOV | (Gross sales revenue / purchase orders) |
| UPT | (Gross units sold / purchase orders) |
| MoM revenue growth | ((Current month net revenue − previous month net revenue) / previous month net revenue) × 100 |
| Revenue return rate | (Return value / gross sales revenue) × 100 |
| Cancellation rate | (Distinct original purchase orders with linked cancellations / purchase orders) × 100; only if linkage is reliable |

Return and cancellation records must not be double counted. If original orders cannot be linked, report distinct cancellation invoices separately and label any invoice-based proxy explicitly. Undefined ratios (zero denominator) should be blank or not applicable.

## 7. KPI definitions (continued)

| Metric | Calculation / definition |
| --- | --- |
| Unique customers | Distinct non-missing CustomerID values on valid purchases |
| Repeat customers | Identified customers with more than one distinct purchase order |
| Repeat customer rate | (Repeat customers / identified purchasing customers) × 100 |
| Customer spending | Sum of valid purchase amounts per identified customer; label gross basis |
| Average customer spending | (Gross revenue from identified customers / identified purchasing customers) |
| Customer AOV | (Customer gross purchase revenue / customer purchase orders) |
| Purchase frequency | Distinct purchase orders per identified customer |
| RFM | Days since last purchase at a documented reference date; distinct purchase orders; gross purchase spending |
| Country revenue share | (Country net revenue / total net revenue) × 100 |
| International revenue share | (Non-UK net revenue / total net revenue) × 100 |
| Country AOV | (Country gross sales revenue / country purchase orders) |
| Product demand / revenue | Gross units or gross sales grouped by StockCode |
| Co-purchase frequency | Distinct valid purchase invoices containing both products |
| Product return quantity | Absolute valid returned units grouped by StockCode |

Use complete comparable months for trend comparisons; December 2011 is partial. One year of data can suggest seasonal patterns but cannot establish recurring annual seasonality. Repeat purchase rate is not a direct measure of long-term retention.

## 8. Data quality requirements

| Check | Required action |
| --- | --- |
| Raw preservation | Keep original file unchanged in data/raw; create a working copy and log transformations. |
| Completeness | Profile blanks by field. Retain otherwise valid anonymous transactions for sales; exclude missing IDs from customer metrics. |
| Duplicates | Investigate exact duplicates and repeated invoice/product combinations before removal. |
| Validity | Check date parsing, numeric values, zero/negative prices and quantities, cancellation indicators and non-product adjustments. |
| Consistency | Check product codes/descriptions, customer IDs and country labels. Preserve alphanumeric identifiers. |
| Reconciliation | Record input/output row counts, exclusions, adjustments and revenue totals; avoid unexplained losses. |

## 9. Technology stack

| Tool | Role |
| --- | --- |
| Microsoft Excel | Profiling, cleaning, preparation and preliminary analysis |
| PostgreSQL / pgAdmin | Structured storage, querying and advanced business analysis |
| Power BI | Data modelling, DAX and interactive reporting |
| GitHub | Versioned project files and portfolio documentation |

## 10. Project methodology

Business understanding → problem statement → business questions → KPI definitions → dataset understanding → data quality assessment → Excel cleaning and analysis → PostgreSQL business analysis → Power BI dashboard → insights and recommendations → GitHub and LinkedIn showcase.

## 11. Expected deliverables

| Location | Deliverable |
| --- | --- |
| data/raw | Original dataset or source reference |
| data/processed | Cleaned analytical dataset |
| excel | Working workbook, profiling and preliminary analysis |
| sql | Schema, import instructions and analytical queries |
| powerbi | Power BI report and documented measures |
| screenshots | Selected report and analysis screenshots |
| docs | PRD, cleaning log, KPI dictionary and findings |
| Repository root | README with setup, methodology, results and limitations |

## 12. Assumptions & limitations

| Unsupported question | Reason |
| --- | --- |
| Profit and profit margin | Product costs and expenses unavailable |
| Reasons for returns | Return reasons unavailable |
| Customer age distribution | Demographics unavailable |
| Marketing campaign performance | Campaign data unavailable |
| Remaining inventory | Stock balances unavailable |
| Conversion rate | Website visitor data unavailable |

Additional constraints: unidentified customers limit customer-level analysis; cancellation linkage is unverified; partial periods and wholesale purchases may affect comparisons. Recommendations must distinguish observations from hypotheses.

## 13. Success criteria

The project is complete when the raw data is preserved, transformations are reproducible, KPI rules are documented, and results reconcile across tools for equivalent filters. All 29 questions must be answered or explicitly marked unsupported with a reason. The dashboard must communicate the five analytical areas with clear labels, appropriate filters and traceable measures. Final findings must be supported by verified analytical results.

## 14. Document control

| Version | Milestone |
| --- | --- |
| 1.0 (current) | Initial requirements; draft |
| 1.1 (planned) | Data quality assessment |
| 1.2 (planned) | Cleaning rules and KPI definitions finalised |
| 2.0 (planned) | Final project documentation |

Proposed data types, metric conventions and acceptance criteria remain provisional until data profiling and validation are complete.
