# 🛒 Amazon Pricing — Do Bigger Discounts Bring More Buyers?

> A discount strategy report for an online seller: how deep should discounts go, and where is discounting just losing money?

![Python](https://img.shields.io/badge/Python-3.13-blue)
![pandas](https://img.shields.io/badge/pandas-Data%20Analysis-green)
![Kaggle](https://img.shields.io/badge/Data-Kaggle-20BEFF)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange)

## The question

A category manager on an Indian marketplace has to **cut the discount budget without losing sales**. They asked:

1. Which categories run the deepest discounts — and do they get more demand?
2. Is there a discount range where demand jumps?
3. Do heavily discounted products get lower ratings?
4. Which products are over-discounted?

## The data

- **Amazon Sales Dataset** (Kaggle)
- **1,465 products → 1,348 clean products** (1 bad rating, 2 missing rating counts, 114 duplicates removed)
- Columns: product, category, actual price, discounted price, discount %, rating, rating count

⚠️ **Important limit:** there is no "units sold" column. `rating_count` (how many people rated) is used as a stand-in for demand — and this is stated wherever it is used.

## Key findings

| Discount band | Median demand (buyers) | Average rating |
|---|---|---|
| 0–20% | **7,213** | **4.14** |
| 20–40% | **7,241** | 4.13 |
| 40–60% | 3,025 | 4.07 |
| 60–80% | 4,147 | 4.07 |
| 80%+ | 4,426 | 3.97 |

- 📦 **Biggest categories:** Electronics (490), Home&Kitchen (447), Computers&Accessories (373)
- 🔻 **Deepest discounts:** Computers 56% median, Electronics 52%
- 🏆 **Office Products needs almost no discount:** 5% median discount, best rating 4.31
- 💸 **73 products are over-discounted** (60%+ off, low demand, rating under 4.0) — e.g. pTron cable at 80% off, 3.9 rating

## The headline

> **Bigger discounts do NOT bring more buyers.** Demand is highest at the *lowest* discounts (7,200+ buyers at 0–40%) and drops to 3,025 at 40–60%. And deep discounts get *worse* ratings — 4.14 down to 3.97.

## Recommendation

**So the business should…**

- 🛑 **Cap all discounts at 40%** — demand is highest and ratings are best at 0–40%
- ✂️ **Cut discounts first on the 73 over-discounted products**
- 🏢 **Leave Office Products nearly undiscounted** — 5% off, best rating 4.31
- 📉 **Bring Computers (56%) and Electronics (52%) down toward 40%** — their deep discounts buy no extra demand

## How I did it

1. Loaded the data in Python (pandas) on Kaggle
2. Cleaned prices (`"₹1,099"` → 1099), percentages (`"64%"` → 64) and rating counts
3. Fixed 1 junk rating value, removed 114 duplicate products
4. Split categories, added discount amount and discount/price bands
5. Compared demand (median, not mean) and ratings across discount bands
6. Listed the over-discounted products and plotted demand vs discount

## Files

- `amazon-pricing-strategy.ipynb` — full analysis with code, outputs and chart
- `README.md` — this file

## Tools

Python (pandas, matplotlib) · Kaggle Notebooks · Power BI dashboard (coming soon)

---

**Akash Surya** — Data Analyst aspirant · [LinkedIn](https://www.linkedin.com/in/akash-surya-15876b330) · [GitHub](https://github.com/akashzayn87-bot)
