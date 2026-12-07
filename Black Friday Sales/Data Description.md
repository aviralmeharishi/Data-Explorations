# Data Description: Black Friday Sales

The file has **550,068 rows** and **12 columns**. Missing values: `Product_Category_2` (173,638), `Product_Category_3` (383,247). Exact duplicate rows: 0.

| Column | Type | Non-null | Values / range | Meaning |
|---|---|---|---|---|
| User_ID | integer | 550,068 | 1e+06 to 1.00604e+06 | Customer identifier. One customer appears on many rows, one row per product bought. |
| Product_ID | text | 550,068 | 3,631 distinct values | Product identifier. |
| Gender | text | 550,068 | F, M | Customer gender (F or M). |
| Age | text | 550,068 | 0-17, 18-25, 26-35, 36-45, 46-50, 51-55, 55+ | Customer age group, stored as a range label rather than a number. |
| Occupation | integer | 550,068 | 0 to 20 | Customer occupation as an anonymised code (0 to 20). The source does not say which job each code is. |
| City_Category | text | 550,068 | A, B, C | City type the customer lives in (A, B or C). The source does not say what the letters stand for. |
| Stay_In_Current_City_Years | text | 550,068 | 0, 1, 2, 3, 4+ | Years the customer has lived in the current city. Text, because the top group is '4+'. |
| Marital_Status | integer | 550,068 | 0, 1 | 0 = single, 1 = married. |
| Product_Category_1 | integer | 550,068 | 1 to 20 | Main category of the product, anonymised code. |
| Product_Category_2 | integer | 376,430 | 2 to 18 | Second category of the product, anonymised code. Blank for many rows. |
| Product_Category_3 | integer | 166,821 | 3 to 18 | Third category of the product, anonymised code. Blank for most rows. |
| Purchase | integer | 550,068 | 12 to 23961 | Purchase amount for that row. The source does not state the currency. |

## Things to know before using it

- Rows are purchases, not customers. Count distinct `User_ID` values when you want customer-level numbers.
- `Product_Category_2` and `Product_Category_3` are blank for a large share of rows. A blank most likely means the product has no second or third category rather than a data error, so check before filling it.
- `Age`, `City_Category` and `Stay_In_Current_City_Years` are text labels. They have a natural order, so sort them deliberately (for example `0-17` before `18-25`) instead of alphabetically.
