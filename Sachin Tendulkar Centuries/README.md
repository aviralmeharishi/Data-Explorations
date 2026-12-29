<div align="center">

# 🏏 Sachin Tendulkar's 100 Centuries: EDA

**All 100 international centuries (51 Tests, 49 ODIs) broken down by opposition, format, venue, and match outcome.**

</div>

---

## 🧾 The data

[`Sachin_Tendulkar_Centuries.csv`](Sachin_Tendulkar_Centuries.csv) — **100** international hundreds (**average score: 135.6**, highest: **248***). See [Data Description.md](Data%20Description.md).

## ✨ Key findings

| Metric | Value |
| :--- | :--- |
| Format split | **51 Test** · **49 ODI** |
| Match outcomes | **53 Won** (53%) · **25 Lost** · **20 Drawn** · **1 Tied** · **1 No result** |
| Venue split | **42 Home** · **41 Away** · **17 Neutral** |
| Man of the Match | **45 times** (45%) |
| Top opponents | **Australia (20)** · **Sri Lanka (17)** · **South Africa (12)** |

## 📊 Charts

### Centuries by opposition (Test vs ODI)

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/by_opponent_dark.png"><img src="images/by_opponent.png" width="92%" alt="Sachin Tendulkar's 100 centuries by opponent, Test vs ODI"></picture></p>

Australia conceded the most (**20**: 11 Test, 9 ODI), followed by Sri Lanka (**17**) and South Africa (**12**). Notice how his Test centuries dominate against England (7 of 9) and Bangladesh (5 of 6), while ODI tons lead against Pakistan (5 of 7) and Kenya (4 of 4).

### Match outcomes when Sachin scored a century

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/match_results_dark.png"><img src="images/match_results.png" width="84%" alt="Match outcomes when Sachin Tendulkar scored a century"></picture></p>

India won **53%** of the matches in which Sachin reached three figures, drew **20%** (Tests), and lost only **25%**.

## 🛠️ Tools & Run it

```bash
pip install -r ../requirements.txt
jupyter notebook "Sachin Tendulkar Centuries.ipynb"
```

Built with `pandas`, `matplotlib`, and `seaborn`. For all 17 explorations, see the [main README](../README.md).
