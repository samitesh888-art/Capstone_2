# Capstone 2: Emporium Sales Analysis

## Project overview
This project analyzes Emporium sales data to support marketing planning in Massachusetts and Connecticut.

## Assigned states
Massachusetts and Connecticut

## Project files
- `balcha_sales_analysis.ipynb` — analysis notebook
- `StoreSales.csv`
- `StoreDetail.csv`
- `Products.csv`
- `ProductCategories.csv`
- `customer_list.csv`

## Setup completed

- Created and cloned the `Capstone_2` repository.
- Added the five project data files.
- Created the Jupyter notebook.
- Installed pandas and Matplotlib.

## Progress Update — December 2, 2026

Analyzed EmporiUm’s in-store sales in Connecticut and Massachusetts from January 2022 through December 2025. The analysis focused on two questions: which territory earned more revenue per store, and what contributed to the October 2025 sales peak?

## Work Completed

- Compared monthly revenue across all 48 months. Calculated revenue per store to account for the different territory sizes: 8 stores in Connecticut and 18 in Massachusetts.
- Built a Matplotlib line chart showing both states’ monthly revenue per store. Updated the chart code to use the full monthly dataset and display the correct calendar dates.
- Ranked stores by revenue and rewards customers by spending within each state.
- Compared September and October 2025 revenue by category and product. For Technology & Accessories, examined both the number of sales records and the average revenue per record.
- Compared September-to-October technology revenue changes across all four years to see whether the 2025 increase was typical.

## Data analysis and findings

The analysis covers January 2022 through December 2025. Connecticut had 8 stores and Massachusetts had 18, so I compared both total revenue and revenue per store.

- Massachusetts averaged **$6,635.71 per store per month**, compared with **$6,229.75** in Connecticut. Massachusetts led in **33 of 48 months**.
- **New London** led Connecticut stores with **$331,116.76** in revenue over the four years. **Worcester** led Massachusetts stores with **$602,183.44**.
- Both states reached their highest monthly revenue per store in **October 2025**. Technology & Accessories accounted for **70.1%** of Connecticut’s revenue increase from September to October and **79.7%** of Massachusetts’s increase.
- Technology sales records rose from **122 to 192** in Connecticut and from **266 to 455** in Massachusetts. Average revenue per record stayed nearly flat in Connecticut and fell slightly in Massachusetts.


## Visualizations

## Visualizations

- **Monthly total revenue by state:** A line chart compares Connecticut and Massachusetts in-store revenue from January 2022 through December 2025.
- **Monthly revenue per store:** A line chart accounts for the different store counts and shows that both states peaked in October 2025.
- **Total revenue by product category and state:** A grouped bar chart shows that Technology & Accessories generated the most revenue in both states.

## Marketing recommendation

Test a next-quarter laptop promotion featuring the **14-inch MacBook Pro** in both states. It ranked second in September-to-October 2025 technology revenue gains in each state. Feature the **LG Gram 17** in Connecticut and the **13-inch MacBook Air** in Massachusetts, where each had the largest gain. Check stock availability before launch and compare weekly units sold and revenue per store during the campaign.

## How to run the notebook

1. Open the `Capstone_2` folder in VS Code with the five CSV files listed above.
2. Open [balcha_sales_analysis.ipynb](./balcha_sales_analysis.ipynb).
3. Select a Python kernel with pandas and Matplotlib installed.
4. Choose **Restart Kernel**, then **Run All** to run the analysis from top to bottom.

## Video presentation
_Add the 10-minute video link after recording._