# **Airline Shipment Satisfaction**

## **Data Description**

This dataset contains airline customer travel details, service quality ratings (on a 0–5 scale), and flight delay metrics. The goal is to predict overall **satisfaction** (`True` or `False`) as a binary classification task.

| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | Integer | Unique identifier for each record. |
| `Gender` | Categorical | Gender of the customer (`Male`, `Female`). |
| `Customer Type` | Categorical | Loyalty status (`Loyal Customer`, `disloyal Customer`). |
| `Age` | Integer | Age of the customer in years. |
| `Type of Travel` | Categorical | Purpose of the trip (`Personal Travel`, `Business travel`). |
| `Class` | Categorical | Travel/service class (`Eco`, `Eco Plus`, `Business`). |
| `Flight Distance` | Integer | Total flight distance. |
| `Inflight wifi service` | Integer | Satisfaction rating for inflight Wi-Fi service (0–5). |
| `Departure/Arrival time convenient` | Integer | Satisfaction rating for departure and arrival times (0–5). |
| `Ease of Online booking` | Integer | Satisfaction rating for the online booking process (0–5). |
| `Gate location` | Integer | Satisfaction rating for gate location convenience (0–5). |
| `Food and drink` | Integer | Satisfaction rating for food and beverages (0–5). |
| `Online boarding` | Integer | Satisfaction rating for online boarding (0–5). |
| `Seat comfort` | Integer | Satisfaction rating for seat comfort (0–5). |
| `Inflight entertainment` | Integer | Satisfaction rating for inflight entertainment (0–5). |
| `On-board service` | Integer | Satisfaction rating for on-board staff service (0–5). |
| `Leg room service` | Integer | Satisfaction rating for leg room (0–5). |
| `Baggage handling` | Integer | Satisfaction rating for baggage/shipment handling (0–5). |
| `Checkin service` | Integer | Satisfaction rating for check-in service (0–5). |
| `Inflight service` | Integer | Satisfaction rating for overall inflight service (0–5). |
| `Cleanliness` | Integer | Satisfaction rating for cabin cleanliness (0–5). |
| `Departure Delay in Minutes` | Integer | Total delay at departure in minutes. |
| `Arrival Delay in Minutes` | Float | Total delay at arrival in minutes. |
| `satisfaction` | Boolean | Target variable indicating overall satisfaction (`True` / `False`). |
