<div align="center">

# 🍽️ Zomato Restaurants India: Case Study EDA

**211,944 raw records deduplicated to 60,417 unique listings across 98 Indian cities.**

</div>

---

## 🧾 The data

[`ZomatoRestaurantsIndia.csv.gz`](ZomatoRestaurantsIndia.csv.gz) — **211,944** raw rows containing **151,527 exact duplicates** → **60,417 unique listings** across **98 cities** and **3,731 localities** (`40,965` unique restaurant names).

- **Average aggregate rating:** **3.03 / 5**.
- **Top rating text:** **Good** (`17,569` listings).
- **Most frequent chain:** **Domino's Pizza** (`413` listings).
- **Top cuisine string:** **North Indian** (`4,587`), followed by *Fast Food* (`2,137`) and *North Indian, Chinese* (`1,720`).

## ✨ Key findings

- 🏙️ **Chennai leads listings (`2,612`)**, ahead of **Mumbai (`2,538`)** and **Bangalore (`2,365`)**, followed by Pune (`1,911`) and New Delhi (`1,847`).
- 🥡 **Quick Bites (`15,477`) and Casual Dining (`13,763`)** account for half of all listings with an establishment tag — far ahead of Cafés (`4,644`) and Fine Dining (`1,656`).
- 💰 Higher `average_cost_for_two` and higher `votes` both correlate positively with `aggregate_rating`.

## 📊 Charts

### Top 10 cities by unique restaurant listings

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/top_cities_dark.png"><img src="images/top_cities.png" width="92%" alt="Top 10 Indian cities on Zomato by deduplicated listings"></picture></p>

### Most common restaurant formats

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/top_establishments_dark.png"><img src="images/top_establishments.png" width="92%" alt="Most common Zomato restaurant formats in India"></picture></p>

## 🚀 Run it

```bash
pip install -r ../requirements.txt
jupyter notebook "EDA - Case Study - Zomato Dataset.ipynb"
```

See [Disclaimer.md](Disclaimer.md) and the [main README](../README.md).
