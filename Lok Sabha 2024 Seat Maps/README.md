<div align="center">

# 🗳️ Lok Sabha 2024: Seat Maps of India

**Scraped the Election Commission's results, stored them in SQLite, checked that they add up to 543, and drew a map for every state and UT.**

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Maps](https://img.shields.io/badge/maps-74-orange)

<img src="assets/india_party_map.png" width="900" alt="Leading party in every state and UT, Lok Sabha 2024">

</div>

---

## 🔁 The pipeline

```mermaid
flowchart LR
    A[ECI results site] -->|scrape 36 pages| B[Clean the tables]
    B --> C[(SQLite: ls2024.db)]
    C --> D{Quality gate:<br/>every state adds up,<br/>India adds up to 543}
    D -->|pass| E[36 party maps]
    D -->|pass| F[36 alliance maps]
    D -->|pass| G[2 national maps]
```

- **Extract:** reads ECI's party-wise result page for every state and UT. ECI blocks scripts, so the notebook also accepts pages saved from the browser (a small console snippet is included).
- **Load:** saves everything in SQLite, so a re-run skips the pages it already has.
- **Check:** if any state's seats don't match its number of constituencies, or the country total isn't 543, the notebook stops. A map built on wrong numbers is worse than no map.
- **Draw:** each state's outline is split into bands in proportion to the seats each party won, with one square for every seat.

## 📊 The numbers

| | Seats |
|---|---|
| 🟧 **NDA** | **293** |
| 🟦 **INDIA** | **234** |
| ⬜ Others | 16 |

| Party | BJP | INC | SP | AITC | DMK | TDP |
|---|---|---|---|---|---|---|
| Seats | 240 | 99 | 37 | 29 | 22 | 16 |

- No party crossed 272 alone. The BJP won 240, so the government depends on its allies.
- **Uttar Pradesh** decided the result. The SP won 37 of 80 seats there, more than the BJP's 33.
- The BJP won **every** seat in Madhya Pradesh (29), Delhi (7), Himachal (4) and Uttarakhand (5), but **none** in 11 states and UTs, including Tamil Nadu, Punjab and Manipur.

## 🗺️ One map per state

<p align="center"><img src="assets/uttar_pradesh_party.png" width="700" alt="Uttar Pradesh seat map"></p>

The notebook draws 36 party-wise maps and 36 alliance-wise maps. Here is the alliance view of the whole country:

<p align="center"><img src="assets/india_alliance_map.png" width="800" alt="Alliance-wise map of India"></p>

## 📂 Files

| File | What it is |
|---|---|
| `ls2024_seat_maps.ipynb` | the full pipeline: scrape, store, check, draw |
| `ls2024_party_by_state.csv` | seats per party in every state and UT |
| `ls2024_alliance_by_state.csv` | NDA / INDIA / Others in every state and UT |

## 🚀 Run it

1. Put an `india_states.geojson` file with the official boundaries of India next to the notebook.
2. Run all the cells. The database and the map folders are created as it runs.

> [!NOTE]
> These are numbers, not opinions. Seat counts come from the [Election Commission of India](https://results.eci.gov.in/PcResultGenJune2024/), and the boundaries follow the official map of India. The alliance grouping is a manual reading of the 2024 blocs. See [Disclaimer.md](Disclaimer.md).
