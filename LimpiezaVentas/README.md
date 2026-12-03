# Tech Sales: Data Cleaning & Executive Summary

Spreadsheet project that cleans a quarter of electronics sales data and summarizes it for decision-making.

**File:** [`Tech_Sales_Data_Cleaning.xlsx`](./Tech_Sales_Data_Cleaning.xlsx) (sheets and labels are in Spanish)

## Data

- 753 sales transactions from 2024-10-01 to 2024-12-31.
- 7 cities (Mexico and Colombia): Monterrey, Mexico City, Guadalajara, Cali, Bogotá, Medellín and Tulum.
- 4 product categories: Tablet, Laptop, Phone (Teléfono) and Headphones (Auriculares).
- Customer names and emails were replaced with pseudonyms for publication.

## Cleaning steps

- 10 empty values in unit price and 6 in total amount (never in the same row): filled with total ÷ quantity and unit price × quantity, respectively.
- City names standardized (for example `monterrey`, `CALI`, `  Guadalajara`) in a new `Ciudad_corregida` column.
- Product split into category, type and specifications.
- No duplicate rows found.

## Key findings

- Total sales: **$2,944,620.61**; average sale per transaction: **$3,910.52**.
- Best-selling product by units: **Tablet** (672 units).
- Top city by sales: **Monterrey** ($541,137).
- **November was the best month ($1.03M); December was the lowest ($911K, −11.3% vs. November)**, with 236 transactions against 275.
- Average unit price by category is similar: Headphones $1,245 · Laptop $1,301 · Tablet $1,272 · Phone $1,256.

## Recommendations

- Review what happened in December (inventory, promotions, data cut-off) before planning the holiday season.
- Tulum has only 9 transactions (Oct 10 – Dec 4) against 117–129 in the other cities, so its low total may reflect a late opening or incomplete data rather than poor performance. Confirm its start date before making decisions about it.

## Limitations

- A single quarter of data: seasonality cannot be measured.
- The source does not state the currency of the amounts.

## Sheets

`Dato_Originales` · `Datos_Limpios` · `Analisis` · `Visualizaciones` · `Informe_Ejecutivo`

## Skills shown

Data cleaning and validation · spreadsheet formulas · charts · data privacy (pseudonymization) · executive reporting

---
[Back to portfolio](../README.md)
