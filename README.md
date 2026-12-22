# Customer Shopping Behavior Analysis

This project studies **3,900 customer purchase records** to answer business questions: who spends, what sells, and whether discounts and subscriptions go along with higher spending.

**Workflow:** CSV → cleaning in pandas → PostgreSQL → SQL analysis → Power BI dashboard

## Dataset
`customer_shopping_behavior.csv` has 3,900 rows and 18 columns.

| Group | Columns |
|---|---|
| Customer | Customer ID, Age, Gender, Location |
| Product | Item Purchased, Category, Size, Color, Season |
| Purchase | Purchase Amount (USD), Payment Method, Shipping Type |
| Behavior | Review Rating, Subscription Status, Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases |

## Data Preparation (`customer_behavior_python.ipynb`)
1. Explored the data with `head`, `info`, `describe` and null checks.
2. Filled 37 missing review ratings with the median rating of the same category.
3. Converted column names to lowercase with underscores.
4. Added `age_group` (four equal-sized age quartiles).
5. Added `purchase_frequency_days` (for example, Weekly = 7).
6. Dropped `promo_code_used`, which was identical to `discount_applied`.
7. Loaded the result into the PostgreSQL table `customer`.

## Business Questions (`customer_behavior_sql.sql`)
1. How much revenue comes from male and female customers?
2. Which customers used a discount but spent at least the average amount?
3. Which 5 products have the highest average rating?
4. How does average spend differ between Standard and Express shipping?
5. Do subscribers spend more than non-subscribers?
6. Which 5 products are most often bought with a discount?
7. How many customers are New, Returning or Loyal?
8. What are the top 3 products in each category?
9. Are repeat buyers (more than 5 previous purchases) likely to subscribe?
10. How much revenue does each age group contribute?

## Key Findings
- **Total revenue:** $233,081, with an average purchase of $59.76.
- **Gender:** male customers bring $157,890 and female customers $75,191. The gap comes from customer count (2,652 vs 1,248), as average spend is similar.
- **Subscriptions:** subscribers do not spend more on average ($59.49 vs $59.87).
- **Discounts:** 839 purchases used a discount and were still at or above the average amount. Hats have the highest discount rate (50%).
- **Ratings:** Gloves (3.86), Sandals (3.84) and Boots (3.82) rate highest.
- **Shipping:** average spend is $60.48 for Express and $58.46 for Standard.
- **Segments:** 83 New (1 previous purchase), 701 Returning (2–10) and 3,116 Loyal (more than 10).
- **Category:** Clothing earns the most ($104,264), followed by Accessories ($74,200).
- **Age:** Young Adults contribute the most ($62,143), though the four groups are close.

## Tech Stack
Python (pandas), SQLAlchemy, PostgreSQL, Power BI, Jupyter Notebook

## Project Files
| File | Purpose |
|---|---|
| `customer_shopping_behavior.csv` | Raw data |
| `customer_behavior_python.ipynb` | Cleaning and loading |
| `customer_behavior_sql.sql` | Analysis queries |
| `Customer_Behavior_Dashboard.pbix` | Power BI dashboard |
| `Customer Shopping Behavior Analysis.pdf` | Project report |

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/prakash-kumar592/Customer-Behaviour-Analysis.git
   cd Customer-Behaviour-Analysis
   ```
2. Install packages: `pip install pandas sqlalchemy psycopg2-binary notebook`
3. Create a PostgreSQL database named `customer_behavior`.
4. Set the `DB_PASSWORD` environment variable to your PostgreSQL password.
5. Run all cells in `customer_behavior_python.ipynb`.
6. Run the queries from `customer_behavior_sql.sql` in pgAdmin.
7. Open the `.pbix` file in Power BI Desktop.

## Contact
Prakash Kumar · [LinkedIn](https://www.linkedin.com/in/prakash-kumar-2b72742ab/) · [GitHub](https://github.com/prakash-kumar592)
