<div align="center">

# 💰 Global Data Science Salaries: EDA

**565 deduplicated roles across 2020–2022: how experience, remote work, and title move compensation in USD.**

</div>

---

## 🧾 The data

[`ds_salaries.csv`](ds_salaries.csv) — **607** raw records (**42 duplicates removed** → **565 unique records**, zero missing values). All pay standardized to `salary_in_usd`. See [Data Description.md](Data%20Description.md).

## ✨ Key findings

| Experience Level | Records | Median USD | Mean USD |
| :--- | ---: | ---: | ---: |
| Entry (`EN`) | 88 | **$56,500** | $61,643 |
| Mid (`MI`) | 208 | **$76,940** | $87,793 |
| Senior (`SE`) | 243 | **$135,000** | $138,375 |
| Executive (`EX`) | 26 | **$171,438** | $199,392 |

## 📊 Charts

### Median salary by experience level & remote ratio

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/experience_remote_dark.png"><img src="images/experience_remote.png" width="96%" alt="Median USD salary by experience level and remote ratio"></picture></p>

Median pay jumps **3× from Entry ($56.5K) to Executive ($171K)**. Notably, **fully remote roles (100%)** carry the highest median (**$111K**, n=346), ahead of fully in-office (**$98K**, n=121), while **hybrid (50%)** trails at **$68K** (n=98).

### Highest-paying data roles (≥5 records)

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/top_roles_dark.png"><img src="images/top_roles.png" width="92%" alt="Highest paying data roles by median USD salary"></picture></p>

Among roles with at least 5 records, **Head of Data ($200K)**, **Data Architect ($180K)**, and **Principal Data Scientist ($174K)** lead on median pay.

> Note: Sample sizes for some niche titles are small (`n = 5–12`), so treat role rankings as indicative rather than population averages.

## 🚀 Run it

```bash
pip install -r ../requirements.txt
jupyter notebook SALARIES.ipynb
```

For all 17 explorations, see the [main README](../README.md).
