<div align="center">

# 🏦 Bank Customer Churn: Case Study EDA

**10,000 bank customers: who leaves, where churn concentrates, and why product count matters.**

</div>

---

## 🧾 The data

[`Churn_Modelling.csv`](Churn_Modelling.csv) — **10,000 customers × 14 columns** covering credit score, geography (France, Germany, Spain), age, tenure, balance, number of products, active membership, and `Exited`.

- **Overall churn rate:** **20.37%** (**2,037** customers left).
- **Average age:** **44.8** (churned) vs **37.4** (stayed).

## ✨ Key findings

| Factor | Lowest Churn | Highest Churn |
| :--- | :--- | :--- |
| **Geography** | France: **16.2%** (n=5,014) | **Germany: 32.4%** (n=2,509) |
| **Active membership** | Active: **14.3%** | **Inactive: 26.9%** |
| **Products held** | 2 products: **7.6%** (n=4,590) | **3 products: 82.7%** · **4 products: 100.0%** |

## 📊 Charts

### Geography & active membership

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/geography_activity_dark.png"><img src="images/geography_activity.png" width="96%" alt="Bank customer churn rate by country and active membership"></picture></p>

Customers in **Germany** churn at **double the rate** of France or Spain (32.4% vs 16.2% / 16.7%). **Inactive members** are nearly **2× more likely** to leave than active members (26.9% vs 14.3%).

### Churn by number of bank products

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/by_products_dark.png"><img src="images/by_products.png" width="84%" alt="Customer churn rate by number of bank products"></picture></p>

Customers with **2 products** are the most loyal (**7.6%** churn). Holding **3 products** jumps churn to **82.7%** (n=266), and **all 60 customers with 4 products left** — a clear signal of product-fit or fee friction worth investigating.

## 🚀 Run it

```bash
git clone https://github.com/aviralmeharishi/Data-Explorations.git
cd "Data-Explorations/Customer Churn Case Study"
pip install -r ../requirements.txt
jupyter notebook "Customer Churn Case Study.ipynb"
```

See [Disclaimer.md](Disclaimer.md) and the [main README](../README.md).
