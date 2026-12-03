# Walmart Sales: Department Performance Summary

Executive summary of Walmart weekly sales by department and store, built in a spreadsheet (Google Sheets / Excel) with a clean-data layer, pivot tables and a dashboard.

**File:** [`Walmart_Sales_Executive_Summary.xlsx`](./Walmart_Sales_Executive_Summary.xlsx) (sheets and labels are in Spanish)

## Business question

Which departments contribute most to sales, and how do they compare once store size is taken into account?

## Data

- 95,880 weekly sales records across 45 stores and 15 department codes (14 named in the catalog, plus code 16 with no name).
- Coverage: 2010-02-05 to 2012-10-26. **The Resumen and Dashboard sheets analyze 2012 only** (total: $558,411,520; the full 2010–2012 base adds up to $1,912,142,474).
- Store catalog with type (A/B/C) and size in m².

## What is in the workbook

| Sheet | Content |
|---|---|
| `README` | Description, sheet map, KPI definitions and QA checks |
| `Resumen` | Business questions, KPIs, insights and implications |
| `Dashboard` | Charts: share of sales and sales per m² by department |
| `Pivot` | Pivot tables behind the dashboard |
| `Clean_ventas` | Cleaned sales joined with the department and store catalogs, standardized week |
| `raw_ventas`, `raw_departamento`, `raw_tiendas` | Original data and lookup tables |

## Key findings (2012)

- **Four departments concentrate 45.56% of sales:** Despensa y Básicos (Pantry & Staples, 15.2%), Comida Fresca (Fresh Food, 10.7%), Artículos del Hogar y Papel (Household & Paper, 10.5%) and Salud y Bienestar (Health & Wellness, 9.1%).
- **Despensa y Básicos is the clear leader** and is about 15 times larger than the smallest department by this measure (Jardín y Vida al Aire Libre, Garden & Outdoor).
- Recommendation: prioritize inventory and supply chain for these four departments, since they carry almost half of the business.

## Data quality checks

- Department code 16 has no name in the catalog (6,435 rows, 5.3% of 2012 sales). It is labeled `departamento_desconocido` and kept in the totals.
- 27 rows have negative sales (sum: −$7,077). They are kept in the calculations.
- No store has a size of 0 or an empty size.

## Limitations

- **Sales per m² is not a true efficiency measure.** It divides each department's sales by the average store size (130,288 m²), so every department is divided by the same number and the ranking matches total sales. Measuring real space efficiency would require the floor area assigned to each department, which the data does not include.
- The analysis covers a single year (2012, through October), so seasonality across years is not assessed.

## Skills shown

Data cleaning · lookups and joins (VLOOKUP) · pivot tables · KPI design · dashboarding · data quality validation · business-oriented reporting

---
[Back to portfolio](../README.md)
