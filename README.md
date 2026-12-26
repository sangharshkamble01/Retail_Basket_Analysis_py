# Retail Basket Analysis: What Customers Buy Together

Analysis of 19,771 customer bills from a UK online gift-ware retailer (Dec 2010 to Dec 2011) to find what a typical bill looks like, which products earn the most, when customers buy, and which products are bought together.

**Notebook:** [Retail_Basket_Analysis_py.ipynb](Retail_Basket_Analysis_py.ipynb)

**Tools:** Python, Pandas, Matplotlib, mlxtend (Apriori), Google Colab

**Dataset:** Online Retail II (`online_retail_II.csv`) from Kaggle: https://www.kaggle.com/datasets. Real transactions from a UK-based online gift-ware retailer. The file is not included in this repository because of its size (44 MB).

## Business questions
1. What does a typical bill look like?
2. Which products earn the most money, and which appear on the most bills?
3. How much of the revenue comes from a few products?
4. In which months do customers buy?
5. On which days and at what hours do customers buy?
6. Which products are bought together?

## What I did
- **Cleaned the data:** 541,910 rows became 522,566 (3.6% removed). I removed duplicates, cancelled invoices, rows with zero or negative quantity or price, non-product rows (postage, bank charges), and two huge orders that were cancelled within minutes and would have added about £245,000 of false revenue.
- **Profiled the bills** (items per bill and bill value) and **ranked products** by revenue and by number of bills.
- **Analysed sales over time** by month, weekday and hour.
- **Ran market basket analysis (Apriori)** on UK bills and the 200 most common products, then separated pairs that are variants of one product from pairs of different products.

## Key findings
- The median bill has 15 items and is worth £302. A few very large bills pull the average up to £506. 7.6% of bills contain only one item.
- The top 20% of products (782 of 3,911) earn 78.3% of all revenue.
- Some products earn a lot from fewer bills (Chilli Lights, about £82 per bill), while others are on many bills but earn little (Lunch Bag Suki Design, about £18 per bill).
- January 2011 is the lowest month (1,080 bills) and November 2011 the highest (2,751 bills), about 2.5 times as many. Thursday is the busiest day, the busiest hour is 12:00, and no sales are recorded on Saturdays.
- 121 of the 153 frequent product pairs are colour or design variants of the same product. The other 32 link different products. For example, 49% of the bills with the Green Regency Teacup and Saucer also contain the Regency Cakestand 3 Tier, the top product by revenue (lift 4.5).

## Charts

**Bill profile:** items per bill and bill value, with the median marked in red

![Bill profile](basket_profile.png)

**Bills per month:** sales climb from September and peak in November

![Bills per month](bills_per_month.png)

**Bills by weekday and hour:** Thursday and midday are the busiest times

![Bills by weekday and hour](bills_by_weekday_hour.png)

## Recommendations
1. Bundle the Regency Cakestand 3 Tier with Regency Teacup and Saucer sets.
2. Place the Vintage Heads and Tails Card Game next to the Vintage Snap Cards (lift 10.8).
3. Stock and display product ranges as complete sets.
4. Plan stock and staff from September.
5. Never run out of the six core products that rank in the top 10 for both revenue and number of bills.
6. Offer a "goes well with" add-on to customers who buy only one item.

## How to run
1. Download the dataset from the Kaggle link above and unzip it.
2. Open `Retail_Basket_Analysis_py.ipynb` in [Google Colab](https://colab.research.google.com) (File, then Upload notebook).
3. Use Runtime, then Run all. When the first cell asks for a file, choose `online_retail_II.csv` and wait until the upload finishes. The cell checks the file size (43,954,956 bytes).

## Limitations
- The data comes from one UK online gift-ware wholesaler over one year. It is not a supermarket, so any bundle should be tested before rollout.
- The basket analysis uses UK bills and the 200 most common products only.
- Association rules show products that appear together, not that one causes the sale of the other.
- The split into same-range and cross-range pairs uses a simple rule (shared words in product names), so a few pairs may be in the wrong group.
- Cancelled invoices were removed rather than netted against their original orders, apart from the two largest cases.
- A few products appear under two codes that differ only in letter case (for example 85123A and 85123a), which slightly splits their counts.
