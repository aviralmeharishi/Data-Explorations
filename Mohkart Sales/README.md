<div align="center">

# 🛒 MohKart E-Commerce: Customer Segmentation EDA

**100,000 orders across 49 Indian cities (₹688 Cr total revenue): product concentration, device split, and city revenue.**

</div>

---

## 🧾 The data

[`Data Set.csv`](Data%20Set.csv) — **100,000 orders × 9 useful columns** (plus one empty `Unnamed: 9` column dropped during cleaning) covering `CustomerID`, `Age`, `Device`, `City`, `Product` (49 items), `Price`, `Quantity`, `PurchaseDate`, and `BrowsingTime`. See [Data Description.md](Data%20Description.md).

- **Total revenue (`Price × Quantity`):** **₹688 Cr** (`₹6.88B`).
- **Average customer age:** **44.1**.
- **Device split:** remarkably even — Tablet **33,570**, Desktop **33,416**, Mobile **33,014** orders.

## ✨ Key findings

- 📺 **High-ticket electronics dominate revenue:** **Television (₹122.5 Cr)** and **Laptop (₹96.8 Cr)** alone generate nearly **32%** of total revenue.
- 🏙️ **Even geographic footprint:** Top 10 cities (`Surat` ₹15.6 Cr down to `Vijayawada` ₹14.7 Cr) all sit within **~₹1 Cr** of each other — typical of balanced/synthetic retail data.
- 📱 **No single dominant device:** Desktop (`₹231.6 Cr`), Tablet (`₹228.7 Cr`), and Mobile (`₹227.8 Cr`) each drive roughly a third of revenue.

## 📊 Charts

### Top 12 products by total revenue

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/revenue_by_product_dark.png"><img src="images/revenue_by_product.png" width="92%" alt="MohKart top 12 products by revenue in crore rupees"></picture></p>

### Orders by device & top 10 cities

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/device_and_cities_dark.png"><img src="images/device_and_cities.png" width="96%" alt="MohKart orders by device and top 10 cities by revenue"></picture></p>

## 🚀 Run it

```bash
pip install -r ../requirements.txt
jupyter notebook "MohKart Customer Segmentation.ipynb"
```

See [Disclaimer.md](Disclaimer.md) and the [main README](../README.md).
