# Emporium Sales Territory Analysis

**Project:** Python sales analysis  
**Territories:** Connecticut and Massachusetts  
**Period:** January 2022–December 2025

## Executive Summary

Massachusetts averaged **$6,635.71 in monthly revenue per listed store**, compared with **$6,229.75** in Connecticut—a difference of about **6.5%**. Massachusetts led in **33 of 48 months**.

**Technology & Accessories** generated the most revenue in both states. In October 2025, it accounted for **70.1% of Connecticut’s** and **79.7% of Massachusetts’s** increase in revenue from September. The increase came mainly from more sales records, not a higher average amount per record.

**Recommendation:** Test a limited laptop promotion in both states. Review stock availability and measure results before expanding the campaign.

## Key Findings

| Measure | Connecticut | Massachusetts |
|---|---:|---:|
| Listed stores | 8 | 18 |
| Average monthly revenue per listed store | $6,229.75 | $6,635.71 |
| Median monthly revenue per listed store | $5,886.73 | $6,189.88 |
| Top store by four-year revenue | New London — $331,116.76 | Worcester — $602,183.44 |
| Top rewards customer by spending on sales records with a matched RewardsID | Marie S. — $4,388.87 | Beverly Crusher — $4,758.92 |
Stationery and Supplies had the most sales records in both states, while Technology & Accessories generated the most revenue. The sales-record count is not a verified checkout count because the dataset has no transaction ID.

## October 2025 Technology Findings

| State | September revenue | October revenue | Sales records, Sep → Oct | Average revenue per record, Sep → Oct |
|---|---:|---:|---:|---:|
| Connecticut | $54,762.57 | $86,185.61 | 122 → 192 | $448.87 → $448.88 |
| Massachusetts | $127,159.44 | $213,921.34 | 266 → 455 | $478.04 → $470.16 |

Technology revenue did not increase every October: it declined in both states in 2023, and Massachusetts also declined in 2024. Treat October 2025 as a high-demand planning scenario, not a guaranteed seasonal pattern.

### Products to Review for a Pilot

| State | Product | September revenue | October revenue | Change |
|---|---|---:|---:|---:|
| Connecticut | LG Gram 17 | $0.00 | $8,258.64 | +$8,258.64 |
| Connecticut | Apple MacBook Pro (M2, 14-inch) | $0.00 | $5,153.10 | +$5,153.10 |
| Massachusetts | Apple MacBook Air (M2, 13-inch) | $0.00 | $10,306.20 | +$10,306.20 |
| Massachusetts | Apple MacBook Pro (M2, 14-inch) | $1,717.70 | $8,588.50 | +$6,870.80 |

Zero September revenue does not prove a product was out of stock; check inventory records before drawing that conclusion.

## Marketing Recommendation

Run a limited laptop-promotion test in both states. Review the 14-inch MacBook Pro in both territories, the LG Gram 17 in Connecticut, and the 13-inch MacBook Air in Massachusetts. Check stock before launch, compare promoted stores with similar stores that do not run the promotion, and track weekly units sold and revenue per store. Use campaign costs and margin data to assess profitability.

## Visualizations

The notebook includes:

- A grouped bar chart of total revenue by category and state.
- A line chart of monthly revenue by state.
- A line chart of monthly revenue per listed store.

## Data and Limitations

The analysis uses five sample CSV files. `customer_list.csv` is pipe-delimited. Revenue is not profit; the files do not include product costs, campaign spend, or campaign attribution. For each month, I divided Massachusetts revenue by its 18 listed stores and Connecticut revenue by its 8 listed stores. I used the same store counts for all 48 months because the data does not include store opening or closing dates.

## Project Files
d
- [Analysis notebook](./balcha_sales_analysis.ipynb)
- `StoreSales.csv` — dated sales records and sale amounts
- `StoreDetail.csv` — store locations, states, and managers
- `Products.csv` — product names and category IDs
- `ProductCategories.csv` — category and subcategory names
- `customer_list.csv` — rewards customer IDs and details

## How to Run

1. Open the `Capstone_2` folder in VS Code.
2. Keep the five CSV files in the same folder as the notebook.
3. Select a Python kernel with pandas and Matplotlib installed.
4. Restart the kernel and choose **Run All**.

## Daily Progress

### November 30, 2026 — Project setup

- Created and cloned the `Capstone_2` GitHub repository.
- Defined the project scope in the README: analyze Emporium sales in Massachusetts and Connecticut from January 2022 through December 2025.
- Added the five CSV files covering sales, stores, customers, products, and product categories.
- Created `balcha_sales_analysis.ipynb` in VS Code, installed pandas and Matplotlib, and pushed the initial project files to GitHub.

### December 1–2, 2026 — Data preparation, analysis, and findings

I worked on the analysis across both days and published the notebook and README updates to GitHub on December 2.

- **Prepared the data.** Loaded the five CSV files, converted transaction dates into months, and matched sales records to their store locations. Filtering for the two assigned states produced 42,010 sales records for Massachusetts and 17,378 for Connecticut.
- **Compared monthly revenue.** Calculated monthly totals for each state across 48 months. Because Massachusetts had 18 listed stores and Connecticut had 8, I also calculated monthly revenue per listed store. Massachusetts averaged $6,635.71 per store per month, compared with $6,229.75 in Connecticut, and led in 33 of the 48 months.
- **Ranked stores and rewards customers.** Worcester led Massachusetts stores with $602,183.44 in revenue, and New London led Connecticut stores with $331,116.76. Among customers with a matched rewards ID, Beverly Crusher ranked first in Massachusetts ($4,758.92) and Marie S. ranked first in Connecticut ($4,388.87).
- **Compared product categories.** Matched products to their categories and calculated sales-record counts and revenue by month and state. Stationery and Supplies had the most sales records in both states, while Technology & Accessories generated the most revenue.
- **Investigated the October 2025 peak.** Technology & Accessories accounted for 70.1% of Connecticut’s revenue increase from September and 79.7% of Massachusetts’s increase. In Massachusetts, technology sales records rose from 266 to 455 while average revenue per record fell from $478.04 to $470.16. The higher record count explained the increase.
- **Checked whether the October pattern repeated.** Compared September and October across earlier years. Technology revenue fell in both states in October 2023, so the four-year results did not show a consistent October increase.
- **Developed a marketing recommendation.** Identified laptop models that contributed to the October 2025 increase, including the 14-inch MacBook Pro M2 in both states. Recommended checking inventory and testing a limited promotion by comparing participating stores with similar stores outside the promotion.
- **Presented the results.** Created a category revenue bar chart and two monthly line charts showing total revenue and revenue per listed store. Updated the README with the findings, recommendation, data limitations, and instructions for running the notebook.

### December 3, 2026 — README review and clarification

- Clarified that the customer spending rankings use sales records whose `RewardsID` matched a customer in the rewards list.
- Documented the revenue-per-store calculation: each month’s state revenue was divided by 18 listed stores in Massachusetts or 8 in Connecticut. I used the same counts throughout because the data does not include store opening or closing dates.
## Video Presentation

(https://drive.google.com/drive/folders/1-RPO7qRiQSLLY3PAsJkUdTV33-oJBEGL?usp=drive_link)