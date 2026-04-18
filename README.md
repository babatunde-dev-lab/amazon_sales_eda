# Amazon Global Sales Analysis — Exploratory Data Analysis

A data analysis project exploring sales performance, discount behaviour, regional trends, and customer ratings across Amazon's global product categories using Python.

---

## Business Question

> _What drives revenue and customer behaviour across Amazon's global product categories, and where are the biggest opportunities for growth?_

---

## Dataset

| Property   | Detail                                                      |
| ---------- | ----------------------------------------------------------- |
| Source     | Kaggle — Amazon Sales Dataset                               |
| Records    | 50,000 orders                                               |
| Period     | January 2022 – December 2023                                |
| Categories | Books, Fashion, Sports, Beauty, Electronics, Home & Kitchen |
| Regions    | Asia, Europe, Middle East, North America                    |

---

## Tools & Libraries

- **Python 3**
- **Pandas** — data profiling, cleaning, and feature engineering
- **Matplotlib** — data visualisation
- **Seaborn** — chart styling and themes

---

## Analytical Pipeline

| Stage                   | Description                                                        |
| ----------------------- | ------------------------------------------------------------------ |
| 1.0 Data Profiling      | Shape, dtypes, nulls, duplicates, date range, formula verification |
| 2.0 Data Cleaning       | Datetime conversion, dtype correction, whitespace handling         |
| 3.0 Feature Engineering | Month, year, quarter, day of week, discount tier, revenue per unit |
| 4.0 EDA                 | Revenue performance, discount analysis, regional trends, ratings   |

---

## Key Findings

**1. Revenue is balanced across all categories — but Home & Kitchen wins on order value**
Beauty leads total revenue at ~$5.55M, but the gap between the highest (Beauty) and lowest (Sports) category is less than 3%. No single category dominates; demand is distributed almost evenly across all six. However, **Home & Kitchen has the highest average order value**, meaning customers spend more per transaction there even though it doesn't top total revenue.
![Beauty is the Highest selling Category](images/Total%20Revenue_by_Category.png)
![Home * Kitchen](images/OrderValue_by_Category.png)
_A BarPlot and LinePlot showcasing Beauty and Home&Kitchen as the Categories with the Higest revenue and Order value respectively._

---

**2. Higher discounts do not drive more sales**
There is no consistent relationship between discount level and quantity sold. The Low discount tier (0–10%) generates more total revenue than Medium or High tiers; suggesting that heavy discounting is reducing margins without proportionally increasing volume.
![discount_tier](images/Revenue_by_discountLevel.png)
_A BarPlot showcasing the Low Discount tier as the tier generating the most revenue._

**3. The Middle East is the highest-value region despite not being the largest**
The Middle East generates the most total revenue and has the highest average order value across all regions, while Asia has the largest customer count. This means Middle Eastern customers spend more per order on average; a valuable but potentially underserved segment.
![middle-east](images/Revenue_Middle-East.png)

Payment method preferences vary by region: Wallet dominates globally but UPI leads in Asia and Debit Card is stronger in Europe; suggesting payment infrastructure and customer habits differ meaningfully across markets.
![payment_method](images/payment_method.png)

---

## Limitations

This dataset is synthetic, The near-uniform distribution of orders across categories, regions, and payment methods is likely by design rather than a reflection of real market behaviour. The findings here however establish a valid analytical framework.

---

## Conclusion

The Analysis in this project reveals that Amazon's revenue is remarkably stable across product categories and regions, that discounting strategy has little measurable impact on sales volume, and that the Middle-East represents a high-value market worth deeper investment.

> _NB: This project was structured to demonstrate analytics workflow in Python. In a production environment, transformation and visualisation stages might be consolidated into a BI tool like Power BI depending on team tooling._
