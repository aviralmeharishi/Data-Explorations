# Data Description: Chocolate Sales

The file has **1,094 rows** and **6 columns**. There are no missing values. Exact duplicate rows: 0.

| Column | Type | Non-null | Values / range | Meaning |
|---|---|---|---|---|
| Sales Person | text | 1,094 | 25 distinct values | Name of the salesperson who made the sale. |
| Country | text | 1,094 | Australia, Canada, India, New Zealand, UK, USA | Country the sale was made in. |
| Product | text | 1,094 | 22 distinct values | Chocolate product sold. |
| Date | text | 1,094 | 168 distinct values | Sale date as text in `dd-Mon-yy` format (for example 04-Jan-22). Needs converting to a date type. |
| Amount | text | 1,094 | 827 distinct values | Sale value as text with a `$` sign and thousands commas (for example `$5,320 `). Needs cleaning before it can be summed. |
| Boxes Shipped | integer | 1,094 | 1 to 709 | Number of boxes shipped for the sale. |

## Things to know before using it

- `Amount` is text, not a number. Strip the `$`, the commas and the trailing space, then convert.
- `Date` is text too, so parse it with an explicit format before grouping by month.
