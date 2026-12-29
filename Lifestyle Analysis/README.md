<div align="center">

# 🥗 Lifestyle & Obesity: EDA

**10,310 records of eating habits, physical activity, water intake, and weight categories.**

</div>

---

## 🧾 The data

[`ObesityDataSet_raw_and_data_sinthetic.csv`](ObesityDataSet_raw_and_data_sinthetic.csv) — **10,310 rows × 18 columns** covering demographics, diet (`FAVC`, `FCVC`, `CAEC`), activity (`FAF`), screen time (`TUE`), water intake (`CH2O`), transport (`MTRANS`), and `NObeyesdad` (7 weight categories). See [data_description.md](data_description.md).

> ⚠️ **Data quality flag:** Checking duplicates (ignoring `Id`) reveals **7,367 exact duplicate rows (71.5%)** in this dataset — keep this in mind before training any ML model on it (documented further in [`Machine-Learning/Obesity and Life Style Prediction`](https://github.com/aviralmeharishi/Machine-Learning/tree/main/Obesity%20and%20Life%20Style%20Prediction) and fixed in [BodyScope](https://github.com/aviralmeharishi/bodyscope-your_ai_health_companion)).

## ✨ Key findings

- 🏃 **Physical activity (`FAF`) drops steadily** from **1.24** (`Normal_Weight`) and **1.26** (`Insufficient_Weight`) down to **0.67** in `Obesity_Type_III`.
- 💧 **Water intake (`CH2O`) alone does not separate healthy from obese groups** — in fact, `Obesity_Type_III` averages **2.21** vs **1.86** for `Normal_Weight`.
- ⚖️ **Largest classes:** `Overweight_Level_I` (**3,120**) and `Insufficient_Weight` (**2,714**); smallest: `Obesity_Type_II` (**520**).

## 📊 Charts

### Record count across weight categories

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/class_distribution_dark.png"><img src="images/class_distribution.png" width="92%" alt="Record counts across 7 weight categories"></picture></p>

### Physical activity & water intake by weight category

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/habits_by_level_dark.png"><img src="images/habits_by_level.png" width="92%" alt="Average physical activity and water intake by weight category"></picture></p>

## 🚀 Run it

```bash
pip install -r ../requirements.txt
jupyter notebook "Lifestyle Analysis.ipynb"
```

See [Disclaimer.md](Disclaimer.md) and the [main README](../README.md).
