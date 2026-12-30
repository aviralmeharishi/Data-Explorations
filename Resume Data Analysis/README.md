<div align="center">

# 📄 Resume Data Analysis: EDA

**12,345 resumes analyzed: skill frequencies, education levels, and average job-fit score.**

</div>

---

## 🧾 The data

[`resume_dataset_raw.csv`](resume_dataset_raw.csv) — **12,345 rows × 9 columns** covering `skills`, `education`, `experience`, `certifications`, `past_roles`, `projects_count`, `resume_text`, and `job_fit_score` (mean **77.4**, median **77.7**). See [DataDescription.md](DataDescription.md).

> **Honest note:** Skill counts (`3,255–3,407` each) and past-role counts (`2,254–2,384` each) are nearly uniform across the dataset, and `resume_text` contains placeholder text — this is a **synthetic benchmark dataset**, so patterns reflect how the data was generated rather than a real hiring market.

## ✨ Key findings

- 🎓 **Clear 10-point education step:** `PhD` (**83.7**, n=1,273) and `Master` (**83.2**, n=3,632) average nearly **10 points higher** on `job_fit_score` than `Bachelor` (**73.5**, n=6,153) and `High School` (**73.3**, n=1,287).
- 🧰 **Top listed skills:** `SQL` (**3,407**), `Flask` (**3,399**), `GCP` (**3,396**), `Machine Learning` (**3,381**), `NLP` (**3,354**), and `Python` (**3,339**).
- 💼 **Role balance:** `AI Researcher` (**2,384**), `Data Analyst` (**2,319**), `ML Engineer` (**2,304**), `Software Developer` (**2,300**), and `Data Scientist` (**2,254**).

## 📊 Charts

### Top 12 skills across 12,345 resumes

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/top_skills_dark.png"><img src="images/top_skills.png" width="92%" alt="Top 12 skills listed across 12,345 resumes"></picture></p>

### Average job-fit score by education level

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/job_fit_by_education_dark.png"><img src="images/job_fit_by_education.png" width="86%" alt="Average job-fit score by education level"></picture></p>

## 🚀 Run it

```bash
pip install -r ../requirements.txt
jupyter notebook "Resume Data Analysis.ipynb"
```

See [Disclaimer.md](Disclaimer.md) and the [main README](../README.md).
