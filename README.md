# E-commerce Pricing Strategy — Amazon India

A discount strategy report for an online seller. It answers whether bigger discounts actually bring more buyers, how deep discounts should go in each category, and where discounting is just losing money.

## Dataset
- **Amazon Sales Dataset** (Kaggle)
- 1,465 products → **1,348 clean products** after removing 1 bad rating, 2 rows missing rating_count, and 114 duplicates
- Columns used: product_id, product_name, category, actual_price, discounted_price, discount_percentage, rating, rating_count

## Important limit
There is no "units sold" column. `rating_count` (number of people who rated) is used as a stand-in for demand, and this is stated clearly in the project.

## What I did
1. Loaded the data in Python (pandas) on Kaggle.
2. Cleaned prices: removed ₹ and commas ("₹1,099" → 1099), removed % from discount ("64%" → 64), removed commas from rating_count.
3. Fixed the rating column: 1 junk value ("|") → dropped; dropped rows missing rating_count.
4. Removed duplicate products (one row per product_id).
5. Split category on "|" into main/sub category; added discount_amount, discount bands (0–20% … 80%+) and price bands.

## Key findings
- **Biggest categories:** Electronics (490), Home&Kitchen (447), Computers&Accessories (373) — these three are the whole market.
- **Deepest discounts:** Computers&Accessories 56% median, Electronics 52%.
- **Bigger discounts do NOT bring more buyers.** Median demand: 0–20% → 7,213; 20–40% → 7,241; 40–60% → 3,025; 60–80% → 4,147; 80%+ → 4,426.
- **Deep discounts get worse ratings.** Average rating: 4.14 at 0–20% discount → 3.97 at 80%+.
- **Office Products needs almost no discount:** 5% median discount, best rating 4.31.
- **73 products are over-discounted** (60%+ off, low demand, rating under 4.0) — e.g. pTron cable at 80% off, 3.9 rating; Airtel DTH remote at 78% off, 3.7 rating.
- Small-sample trap: categories with 1–2 products (Toys&Games, Car&Motorbike) were ignored in conclusions.

## Recommendation
**So the business should…**
- Cap all discounts at **40%** — demand is highest (7,200+) and rating is best (4.14) at 0–40%.
- Cut discounts first on the **73 over-discounted products**.
- Leave Office Products nearly undiscounted.
- Bring Computers (56%) and Electronics (52%) medians down toward 40%.

## Tools
Python (pandas, matplotlib), Kaggle Notebooks. Dashboard in Power BI (coming soon).

## Files
- Notebook: Amazon pricing analysis (cleaning + all 4 business questions + chart)
- This README: the client question, the findings, and the final recommendation
