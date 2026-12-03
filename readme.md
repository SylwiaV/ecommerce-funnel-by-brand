[README.md](https://github.com/user-attachments/files/35815199/README.md)
# E-commerce Funnel: Where Does a Cosmetics Shop Lose Buyers Between Cart and Purchase?

## Business question
Which brands lose the most customers between *add to cart* and *purchase* — and how much revenue is at stake?

**KPI:** cart-to-purchase conversion at session level (sessions with a purchase ÷ sessions with an add-to-cart).

## Data
- Source: [eCommerce Events History in Cosmetics Shop — Kaggle (mkechinov)](https://www.kaggle.com/datasets/mkechinov/ecommerce-events-history-in-cosmetics-shop)
- One month: **November 2019** (includes Black Friday) — **4,635,837 events**
- Event types: `view`, `cart`, `remove_from_cart`, `purchase`; one row = one event (similar to GA4, but flat — no nested parameters)
- **Data quality check: 42.84% of events have no brand.** Kept as a separate "(no brand)" row instead of being dropped.

## Tools
Power BI Desktop — Power Query (cleaning: timestamp with " UTC" suffix → Date/Time, decimal prices with locale, empty brand → "(no brand)"), DAX measures (`CALCULATE`, `DISTINCTCOUNT`, `VAR … RETURN`, `DIVIDE`), Top N filter, conditional formatting.

## Results (Top 15 brands by cart sessions)
| Brand | Cart sessions | Purchase sessions | Cart → purchase | Revenue |
|---|---:|---:|---:|---:|
| (no brand) | 131,296 | 29,057 | **22.1%** | 619,509 |
| runail | 35,836 | 10,962 | 30.6% | 76,759 |
| grattol | 19,729 | 5,537 | 28.1% | 71,473 |
| masura | 15,031 | 3,715 | **24.7%** | 33,058 |
| domix | 6,718 | 2,503 | **37.3%** | 12,009 |
| italwax | 5,396 | 1,985 | 36.8% | 24,799 |

Median conversion of the branded Top 14: **~31%**.

![Conversion by brand](images/conversion_by_brand.png)

## Key insights
1. **The biggest leak is not a brand — it's unbranded products.** "(No brand)" products account for ~62% of all cart sessions and ~40% of revenue (619k of 1.53M), yet have the lowest conversion in the Top 15: **22.1%**. Every +1 pp here is worth roughly **+28k in monthly revenue**.
2. **Among brands, masura loses the most:** 15k cart sessions at **24.7%** vs a ~31% brand median. Bringing it to the median ≈ **+960 purchase sessions ≈ +8.6k/month**. Grattol is second (28.1%, ≈ +7.8k/month).
3. **Top converters (domix 37.3%, italwax 36.8%, bpw.style 35.1%) set the benchmark** — a 1.5× gap to masura on the same step of the funnel.

## Recommendation
- **Fix the product catalogue first:** assign brands to unbranded products. Without it, ~40% of revenue is invisible in any brand-level report or campaign.
- **Then test, don't guess:** A/B test masura's product pages against the patterns of top converters (descriptions, photos, reviews, shipping cost visibility).

## Limitations
- A session that buys several brands counts as a purchase for each of them, so brand-level conversion is higher than the overall rate (17%). Compare brands **with each other**, not with the total.
- Open funnel: a purchase may happen in a later session than the add-to-cart.
- 43% of events have no brand; no data on traffic channels, margins or costs → revenue impact is an estimate, not profit.

## What I'd do next
- Compare November with October to separate the Black Friday effect from normal behaviour
- `remove_from_cart` rate by brand — do shoppers actively remove masura products?
- Average order value by brand alongside conversion (a balancing KPI, so conversion isn't improved at the cost of basket value)

## Files
- `02_funnel_by_brand.pbix` — Power BI report (Power Query steps + DAX measures)
- `images/` — charts
