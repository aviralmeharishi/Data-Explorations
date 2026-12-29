<div align="center">

# 📦 Appliance Shipments: Quarterly Time Series

**A first look at a time series: quarterly appliance shipments, broken into trend, seasonality and noise.**

</div>

---

> [!NOTE]
> This is a guided practice exercise from my Great Learning course on time series. The questions came from the course, and the answers and charts are mine.

## 🧾 The data

20 quarters of shipment counts, from 1985–1987 and 1998–1999 (`ApplianceShipments.csv`: `Quarter`, `Year`, `Shipments`).

## ✨ What the data says

- 📈 Shipments grew from about **16,500 a year in 1985 to 18,300 in 1999**.
- 🌤️ **Q2 is the busiest quarter** (about 4,670 on average) and Q4 is the quietest (about 4,250). The same pattern repeats every year, which is the seasonality.
- 🧩 An additive decomposition with a period of 4 splits the series into a rising trend, a steady quarterly cycle and small leftover noise.

## 📊 Charts

### Quarterly shipments over time

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/shipments_series_dark.png"><img src="images/shipments_series.png" width="94%" alt="Quarterly appliance shipments 1985-1987 and 1998-1999"></picture></p>

### Seasonality by quarter

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/seasonality_by_quarter_dark.png"><img src="images/seasonality_by_quarter.png" width="80%" alt="Average quarterly appliance shipments showing Q2 peak"></picture></p>

## 🛠️ What the notebook does

1. Turns `Year` + `Quarter` into a proper date index.
2. Plots the series against its mean and median.
3. Compares the quarters with bar charts and box plots, overall and year by year.
4. Decomposes the series with `statsmodels`' `seasonal_decompose`.

## 🚀 Run it

```bash
pip install pandas numpy matplotlib seaborn statsmodels
```

Then open `Appliance Shipments Forecasting.ipynb`. The CSV sits in the same folder.
