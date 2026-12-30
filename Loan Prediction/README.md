<div align="center">

# 💳 Loan Payback Prediction: Exploratory Data Analysis

**Exploring 593,994 loan applications from Kaggle Playground Series S5E11: which borrower signals actually separate repaid loans from defaults?**

</div>

---

## 🧾 The data

**593,994 training rows × 13 columns** (`test.csv`: 254,569 rows) with 5 numeric features (`annual_income`, `debt_to_income_ratio`, `credit_score`, `loan_amount`, `interest_rate`) and 6 categorical features (`gender`, `marital_status`, `education_level`, `employment_status`, `loan_purpose`, `grade_subgrade`).

- **Duplicates:** **0**.
- **Target:** binary `loan_paid_back` (metric: `ROC-AUC`).
- **Outliers:** present mainly in `annual_income` (1.58%, max $393,400), `debt_to_income_ratio` (1.26%, max 0.63), and `credit_score` (0.07%, max 849).

## ✨ What the data says

- 💼 **`employment_status` dominates everything** (Cramér's V = **0.6568**, Mutual Information = **0.1806**). Repayment spans from **99.72%** at the highest group down to **7.76%** at the lowest — a **91.96 percentage-point gap**.
- 📉 **`debt_to_income_ratio` is the top numeric signal** (**r = −0.34**, MI = **0.0833**): repaid loans average **0.109** vs **0.167** for unpaid.
- 🏦 **`credit_score` and `grade_subgrade` come next:** repaid borrowers average **687.4** vs **655.0** (**r = +0.23**, Cramér's V = **0.31**); `grade_subgrade` repayment ranges from **95.71%** down to **60.41%** (**35.3 pp** gap).
- 🔁 **Overlap to know:** `credit_score` and `interest_rate` correlate strongly at **r = −0.54**, and together load **0.70** each on PC1 (explaining **30.96%** of numeric variance; PC2 adds **20.15%**).
- 🔇 **Near-zero standalone signal:** `loan_purpose` (V = **0.026**), `education_level` (V = **0.025**), `gender` (V = **0.007**), and `loan_amount` (**r ≈ 0.00**).

## 📈 Charts

### Feature strength against repayment (Cramér's V)

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/cramers_v_dark.png"><img src="images/cramers_v.png" width="92%" alt="Cramer V effect size for loan repayment predictors"></picture></p>

### Repayment rate gap inside categorical features

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/repayment_gaps_dark.png"><img src="images/repayment_gaps.png" width="86%" alt="Max minus min repayment rate gap by categorical feature"></picture></p>

## 📊 Feature strength summary

| Feature | Metric | Value | Signal |
| :--- | :--- | ---: | :--- |
| `employment_status` | Cramér's V / MI | **0.657** / **0.181** | Very strong |
| `credit_score` | Cramér's V / r | **0.310** / +0.23 | Moderate–strong |
| `grade_subgrade` | Cramér's V | **0.228** | Moderate |
| `debt_to_income_ratio` | Cramér's V / r | **0.180** / −0.34 | Moderate |
| `annual_income` | Cramér's V / r | 0.150 / +0.01 | Weak |
| `interest_rate` | Cramér's V / r | 0.050 / −0.13 | Weak |
| `loan_purpose` | Cramér's V | 0.026 | Negligible |
| `education_level` | Cramér's V | 0.025 | Negligible |
| `gender` | Cramér's V | 0.007 | Negligible |

> **Honest note:** Some markdown inference blocks inside the notebook were drafted with local Ollama (`llama3.1:latest`) and flagged as AI-generated — always trust the computed stats and charts above (for instance, the LLM text once suggested dropping `interest_rate` despite its `r = −0.13` link with repayment and `r = −0.54` link with `credit_score`).

## 🚀 Run it

```bash
pip install -r ../requirements.txt
kaggle competitions download -c playground-series-s5e11
```

Open [`Loan Payback EDA.ipynb`](Loan%20Payback%20EDA.ipynb). For the full 18-model race and 5-fold tuned blend (**OOF ROC-AUC 0.9233**), see [`Machine-Learning/Loan Payback Prediction`](https://github.com/aviralmeharishi/Machine-Learning/tree/main/Loan%20Payback%20Prediction).

See [disclaimer.md](disclaimer.md).
