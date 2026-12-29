<div align="center">

# 🧠 What Goes With Depression? A Survey EDA

**2,556 survey answers from students and working professionals: who reports depression, and what goes with it.**

</div>

---

## ❓ The question

The survey asks about pressure at work or college, sleep, diet, money worries and family history, and whether the person has depression. The goal is to find which of these go together with depression, and then to prepare the data for a model.

## ✨ What the data says

Overall, **17.8%** of the people in the survey report depression. But the rate changes a lot from group to group:

| Factor | Lowest | Highest |
|---|---|---|
| 🎓 **Students vs working** | Working: 9.9% | **Students: 50.2%** |
| 📚 **Academic pressure (students)** | Level 1: 17% | **Level 5: 85%** |
| 💼 **Work pressure (professionals)** | Level 1: 3% | Level 5: 20% |
| 🎂 **Age** | 45–60: 1% | **18–25: 53%** |
| 💸 **Financial stress** | Level 1: 10% | Level 5: 29% |
| 🥗 **Diet** | Healthy: 13% | Unhealthy: 23% |
| 😴 **Sleep** | More than 8 hours: 15% | Less than 5 hours: 22% |
| 👪 **Family history** | No: 17% | Yes: 19% (almost no difference) |

**In short:**
- Young students under heavy academic pressure are the group at highest risk. Pressure goes up step by step, and so does depression.
- Money stress, poor diet and short sleep each raise the rate a little.
- Family history barely matters in this data, which is a surprising result.
- A chi-square test found no link between profession and depression, so that column was dropped.


## 📊 Charts

### Pressure level: students vs working professionals

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/pressure_comparison_dark.png"><img src="images/pressure_comparison.png" width="92%" alt="Depression rate by pressure level, students vs professionals"></picture></p>

### Financial stress level

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/financial_stress_dark.png"><img src="images/financial_stress.png" width="86%" alt="Depression rate rises steadily with financial stress"></picture></p>

> [!NOTE]
> These are links in a survey, not causes. The data doesn't show whether pressure leads to depression or the other way round.

## 🛠️ What the notebook does

1. **Explore:** splits the data into students and professionals, since each group answers different questions.
2. **Visualise:** compares depression rates against each factor with stacked bar charts.
3. **Clean:** fills the questions that don't apply to a group, merges work and academic pressure into one feature, and groups 27 degrees into 4 levels.
4. **Test:** runs a chi-square test on profession versus depression.
5. **Prepare:** encodes and scales the data so it's ready for a model.

## 📂 Files

| File | What it is |
|---|---|
| `Depression case study.ipynb` | the full analysis |
| `final_depression_dataset_1.csv` | the survey data |
| `Data Description.md` | what each column means |

---

<div align="center">

💙 **If you're struggling, please talk to someone.** In India, **Tele-MANAS** is free and open 24×7: call **14416** or **1-800-891-4416**.

</div>
