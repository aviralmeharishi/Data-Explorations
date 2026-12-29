<div align="center">

# 🎓 Campus Placement Data: EDA

**10,000 student records: how CGPA, placement training, internships, and extracurriculars relate to getting placed.**

</div>

---

## 🧾 The data

[`placementdata.csv`](placementdata.csv) — **10,000 students × 12 columns** covering CGPA, internships, projects, workshops/certifications, aptitude score, soft-skills rating, extracurriculars, placement training, SSC/HSC marks, and `PlacementStatus` (ranges in [Data Description.md](Data%20Description.md)).

- **Overall placement rate:** **42.0%**.

## ✨ Key findings

| Factor | Lower Group | Higher Group |
| :--- | :--- | :--- |
| **CGPA** | ≤ 6.5: **14.0%** | > 8.5: **79.1%** |
| **Extracurricular activities** | No: **13.7%** | **Yes: 62.0%** |
| **Placement training** | No: **15.6%** | **Yes: 51.6%** |
| **Internships** | 0–1 internships: **~33%** | **2 internships: 69.7%** |

## 📊 Charts

### Placement rate by CGPA range

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/by_cgpa_dark.png"><img src="images/by_cgpa.png" width="92%" alt="Placement rate climbs steeply with CGPA across 10,000 students"></picture></p>

Placement odds jump sharply once CGPA crosses **7.5–8.0** (**38.3%** → **67.4%** at 8.0–8.5 → **79.1%** above 8.5).

### Placement training & extracurricular activities

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/training_activities_dark.png"><img src="images/training_activities.png" width="88%" alt="Placement rate by training and extracurricular activities"></picture></p>

Students who completed **placement training** are over **3× more likely** to be placed (**51.6%** vs **15.6%**), and those active in **extracurriculars** see **62.0%** vs **13.7%**.

> Note: These are observed associations in the dataset, not proof of causation — stronger students may self-select into training, activities, and multiple internships.

## 🚀 Run it

```bash
pip install -r ../requirements.txt
jupyter notebook "Placement Data EDA.ipynb"
```

For the modelling companion (Naive Bayes & boosted trees), see [`Machine-Learning/Placement`](https://github.com/aviralmeharishi/Machine-Learning/tree/main/Placement). See also the [main README](../README.md).
