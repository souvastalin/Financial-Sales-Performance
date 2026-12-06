# Financial-Sales-Performance
Interactive 2-page Power BI financial dashboard and executive stakeholder presentation analysing 2013–2014 sales, profit margins, and discount performance.

# Task 3: Dashboard Design — Global Financial & Sales Performance (2013–2014)

## Overview
Interactive multi-page **Power BI Desktop** dashboard and executive stakeholder presentation built using the **Financial Sample** dataset (`700` records across `5` countries, `5` customer segments, and `6` product lines from `2013–2014`).

## Repository Contents
- `data/Financial Sample.xlsx` — Source financial dataset (`700` records, `16` columns).
- `dashboard/Financial_Sales_Dashboard.pbix` — Interactive 2-page Power BI report with 5 DAX measures, dropdown slicers, and built-in Page Navigator.
- `reports/Financial_Sales_Dashboard.pdf` — Exported 2-page landscape PDF report.
- `presentation/Financial_Dashboard_Summary.pptx` — 6-slide executive presentation with embedded dashboard visuals and business recommendations.
- `screenshots/` — High-resolution PNG captures of `Executive Overview` and `Segment & Product`.

## Key KPIs & DAX Measures
- **Total Sales:** `$118.73M` (`$118,726,350.26`) across `1,125,806` units sold
- **Total Profit:** `$16.89M` (`$16,893,702.26`)
- **Profit Margin:** `14.23%`
- **YoY Sales Growth:** `+249.46%` full-year (`12` months in `2014` vs. `4` months in `2013`); `+36.88%` like-for-like Q4 (`Sep–Dec 2014` vs. `Sep–Dec 2013`)

## Key Business Insights & Recommendations
1. **Segment Profitability Split:** **Government** leads revenue (`$52.50M`) and profit (`$11.39M`, `21.69%` margin), whereas **Enterprise** (`$19.61M` revenue) posts a `-$614.55K` operating loss (`-3.13%` margin) and requires minimum margin guardrails.
2. **Discount Band Margin Erosion:** **High** discount orders (`$37.37M` sales) compress profit margin to `9.07%`, compared to `17.87%` on **Low** discounts (`$34.63M` sales) and `21.86%` on undiscounted orders.
3. **Product & Regional Expansion:** **Paseo** (`$33.01M` sales; `$4.80M` profit) and European markets (**Germany** at `15.66%` margin and **France** at `15.53%`) offer the strongest opportunities for profitable growth.
