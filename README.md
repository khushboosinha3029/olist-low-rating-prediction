# Predicting unhappy customers on Olist

A team machine learning project for **BANA 273: Machine Learning for Analytics** (UC Irvine, MS in Business Analytics, Fall 2026, Team 6).

## The business question

Olist is a Brazilian online marketplace. After delivery, every customer gets a survey and rates the order from 1 to 5 stars. About **1 in 8 orders (12.8%) gets a 1 or 2 star rating**, and Olist only finds out after the customer answers.

**Can we flag those unhappy customers on the day the survey is sent, so customer service can step in first?**

![Share of orders rated 1-2 stars: 9% when delivered on time vs 62% when late](chart_low_ratings_late_vs_on_time.png)

*Late deliveries get a low rating about 7 times as often as on-time ones (from our presentation).*

## Data

Olist's public e-commerce dataset ([Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)): 9 linked tables (orders, items, payments, reviews, customers, sellers, products, locations, categories), combined into **one row per order for 95,299 delivered orders (2016–2018)**.

The key rule: the model only uses information Olist **already knows on the survey day**, so it could really be used in practice.

## What we did

- **Built 40 predictors**: delivery timing, order size, seller and product history, distance between seller and customer.
- **Compared 6 models**: naive Bayes, decision tree, logistic regression, Lasso logistic regression, random forest and gradient boosting, all tuned with grid search.
- **Handled the rare class**: unhappy customers are only 12.8%, so we judged models on how many unhappy customers they catch, not just overall accuracy, and tested class weights, SMOTE and different cut-offs.
- **Tested honestly**: 10-fold and month-by-month cross-validation, then a final test on the last 4 months (28,108 orders) that no model saw during development.

## Key findings

- **Overall accuracy is misleading.** Always guessing "satisfied" is 87% accurate but catches **zero** unhappy customers.
- **The final model (Lasso logistic regression) catches 40% of unhappy customers** while correctly passing 92% of satisfied ones, against 23% for the simple rule "late delivery means low rating".
- **Calling the riskiest 10% of orders reaches 39% of all low ratings**, about 4 times better than calling at random.
- **Late delivery is the biggest driver**, followed by long waits, orders with many items, and sellers with a history of low ratings.
- **Survey timing matters:** 5% of customers were asked to rate an order they had not received yet, and **73% of them gave 1 or 2 stars**.

## Recommendations for Olist

1. Score every order on survey day and contact the highest-risk customers before they answer.
2. Test holding the survey until the parcel has actually arrived.
3. Work with carriers and sellers on late and multi-item orders.

## Files

| File | What it is |
|---|---|
| [BANA_273_Final_Proj.ipynb](BANA_273_Final_Proj.ipynb) | Python notebook for the presentation version (naive Bayes, decision tree, logistic regression, with charts) |
| [Final report (PDF)](<BANA 273_Team 6_Final Report-1.pdf>) | Full report, with all the Python code in Appendix A |
| [Presentation slides (PDF)](<Team 6_BANA 273_Olist_Slides.pdf>) | Presentation slides |

## Tools

Python · pandas · scikit-learn · imbalanced-learn (SMOTE) · matplotlib

## Team

Crescent Zhang · Evan Lerman · Khushboo Sinha · Wendy Gonzalez. My role: I led the business recommendations.
