# RappiPlus: Business Health & Profitability Dashboard (Power BI)

Final project dashboard for the RappiPlus business (January–June 2025): how the business is doing overall, and which products make or lose money.

**Live dashboard:** [Open in Power BI](https://app.powerbi.com/view?r=eyJrIjoiN2ZkODNmZDMtMGFlZS00NTY3LThkYzEtNzM1ZDhlOTMxYThiIiwidCI6IjhjMjhkZTNjLTZjOGUtNDBhMi1iZWVjLWJkODgyN2I5MjgwMiJ9) (public link, interactive; labels are in Spanish)

## What I built

2 report pages with slicers for month (January–June) and product category (Electronics / Home / Fashion):

1. **Executive Overview:** "How is the business doing overall?"
2. **Detail:** "Where are the profits and the losses?"

## Key figures (Jan–Jun 2025)

All monetary figures are in US dollars (USD).

| KPI | Value |
|---|---|
| Revenue | $9.49M |
| Total profit | $5.71M |
| Average ticket | $386.00 |
| Average quantity per order | 1.51 |
| Marketing spend | $2.87M |
| Units sold | 37,013 |

## Findings

| Product | Revenue | Profit | Margin |
|---|---|---|---|
| Vacuum-Pro-Black | $1.60M | $1.50M | ~94% |
| Jacket-Winter-M | $1.59M | $0.42M | ~26% |
| Blender-XL-Red | $1.59M | $0.49M | ~31% |
| Sneakers-Urban-42 | $1.54M | $1.44M | ~93% |
| Laptop-Gaming-16GB | $1.08M | **−$0.09M** | ~−8% |
| Tablet-Standard-64GB | $1.05M | $0.95M | ~90% |
| Phone-Pro-128GB | $1.04M | $1.00M | ~96% |

- **Revenue is very evenly spread:** the seven products each bring between $1.04M and $1.60M, but profit is not. Four products are extremely profitable; the jacket and the blender earn only about a quarter to a third of their revenue as profit.
- **The gaming laptop loses money:** its revenue is $1.08M but its profit is negative (about −$91.6K). The detail table also shows individual orders sold below cost.
- **Marketing matters:** after the $2.87M marketing spend, profit falls to about $2.84M, roughly 30% of revenue. *(Own calculation: total profit minus marketing spend; margins above are also calculated from the figures in the dashboard.)*
- **Steady months:** revenue and net profit stay flat from month to month, while cumulative revenue grows steadily towards $9.49M.

## Pages

| Page | Screenshot |
|---|---|
| Executive Overview | ![Business overview](./01_business_overview.png) |
| Detail (profit and loss by order) | ![Profit detail](./02_profit_detail.png) |

## Skills shown

Power BI · DAX measures (YTD, net profit) · product profitability analysis · dashboard storytelling

---
[Back to portfolio](../README.md)
