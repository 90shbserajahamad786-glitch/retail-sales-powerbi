# Retail Sales & Customer Segmentation – Power BI Dashboard

An interactive 3-page Power BI dashboard that analyses retail sales performance, customer segments and store/regional profitability.

> Built as part of the IIM Skills Applied Data Science & Business Intelligence internship.

## Business Questions Answered
1. How are revenue, profit and orders performing overall – and versus last year?
2. Which products and categories drive revenue and profit?
3. Which customer segments (income, age, gender) contribute most to sales?
4. Which regions, states and stores are most profitable?
5. Do higher discounts hurt profit margin?

## Dashboard Pages

| # | Page | What it shows |
|---|------|---------------|
| 1 | **Executive Commercial Overview** | KPI cards (Total Revenue, Total Profit, Profit Margin %, Total Orders, AOV), revenue by product, revenue vs profit by category, monthly revenue vs previous year |
| 2 | **Customer Segmentation & Behavior** | Revenue by income segment (donut), orders by age group and category (100% stacked bar), revenue by age group and gender, customer table with city, orders, revenue, margin |
| 3 | **Regional & Store Profitability** | Map by state, store/region matrix (revenue, PY revenue, profit, margin), discount vs margin scatter by sub-category, performance by discount tier |

**Slicers (filters):** Year, Region, Product Category.

## Data Model
Star schema with one fact table and four dimension tables:

| Table | Role | Key fields used |
|-------|------|-----------------|
| `Sales` | Fact | Discount Tier (+ order, revenue, profit data) |
| `Products` | Dimension | ProductName, Category, SubCategory |
| `Customers` | Dimension | Name, Gender, AgeGroup, Income Segment |
| `Stores` | Dimension | StoreName, City, State, Region, Country |
| `Date` | Dimension | Year, Month |
| `_Measures` | Measure table | All DAX measures |

### DAX Measures
`Total Revenue`, `Total Profit`, `Profit Margin (%)`, `Total Orders`, `AOV` (Average Order Value), `PY Revenue` (previous-year revenue), `Avg Discount (%)`

## How I Built It
1. **Loaded data** into Power BI Desktop (Get Data).
2. **Cleaned & transformed** in Power Query – data types, missing values, duplicates.
3. **Modelled** the data as a star schema (Sales ↔ Products, Customers, Stores, Date) with one-to-many relationships.
4. **Created columns** for `AgeGroup`, `Income Segment` and `Discount Tier` to enable segmentation.
5. **Wrote DAX measures** in a dedicated `_Measures` table.
6. **Designed 3 report pages** with consistent theme, KPI cards, slicers and drill-ready visuals.
7. **Reviewed** interactions and filters across pages.

## Key Insights
> Fill these in from your own dashboard (open the .pbix and read the numbers) – examples:
- Top category by revenue is ___ and by profit is ___.
- ___ income segment contributes ___% of revenue.
- Region ___ has the best margin; ___ has the lowest.
- Discounts above ___% reduce profit margin to ___%.

## Screenshots
Add your screenshots in a `/screenshots` folder and show them here:

```
![Executive Overview](screenshots/01_executive_overview.png)
![Customer Segmentation](screenshots/02_customer_segmentation.png)
![Regional Profitability](screenshots/03_regional_profitability.png)
```

## Repository Structure
```
retail-sales-powerbi/
├── Retail_Sales___Customer_Segmentation_2.pbix
├── README.md
├── Project_Documentation.pdf
└── screenshots/
```

## How to Open
1. Install **Power BI Desktop** (free, Windows).
2. Download the `.pbix` file from this repo.
3. Open it and use the slicers to explore.

## Tools Used
Power BI Desktop · Power Query · DAX · Data Modelling

## Author
**Seraz Ahamad** – Data Science & BI Intern, IIM Skills
Connect: [LinkedIn](https://www.linkedin.com/) · [GitHub](https://github.com/)
