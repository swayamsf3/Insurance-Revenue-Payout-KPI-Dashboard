# Insurance Premium & Payout KPI Dashboard

An interactive Power BI report that analyzes insurance premiums, maturity values, returns and sales-team performance across 10,000 policy records.

**Tools:** Power BI Desktop · Power Query (M) · DAX · CSV data sources
![WhatsApp Image 2026-02-05 at 1 00 36 PM](https://github.com/user-attachments/assets/151568f0-902a-4769-a299-bb976bf20dbf)

---

## Business Questions Answered
- How much premium has been paid, and how much is still payable?
- Which policy types, states, occupations and years contribute the most annual premium?
- How do investment value and maturity value compare over 5, 10, 15 and 20-year tenures?
- What are the annual ROI and growth rate of policies?
- How do regional managers, zonal managers and sales agents perform?

## Report Pages
| Page | What it shows |
|---|---|
| Summary | Headline KPI cards, a policy table and slicers |
| Insurance Overview | Annual premium by policy type, state, occupation and year (donut, treemap, bar and area charts) |
| Investment Value vs Maturity Value | Combo chart comparing amounts invested with maturity values |
| Annual Premium vs Protection Value | Combo chart of premium against coverage amount |
| Premium Analysis (5-20 Years) | Premium trends across maturity tenures |
| Sales Hierarchy Performance | Matrix and charts by regional manager, zonal manager and agent, with a field parameter to switch the row field |


## Data Model
A star schema with one fact table and six dimension tables.

| Table | Type | Description |
|---|---|---|
| FCT Insurance_Policy_Table | Fact | 10,000 policy records: premium, sum assured, tenure, maturity amount, profit/gain, dates |
| DM Customer_Detail_Table | Dimension | Policy holder details and occupation |
| DM Insurance_Agent_Table | Dimension | Sales agents |
| DM Policy_Type | Dimension | Policy types |
| DM Policy_Protection_Plan | Dimension | Plan names and details |
| DM Regional_Manager | Dimension | Regional managers and the states they cover |
| DM Zonal_Manager | Dimension | Zonal managers |
| Hierarchy Table / Region | Supporting | Manager-to-state hierarchy derived in Power Query |
| Date | Date table | Marked date table related to the purchase date |

All relationships are one-to-many from each dimension to the fact table, using single-direction filtering.

## ETL (Power Query)
- Loaded 9 source tables from CSV files (policy facts plus dimensions).
- Set data types and cleaned columns before loading.
- Built the Hierarchy and Region tables from the Regional Manager table by splitting the "states covered" list into rows and removing unused columns.
- Used a `FolderPath` parameter so the file path can be changed in one place.

## Key DAX Measures
```DAX
Total Premium Paid    = SUM('FCT Insurance_Policy_Table'[Total Premium Paid])
Total Premium Payable = SUM('FCT Insurance_Policy_Table'[Total Premium Payable])

% Premium Paid = DIVIDE([Total Premium Paid], [Total Premium Amount], 0)

Annual Amount Growth =
DIVIDE(
    SUM('FCT Insurance_Policy_Table'[Profit / Gain]),
    SUM('FCT Insurance_Policy_Table'[Tenure (Years)]),
    0
)

Annual ROI =
DIVIDE(
    [Annual Amount Growth],
    SUM('FCT Insurance_Policy_Table'[Total Annual Premium])
)
```
Other measures: % Premium Payable, Underwriting Expense, CAGR (%) (written with variables, `POWER` and `DIVIDE`).

## Features
- Slicers on every page for filtering by policy, state, agent and more
- Field parameters for switching measures and row fields dynamically
- Matrix with a manager hierarchy
- Consistent layout, titles and branding across pages

## Key Insights
> Replace these with your own findings from the dashboard.
- Insight 1: e.g. "Policy type X contributes Y% of total annual premium."
- Insight 2: e.g. "State X has the highest annual premium."
- Insight 3: e.g. "Premium paid is X% of the total premium amount."

## How to Open
1. Download `Insurance_Premium_And_Payout_KPI_Dashboard.pbix`.
2. Open it in Power BI Desktop.
3. If the data does not refresh, go to **Transform data → Manage Parameters** and set `FolderPath` to the folder containing the CSV files.

## Author
**Swayam Yawalkar**
GitHub: [github.com/swayamsf3](https://github.com/swayamsf3) · Email: yawalkarswayam@gmail.com

![WhatsApp Image 2026-02-05 at 1 00 37 PM](https://github.com/user-attachments/assets/c0bbf2ac-430e-43d1-a273-191b08db49e5)
![WhatsApp Image 2026-02-05 at 1 00 37 PM (1)](https://github.com/user-attachments/assets/1d4d1b7c-5e16-4631-98d2-872e3dd79d21)
![WhatsApp Image 2026-02-05 at 1 00 37 PM (2)](https://github.com/user-attachments/assets/cbd7ec3d-5d82-486b-8714-202cf0816ef3)
![WhatsApp Image 2026-02-05 at 1 00 37 PM (3)](https://github.com/user-attachments/assets/d162200d-43a4-4658-9ef5-d08e2c6b5dcd)
![WhatsApp Image 2026-02-05 at 1 00 38 PM](https://github.com/user-attachments/assets/e5c01d38-42ee-4fa8-af32-06169cf7b55e)
