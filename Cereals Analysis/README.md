<div align="center">

# 🥣 Breakfast Cereals: Nutrition & Rating EDA

**77 cereals analyzed: which nutrients lift consumer ratings and which pull them down?**

</div>

---

## 🧾 The data

[`cereal.csv`](cereal.csv) — **77 cereals × 16 columns** covering manufacturer (`mfr`), type (`C` cold / `H` hot), calories, sugar, fiber, protein, fat, sodium, potassium, vitamins, shelf, and consumer `rating` (0–100). See [Data Description.md](Data%20Description.md).

## ✨ Key findings

- 🥄 **Sugar has the strongest negative link with rating** (**r = −0.76**), followed by **calories (r = −0.69)**, **fat (−0.41)**, and **sodium (−0.40)**.
- 💪 **Fiber lifts rating the most** (**r = +0.58**), followed by **protein (+0.47)** and **potassium (+0.38)**.
- 🏆 **Top 3 rated cereals:** *All-Bran with Extra Fiber* (**93.7**), *Shredded Wheat 'n'Bran* (**74.5**), and *Shredded Wheat spoon size* (**72.8**).
- 🏷️ **Largest manufacturers:** **K (Kellogg's): 23** entries and **G (General Mills): 22** entries — together accounting for **58%** of the dataset.

## 📊 Charts

### Sugar vs consumer rating

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/sugar_vs_rating_dark.png"><img src="images/sugar_vs_rating.png" width="88%" alt="Scatter plot of sugar per serving vs cereal consumer rating"></picture></p>

### Nutrient correlations with rating

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/nutrient_correlations_dark.png"><img src="images/nutrient_correlations.png" width="88%" alt="Pearson correlation of each nutrient with cereal rating"></picture></p>

## 🚀 Run it

```bash
pip install -r ../requirements.txt
jupyter notebook "Cereals In Depth Analysis.ipynb"
```

For all 17 explorations, see the [main README](../README.md).
