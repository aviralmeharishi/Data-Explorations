<div align="center">

# 🍫 Chocolate Sales Analysis: EDA

**1,094 shipments totaling $6.18M and 177,007 boxes across 6 countries.**

</div>

---

## 🧾 The data

[`Chocolate Sales.csv`](Chocolate%20Sales.csv) — **1,094 transactions × 6 columns** (`Sales Person`, `Country`, `Product`, `Date`, `Amount`, `Boxes Shipped`). Cleaning strips `$` and commas from `Amount` and parses `Date`. See [Data Description.md](Data%20Description.md).

## ✨ Key findings

| Metric | Value |
| :--- | :--- |
| Total revenue | **$6.18M** |
| Total boxes shipped | **177,007** |
| Top country | **Australia ($1.14M)** — all 6 markets lie within ~$0.19M |
| Top product | **Smooth Sliky Salty ($350K)**, followed by 50% Dark Bites (**$342K**) |
| Top salespeople | **Ches Bonnell ($321K)** · **Oby Sorrel ($317K)** · **Madelene Upcott ($316K)** |

## 📊 Charts

### Revenue by country

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/by_country_dark.png"><img src="images/by_country.png" width="88%" alt="Chocolate sales revenue across 6 countries"></picture></p>

Revenue is remarkably balanced across all six markets: **Australia ($1.14M)** leads, while **New Zealand ($0.95M)** sits less than **$0.2M** behind.

### Top 8 products by revenue

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/top_products_dark.png"><img src="images/top_products.png" width="92%" alt="Top 8 chocolate products by total revenue"></picture></p>

## 🚀 Run it

```bash
pip install -r ../requirements.txt
jupyter notebook "Chocolate Sales.ipynb"
```

For all 17 explorations, see the [main README](../README.md).
