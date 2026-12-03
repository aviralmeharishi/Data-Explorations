<div align="center">

# 🔍 Exploratory Data Analysis

**15 real datasets, from election results to Sachin's centuries. Each one is cleaned, questioned, charted and boiled down to findings you can act on.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0)
![SQL](https://img.shields.io/badge/SQL-4479A1?logo=mysql&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white)
![Projects](https://img.shields.io/badge/projects-15-success)

</div>

---

## ⭐ Start here

<table>
<tr>
<td width="50%" valign="top">

### 🗳️ [Lok Sabha 2024 Seat Maps](Lok%20Sabha%202024%20Seat%20Maps)
Scraped the Election Commission's results into SQLite, checked that every state adds up to 543, and drew **74 maps**: one per state and UT, plus national views by party and by alliance.

`web scraping` `SQLite` `geo maps` `data quality checks`

</td>
<td width="50%" valign="top">

<a href="Lok%20Sabha%202024%20Seat%20Maps"><img src="Lok%20Sabha%202024%20Seat%20Maps/assets/india_party_map.png" alt="Lok Sabha 2024 map"></a>

</td>
</tr>
<tr>
<td valign="top">

### 🏏 [Sachin Tendulkar: 100 Centuries](Sachin%20Tendulkar%20Centuries)
All 100 international hundreds (51 in Tests, 49 in ODIs): who he scored them against, where, and how often India won. Australia conceded the most, 20.

`sports analytics` `pandas` `seaborn`

</td>
<td valign="top">

### 🧠 [What Goes With Depression?](Depression)
A survey of 2,556 people. Half the students report depression, compared with 1 in 10 working people. Among students, the rate climbs from 17% to 85% as academic pressure rises.

`hypothesis testing` `feature engineering` `mental health`

</td>
</tr>
</table>

## 📂 All projects

### 🛒 Business and sales

| Project | The headline | Highlights |
|---|---|---|
| [**Customer Churn**](Customer%20Churn%20Case%20Study) | 20% of 10,000 bank customers left. In Germany it's 32%, and among customers with 3 or more products it's over 80%. | churn drivers, segment comparison |
| [**Black Friday Sales**](Black%20Friday%20Sales) | 5.5 lakh purchases by 5,891 shoppers. Men account for 77% of the spend, and the 26–35 age group for 40%. | big data with pandas, customer profiling |
| [**MohKart Customer Segmentation**](Mohkart%20Sales) | 1 lakh e-commerce orders across 49 cities, grouped into customer segments with hierarchical clustering. | Ward linkage, dendrograms |
| [**Zomato Restaurants**](Zomato%20Case%20Study) | 55,000+ restaurants in 98 cities. Bangalore has the most, and North Indian is the most common cuisine. | 2 lakh+ rows, ratings vs cost |
| [**Chocolate Sales**](Chocolate%20Sales) | $6.2 million of sales across 6 countries. Australia leads, and the gap between countries is small. | money parsing, salesperson ranking |
| [**Big Mart Sales**](Big%20Mart%20Sales) | Which item and outlet features drive sales across 10 stores. | missing values, t-test and chi-square |

### 👩‍💼 People and careers

| Project | The headline | Highlights |
|---|---|---|
| [**Placement Data**](Placement%20Data%20Analysis) | 10,000 students. Placement training lifts the placement rate from 16% to 52%, and a CGPA above 8 means 70% get placed. | what drives placement |
| [**Data Science Salaries**](Salary%20Analysis) | Median pay went from $76K (2020) to $120K (2022). Fully remote roles pay more than hybrid ones. | experience level, remote work, company size |
| [**Resume Analysis**](Resume%20Data%20Analysis) | 12,345 resumes: skill counts and job-fit scores, laying the groundwork for a resume scorer. | text parsing, skill counts |

### 🍎 Health and food

| Project | The headline | Highlights |
|---|---|---|
| [**Lifestyle and Obesity**](Lifestyle%20Analysis) | 10,310 records of eating and exercise habits against obesity level, with SQL queries in MySQL. | SQL + pandas, habit-by-habit comparison |
| [**Cereals**](Cereals%20Analysis) | Sugar is the biggest drag on a cereal's rating (correlation −0.76), and fibre is the biggest boost (+0.58). | correlations, t-tests |

### 📈 Time series

| Project | The headline | Highlights |
|---|---|---|
| [**Appliance Shipments**](Appliance%20Shipments%20Forecasting) | Quarterly shipments with a rising trend and a Q2 peak every year. | seasonal decomposition |

## 🧰 How each project is built

```mermaid
flowchart LR
    A[Raw data] --> B[Clean<br/>missing values, types, duplicates]
    B --> C[Explore<br/>one column at a time]
    C --> D[Compare<br/>two or more columns]
    D --> E[Test<br/>chi-square, t-test, correlation]
    E --> F[Findings<br/>in plain words]
```

Each folder has its own README with the findings, the notebook and the data, so you can open any one on its own.

## 🚀 Run any project

```bash
git clone https://github.com/aviralmeharishi/eda.git
cd eda
pip install pandas numpy matplotlib seaborn scipy scikit-learn statsmodels
jupyter notebook
```

Open a folder and run its notebook. The data sits next to it (Big Mart's README says where to download its data).

---

<div align="center">

Made by <a href="https://github.com/aviralmeharishi">Aviral Meharishi</a> · Also see my <a href="https://github.com/aviralmeharishi/sql">SQL case studies</a> and <a href="https://github.com/aviralmeharishi/machine-learning">ML projects</a>

</div>
