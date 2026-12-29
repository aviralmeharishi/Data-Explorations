<div align="center">

# 🛒 Black Friday Sales: EDA

**550,068 transactions totaling $5.10B: who spends the most, by age, gender, and city tier.**

</div>

---

## 🧾 The data

[`Black Friday Sales.csv`](Black%20Friday%20Sales.csv) — **550,068 rows × 12 columns** covering customer demographics, city category (`A`/`B`/`C`), marital status, product categories, and `Purchase` amount (mean **$9,264**). See [Data Description.md](Data%20Description.md).

## ✨ Key findings

| Metric | Value |
| :--- | :--- |
| Total purchase value | **$5.10B** (avg **$9,264** per transaction) |
| Gender split of spend | **Men: 76.7%** · **Women: 23.3%** |
| Top age group | **26–35: 39.9%** (**$2.03B**), followed by 36–45 (**20.1%**) |
| Top city tier | **City B: $2.12B**, City C: **$1.66B**, City A: **$1.32B** |

## 📊 Charts

### Total spend by age group

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/spend_by_age_dark.png"><img src="images/spend_by_age.png" width="92%" alt="Black Friday total spend by age group"></picture></p>

Shoppers aged **26–35** account for nearly **40% of all revenue ($2.03B)** — roughly double the next-largest age bracket (36–45, **$1.03B**).

### Spend share by gender & city category

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/gender_city_dark.png"><img src="images/gender_city.png" width="96%" alt="Black Friday spend by gender and city category"></picture></p>

Men generate **76.7%** of total recorded spend (largely driven by higher transaction volume). **City Category B** leads revenue at **$2.12B**.

## 🚀 Run it

```bash
pip install -r ../requirements.txt
jupyter notebook "Black Friday Sales.ipynb"
```

For all 17 explorations, see the [main README](../README.md).
