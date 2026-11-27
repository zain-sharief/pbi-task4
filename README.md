# Task 4 · Power BI Sales & Customer Dashboard

This Power BI report combines validated sales and customer loyalty data. It includes a sales-by-region bar chart, monthly trend line, ranked product table, KPI cards, and loyalty-by-region donut chart. The Region slicer filters the sales and customer visuals through a shared dimension.

## Open the report

Download the repository and open [SalesAndCustomers.pbix](SalesAndCustomers.pbix) in Power BI Desktop on Windows. To edit the source project, open `SalesAndCustomers.pbip` with the `SalesAndCustomers.Report` and `SalesAndCustomers.SemanticModel` folders alongside it. The model uses embedded sample data. If the PBIP opens with empty visuals, select **Home → Refresh**. [Power BI Desktop projects](https://learn.microsoft.com/power-bi/developer/projects/projects-overview)

## Dashboard screenshots

**All regions**

![Power BI Desktop dashboard showing all regions](screenshots/pbi1.png)

**East region**

![Dashboard filtered to East, showing net sales of $307,692.25 and seven customers](screenshots/pbi2.png)

## Data model

| Source | What the report uses |
| --- | --- |
| Tasks 1–2 sales | 749 validated transactions, with net sales after discounts, UTC sale date, region, and product ID. |
| Task 2 products | Four products with validated sales and their names and categories. |
| Task 3 customer source | 60 rows that pass the Task 3 validation rules, with anonymous keys, cleaned regions, and loyalty points. Customer names and emails are excluded. |

The sales and customer sources use separate customer identifiers. The model connects both fact tables to **Region** and keeps the original source populations intact. **Calendar** and **Products** filter sales only. No customer-level sales or purchasing behavior is inferred from the loyalty data.

## Insights

- **Sales totaled $1,118,820.90** across 749 transactions. The average sale was **$1,493.75**, and **281** transactions exceeded $1,000 after discounts.
- **North led sales at $368,811.05**, followed by West at **$362,871.36**. Laptop led product revenue at **$879,591.02**, about **78.6%** of all sales. Four products have validated sales, so the Top 5 table returns four rows.
- **Sales YTD reached $351,353.95** through June 15, 2024. June is a partial month. December 2022 contains the first recorded day, December 31.
- **60 validated customers held 51,255,488 loyalty points.** The Unknown region accounts for **35,848,165 points (69.9%)**, so missing or unassigned regions account for most of the reported balance.

## DAX logic

The expressions are built into the semantic model and listed in [measures.dax](measures.dax).

| Measure | Calculation |
| --- | --- |
| Total Sales | Sum net sales in integer cents and divide by 100 to report USD. |
| Average Sale per Transaction | Divide Total Sales by the distinct count of transaction IDs in the current filter context. |
| Total Loyalty Points | Sum the accepted customers' loyalty balances in the current region selection. |
| High-Value Transactions | Count distinct transactions whose net sales are strictly greater than 100,000 cents. |
| Sales YTD | Find the latest sale date in the current selection, then accumulate net sales from January 1 through that date. The calculation keeps the current region and product filters. |
| Total Customers | Count distinct anonymous customer keys in the current region selection. |
| Top 5 Product Revenue | Rank products by net sales, using product ID to break ties. Suppress products outside the top five. |

To reproduce the all-regions totals, clear the Region slicer and compare the cards and charts to [verified-results.json](verified-results.json). The overview values above should match.
