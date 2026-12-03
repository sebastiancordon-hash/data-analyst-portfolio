# MercadoLibre: Funnel & Retention Analysis

Executive summary of where users drop out of the purchase funnel and how well they are retained over time, with a comparison across Latin American countries.

**File:** [`MercadoLibre_Funnel_Retention.xlsx`](./MercadoLibre_Funnel_Retention.xlsx) (sheets and labels are in Spanish)

## Business questions

1. Between 2025-01-01 and 2025-08-31, what is the conversion between each key funnel stage, where is the biggest drop, and how does it vary by country?
2. How well are users retained at D7, D14, D21 and D28 after sign-up, by monthly cohort and by country?

## Funnel stages analyzed

`select_item` → `add_to_cart` → `begin_checkout` → `add_shipping_info` → `add_payment_info` → `purchase`

## Key findings

**Funnel (global, stage to stage)**

| Transition | Users lost |
|---|---|
| select_item → add_to_cart | −85.7% |
| add_to_cart → begin_checkout | −63.6% |
| begin_checkout → add_shipping_info | −39.6% |
| add_shipping_info → add_payment_info | −13.8% |
| add_payment_info → purchase | −40.0% |

- The biggest drop is between selecting a product and adding it to the cart; the second is between cart and checkout. Overall conversion to purchase is 1.25%.
- Purchases per country are very few (0 to 3 users per country, inferred from the percentages), so country differences are **not conclusive**.

**Retention**

- D7 retention is consistently high (about 86–87%) for the January–July cohorts, but **D28 is only 2–3%**: almost no long-term retention.
- The August cohort (D28 = 0.2%) is excluded from comparisons: those users did not yet have a 28-day observation window.
- By country, D28 retention ranges from 1.6% to 3.2%.

## Recommendations

1. Prioritize `select_item → add_to_cart`: product page quality, visible shipping cost and delivery time, reviews and trust signals, validated with A/B tests.
2. Optimize checkout: fewer steps, more payment methods, autofill.
3. Collect more users per country before acting at country level.
4. Treat D28 retention as a product KPI and validate a target (for example 8–10%) against industry benchmarks.

## Limitations

- The funnel percentages were interpreted as cumulative shares of all users; stage-to-stage losses were computed from them.
- Retention was not segmented by acquisition channel, so it cannot be concluded whether users acquired through discounts retain less. That is a hypothesis to test.
- The data show where users drop, not why.

## Sheets

`Informe Ejecutivo` · `Embudo General` · `Embudo General x Pais` · `Retencion x Pais` · `Retencion x Cohort`

## Skills shown

Funnel analysis · cohort retention analysis · segmentation by country · reading results critically (sample size, incomplete cohorts) · recommendations for product and growth

---
[Back to portfolio](../README.md)
