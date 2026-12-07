# Data Description: Sachin Tendulkar Centuries

The file has **100 rows** and **14 columns**. There are no missing values. Exact duplicate rows: 0.

| Column | Type | Non-null | Values / range | Meaning |
|---|---|---|---|---|
| S.No. | integer | 100 | 1 to 100 | Which century this is, from 1 to 100. |
| Date | text | 100 | 100 distinct values | Match date as text in `dd-mm-yyyy` format. |
| Score | integer | 100 | 100 to 248 | Runs scored in the innings. |
| Strike Rate | decimal | 100 | 41.11 to 138.61 | Runs per 100 balls faced in the innings. |
| Type of Match | text | 100 | ODI, Test | ODI or Test. |
| Position | integer | 100 | 1, 2, 4, 5, 6 | Batting position. |
| Innings | integer | 100 | 1, 2, 3, 4 | Which innings of the match this was (1 to 4). |
| Dismissed | text | 100 | No, Yes | Whether he was dismissed in that innings (Yes or No). |
| Man of the Match | text | 100 | No, Yes | Whether he won the Man of the Match award (Yes or No). |
| Captain | text | 100 | No, Yes | Whether he was captain in that match (Yes or No). |
| Against | text | 100 | Australia, Bangladesh, England, Kenya, Namibia, New Zealand, Pakistan, South Africa, Sri Lanka, West Indies, Zimbabwe | Opposition team. |
| Venue | text | 100 | 59 distinct values | Ground and city. |
| H/A/N | text | 100 | Away, Home, Neutral | Home, Away or Neutral venue. |
| Result | text | 100 | Drawn, Lost, No result, Tied, Won | Match result for India (Won, Lost, Drawn, Tied or No result). |

## Things to know before using it

- The raw file has 101 rows. The last row is completely empty, so this description counts the 100 real centuries. Drop that row before analysis.
- Numbers such as `S.No.`, `Position` and `Innings` are stored as decimals because of that empty row. Convert them back to integers after dropping it.
- `Date` is text, so parse it before looking at trends over the years.
- Test and ODI innings sit in the same table. Strike rate and score mean different things in the two formats, so split by `Type of Match` before comparing.
