# Amazon Sales Dashboard

An interactive Power BI report for exploring Amazon store sales performance across products, customer segments, and locations. Built to turn a broad sales dataset into a practical starting point for commercial analysis: where sales are concentrated, which products and categories lead, and how profit and returns vary across the business.

> **Portfolio project** — a compact example of business intelligence, data visualization, and analytical storytelling using Power BI.

## Dashboard at a glance

The report is a single-page dashboard with interactive **Region** and **Country** slicers. Its visuals cover:

- **Headline KPIs:** Sales, Profit, Quantity, and Returns
- **Product performance:** Sales by Category, Sub-Category, and Product Name
- **Customer mix:** Sales by Segment
- **Geographic performance:** Sales by State and Region, plus a map of Profit by location
- **Regional comparison:** Quantity by Region and Sales versus Profit by Region

The report uses the **Tidal** Power BI theme. Selecting a region or country lets you explore the same views in context and compare how the product mix and performance change.

## Business questions to explore

- Which categories and products contribute the most sales?
- How does sales performance differ across customer segments?
- Which states and regions stand out in sales or profit?
- Does the product mix change when the analysis is filtered by country or region?
- How do sales, profit, quantity, and returns look together for a selected market?

## Data & measures

The PBIX contains an embedded Power BI data model based on the `Amazon Store Sales Data.xlsx` source workbook. The report uses fields including **Sales, Profit, Quantity, Returns, Category, Sub-Category, Product Name, Segment, Region, Country, State,** and **City**.

Sales, Profit, Quantity, and Returns are presented as aggregated values in the report. Interpret results within the context and quality of the source dataset; this project does not claim audited financial results or causal findings.

## Tools & skills demonstrated

- **Microsoft Power BI Desktop** — report design, interactive filters, and visual storytelling
- **Data modeling and aggregation** — organizing sales dimensions and summarizing business measures
- **Business analysis** — framing product, segment, and geographic questions
- **Analytical communication** — presenting complementary KPI, comparison, composition, and map visuals

## Open the dashboard

1. Download [`Amazon_Sales_Dashboard.pbix`](./Amazon_Sales_Dashboard.pbix) from this repository.
2. Open it with **Microsoft Power BI Desktop**.
3. Use the Region and Country slicers to explore the report.

The `.pbix` file includes the report and its embedded model. The original Excel workbook is not distributed separately.

## Repository contents

| File | Description |
| --- | --- |
| `Amazon_Sales_Dashboard.pbix` | Interactive Power BI report and embedded data model |
| `README.md` | Project overview, dashboard guide, and portfolio context |

---

Created as a portfolio project to demonstrate practical data analytics and business intelligence skills.
