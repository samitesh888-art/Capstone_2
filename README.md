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
| Top rewards customer by recorded spend | Marie S. — $4,388.87 | Beverly Crusher — $4,758.92 |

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

The analysis uses five sample CSV files. `customer_list.csv` is pipe-delimited. Revenue is not profit; the files do not include product costs, campaign spend, or campaign attribution. Revenue-per-store calculations use the listed store counts because store opening and closing dates are not provided.

## Project Files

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

## Video Presentation

_Add the 10-minute presentation link here after recording._