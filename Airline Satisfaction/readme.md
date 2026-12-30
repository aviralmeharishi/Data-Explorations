<div align="center">

# ✈️ Airline Passenger Satisfaction: Exploratory Data Analysis

**Exploring 699,635 flights from Kaggle Playground Series S6E10: what actually separates happy flyers from unhappy ones?**

</div>

---

## 🧾 The data

**699,635 training rows × 23 columns** (`test.csv`: 299,844 rows) covering passenger demographics, flight details, delays, and 13 service ratings (0 to 5, where `0` means unrated). See [Data Description.md](Data%20Description.md).

- **Target (`satisfaction`):** reasonably balanced — `False` ~55.6% / `True` ~44.4%.
- **Duplicates:** **0**.
- **Missing values:** `Arrival Delay in Minutes` has **292** nulls (imputed using `Departure Delay` = 0 when departure had no delay, else median of the 10-minute departure-delay bucket).
- **Outliers:** kept, as long delays reflect real operational variation rather than data errors.

## ✨ What the data says

- 🧭 **Online boarding is the #1 driver** (Cramér's V = **0.654**), followed by **Class** (**0.556**), **Inflight wifi** (**0.470**), **Inflight entertainment** (**0.460**), **Type of travel** (**0.444**), and **Seat comfort** (**0.439**).
- 🚻 **Gender barely matters** (Cramér's V = **0.011**), and **Departure/Arrival time convenience** is nearly flat (**0.066**).
- 📐 **Effect size beats p-values at 700k rows:** Kruskal-Wallis and Chi-Squared flag *every* feature as significant (p ≪ 0.05), so Cramér's V separates meaningful drivers from noise.
- ⏱️ **Delay multicollinearity:** `Departure Delay` and `Arrival Delay` are **r = 0.96** correlated. Delays hurt satisfaction sharply once they cross ~7–10 minutes.
- 💺 **Cabin & trip shape:** Ages **40–60** and longer flights are happier; dissatisfaction peaks near age **25** and on short-to-medium haul flights (500–1,000 miles).

## 📈 Charts

### Feature strength (Cramér's V)

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/cramers_v_dark.png"><img src="images/cramers_v.png" width="92%" alt="Cramer V effect size for airline satisfaction drivers"></picture></p>

### Satisfaction rate by segment

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/segment_satisfaction_dark.png"><img src="images/segment_satisfaction.png" width="92%" alt="Airline satisfaction rate by passenger and trip segment"></picture></p>

## 📊 Top categorical drivers (Cramér's V)

| Feature | Cramér's V | Strength |
| :--- | ---: | :--- |
| Online boarding | **0.654** | Strong |
| Class | **0.556** | Strong |
| Inflight wifi service | 0.470 | Moderate–strong |
| Inflight entertainment | 0.460 | Moderate–strong |
| Type of Travel | 0.444 | Moderate–strong |
| Seat comfort | 0.439 | Moderate–strong |
| Departure/Arrival time convenient | 0.066 | Very weak |
| Gender | 0.011 | Negligible |

## 🛠️ What the notebook does

1. Downloads the Kaggle S6E10 dataset via API and inspects schema, balance, duplicates, outliers, and nulls.
2. Runs univariate and bivariate EDA across all 4 numeric features and 17 categorical/ordinal ratings.
3. Imputes `Arrival Delay in Minutes` conditionally from `Departure Delay in Minutes`.
4. Tests feature relevance with **Kruskal-Wallis** (numeric) and **Chi-Squared + Cramér's V** (categorical).

## 🚀 Run it

```bash
pip install -r ../requirements.txt
kaggle competitions download -c playground-series-s6e10
```

Keep `MyHelpers.py` alongside [`Airline Satisfaction - EDA.ipynb`](Airline%20Satisfaction%20-%20EDA.ipynb). For the modelling side (CatBoost **ROC-AUC 0.9581**), see the companion project in [`Machine-Learning`](https://github.com/aviralmeharishi/Machine-Learning/tree/main/Airline%20Shipment%20satisfaction).

See [Disclaimer.md](Disclaimer.md).
