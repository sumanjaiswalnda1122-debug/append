# Power BI – Append Queries Example

This project demonstrates how to use Power Query's **Append Queries** feature in Power BI to combine multiple tables of the same structure into a single, unified table.

## Files in this project

| File | Description |
|---|---|
| `append_and_append_neww.pbix` | The Power BI report file. Contains the Power Query (M) logic that appends the source tables and any visuals built on top of the combined data. |
| `APPENDEND_Q_2.xlsx` | Source workbook — sales data split across two sheets: `Sales_Jan` and `Sales_Feb`. Each sheet has the columns `SalesID`, `ProductName`, `Quantity`, `Price`, `City`. |
| `AppendQueryExample.xlsx` | Source workbook — a simpler example with two sheets, `Sales_January` and `Sales_February`, each with `CustomerID` and `SalesAmount`. |

## What "Append Queries" does

Append is used when you have two or more tables with the **same (or similar) columns** and you want to stack their rows into one table — essentially a SQL `UNION`. This is different from **Merge Queries**, which joins tables side-by-side based on a matching key (like a SQL `JOIN`).

In this project, monthly sales sheets (Jan/Feb) are appended into a single combined sales table so they can be analyzed and visualized together instead of separately.

## How to reproduce it in Power BI Desktop

1. **Get Data → Excel Workbook** and load the sheets you want to combine (e.g. `Sales_Jan` and `Sales_Feb`) into Power Query Editor.
2. Make sure column names match exactly across the tables (rename/reorder columns if needed).
3. In Power Query Editor, go to **Home → Append Queries**:
   - Choose **Append Queries** to combine two tables and add the result as a new query, or
   - Choose **Append Queries as New** to keep the originals untouched and create a new query with the combined result.
4. Select the tables to append (e.g. `Sales_Jan` + `Sales_Feb`).
5. Click **Close & Apply** to load the combined table into the data model.
6. Build visuals (tables, charts) on top of the appended table.

## Notes

- Append only works cleanly when the source tables share the same column names/types. If a column is missing in one table, Power Query fills it with `null` for those rows.
- To append more than two tables at once, use **Append Queries as New** and select **Three or more tables** in the dialog.
- Open `append_and_append_neww.pbix` in Power BI Desktop to see the exact applied steps under **Queries → Applied Steps** in the Power Query Editor.
