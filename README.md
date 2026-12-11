# SuperStore Sales Performance Analysis

This project analyzes 2014–2017 retail order data from the SuperStore dataset across four U.S. regions to evaluate sales drivers, product and customer profitability, and shipping or return risks. The completed deliverable is a four-page Microsoft Excel dashboard built using consolidated tables, calculated fields, PivotTables, and slicers.

**Download the Excel dashboard:** [Superstore Sales Performance Dashboard](dashboard/Superstore%20Sales%20Performance%20Dashboard.xlsb)


## Contents 
- [SuperStore Sales Performance Analysis](#superstore-sales-performance-analysis)
  - [Contents](#contents)
  - [Business Problem](#business-problem)
  - [Objectives](#objectives)
  - [Data and Tools](#data-and-tools)
  - [Analytical Workflow](#analytical-workflow)
  - [Final Project Outputs](#final-project-outputs)
  - [Key Findings](#key-findings)
  - [Recommendations](#recommendations)


## Business Problem

SuperStore management needs clear visibility into what drives revenue, which products and customers generate value, and where shipping delays or product returns create operational risk. This analysis supports leadership decisions on pricing, discounting, customer retention, and fulfillment operations.

**Business Questions:**
* How do sales and profit vary across time, regions, categories, and customer segments?
* Which products and sub-categories contribute most to sales and profit, and where might discounts coincide with weak profitability?
* Which customers and segments contribute most value, and how do customer activity and purchase frequency vary?
* How do shipping time, shipping mode, shipping speed, and returns relate to sales and profitability?


## Objectives

* Consolidate order-line, regional supervisor, and return records into a unified dataset with engineered date, margin, and shipping fields.
* Build an interactive four-page Excel dashboard with KPI cards, charts, and slicers to answer management's core performance and risk questions.
* Surface verified findings and actionable recommendations grounded strictly in the dashboard outputs.


## Data and Tools

* **Dataset:** SuperStore retail dataset (`Orders`, `People`, and `Returns` tables) containing order-line sales, quantity, discount, profit, customer, product, and shipping details.
* **Scope:** 5,009 total transactions spanning 2014–2017 across the Central, East, South, and West regions.
* **Tools and Methods:** Microsoft Excel (data consolidation, calculated columns, PivotTables, measures, KPI cards, charts, and interactive slicers).


## Analytical Workflow

1. Consolidated the `Orders`, `People`, and `Returns` sheets using shared region and order IDs, and added calculated columns for dates, shipping time, shipping speed, and profit margin.
2. Built PivotTables and measures in a backend engine sheet to analyze sales, profit, products, customers, shipping, and returns.
3. Created KPI cards and charts from the PivotTable summaries to highlight trends, distributions, and category comparisons.
4. Assembled four dashboard pages (`Sales Overview`, `Product Performance`, `Customer Performance`, and `Operations & Risk`) and added slicers for region, year, category, sub-category, segment, and return status.


## Final Project Outputs

All dashboard views below reflect unfiltered baseline settings across all regions (`Central`, `East`, `South`, `West`) and all years (`2014`–`2017`), with all respective page slicers active:

* **Sales Overview:** Tracks `$2,297,201` in total sales, `$286,397` in total profit, `5,009` transactions, and a `12.47%` profit margin, alongside monthly trends and breakdowns by category, region, and customer segment.
![Sales Overview Dashboard](images/Sales%20Overview.png)

* **Product Performance:** Highlights `Technology` as the top category (`$836,154` sales), `Copiers` as the most profitable sub-category (`$55,618`), `Tables` as the worst (`-$17,725`), a `16%` average discount, discount-to-profit scatter patterns, and top/bottom product rankings.
![Product Performance Dashboard](images/Product%20Performance.png)

* **Customer Performance:** Displays `793` total customers, `$2,897` average revenue per customer, top customers by sales (`Sean Miller`, `$25,043`) and profit (`Tamara Chand`, `$8,981`), segment distribution, monthly active customers, and order frequency distribution.
![Customer Performance Dashboard](images/Customer%20Performance.png)

* **Operations & Risk:** Monitors a `4 Days` average shipping time, `296` returned orders (`5.91%` return rate), `$57.18` average profit per order, and profit/sales comparisons across shipping speeds, shipping modes, and return statuses.
![Operations and Risk Dashboard](images/Operations%20and%20Risk.png)


## Key Findings

* **Regional and Segment Leaders:** On the *Sales Overview* page, the `West` region leads performance with `$725,458` in sales and `$108,418` in profit, while the `Consumer` segment generates the highest sales (`$1,161,401`) and profit (`$134,119`).
* **Category Margin Disparity:** On the *Sales Overview* page, `Furniture` generates `$742,000` in sales (second highest) but only `$18,451` in profit, trailing `Technology` (`$145,455` profit) and `Office Supplies` (`$122,491` profit).
* **Profit-Negative Sub-Categories and Products:** On the *Product Performance* page, `Tables` (`-$17,725`), `Bookcases` (`-$3,473`), and `Supplies` (`-$1,189`) record net losses, and top-selling product `Canon imageCLASS 2200 Advanced Copier` (`$61,600` sales) posts a `$25,199.93` profit.
* **Discounts Coinciding with Losses:** On the *Product Performance* page, the *Impact of Discounts on Profit* scatter plot shows positive profit clusters at `0%` (`$320,988`) and `20%` (`$90,337`), whereas discount levels from `30%` to `80%` consistently show negative profit (including `-$40,075` at `70%` and `-$30,539` at `80%`).
* **Unprofitable High-Revenue Customer:** On the *Customer Performance* page, top buyer `Sean Miller` generates `$25,043` in sales but records `-$1,981` in profit, contrasting with `Tamara Chand` (`$19,052` sales, `$8,981` profit).
* **Shipping Mode and Return Breakdown:** On the *Operations & Risk* page, `Standard Class` accounts for the majority of sales (`$1,358,216`) and profit (`$164,089`) with an average transit time of `4.0` days, while returned orders (`5.91%` rate) account for `$180,504` in sales and `$23,232` in profit.


## Recommendations

* **Audit High-Discount Tiers:** Review discounting policies above `20%`, especially within `Furniture` (`Tables` and `Bookcases`), to determine whether steep markdowns are driving the net losses visible on the *Product Performance* dashboard.
* **Investigate High-Revenue, Negative-Profit Accounts and SKUs:** Examine order-level pricing and discount histories for `Sean Miller` and the `Cisco TelePresence System EX90 Videoconferencing Unit` to identify why high sales volume is yielding negative profit.
* **Evaluate Standard Class Transit and Return Drivers:** Investigate whether the `4.0`-day average transit time in `Standard Class` contributes to the `296` returned orders (`5.91%` return rate), and review product categories most affected by returns.
* **Prioritize Retention in Core Customer Segments:** Focus marketing and loyalty initiatives on the `Consumer` segment (`409` customers) and mid-frequency buyers (`310` customers placing `7–13` orders), who represent the largest share of active volume.