# End-to-End Retail Product Strategy Decision Framework

---

## Executive Summary
This project automates product lifecycle decisions for retail inventory. By analyzing historical sales data, the system classifies products into actionable strategies—such as **"Push," "Hold," or "Discount"** in order to help managers optimize revenue and stocks.

---

## Problem Being Solved
Retailers manage thousands of unique products (SKUs) and often struggle to identify which items are gaining traction versus those that are declining. Manual analysis is slow and prone to error, leading to missed revenue opportunities on hot items and storage costs for poor performers.

---

## Dataset
The project uses the "Superstore" sales forecasting dataset. It contains 4 years of transactional retail data, including order dates, sales amounts, and product identifiers.

---

## Goal of the Project
To create a decision framework that automatically assigns a strategic action to every product based on its volatility, growth rate, and revenue volume.

---

## Approach
1.  **ETL & Aggregation:** Raw transactions were aggregated into monthly performance metrics per product.
2.  **Feature Engineering:** Created key metrics including `growth_rate`, `sales_volatility`, and `active_months`.
3.  **Logic Definition:** Applied business rules to generate the baseline labels (e.g., High Sales + Positive Growth = "Push").
4.  **Modeling:** Trained a machine learning model to learn these rules and predict strategies for future real-time data.

---

## Models Used
* **Logistic Regression (Multiclass):** Used to predict one of five specific strategies.
* **Logistic Regression (Binary):** Tested specifically to isolate high-value "Push" items using class weighting to handle data imbalance.

---

## Key Results
* The multiclass model achieved **96% overall accuracy** in assigning the correct strategy.
* The model successfully identified high-growth "Push" products with **70% recall**.
* Attempts to use class weighting to prioritize "Push" products increased sensitivity but significantly reduced precision, suggesting the baseline model is currently more reliable.

---

## How This Would Be Used in Practice
An inventory manager would run this model at the start of every month.
* **"Push" items:** Validated for marketing campaigns to maximize revenue.
* **"Discount" items:** Flagged for clearance sales to free up warehouse space.
* **"Ignore" items:** Filtered out to reduce noise, allowing the team to focus only on impactful products.

---

## Limitations and Next Steps
* **Class Imbalance:** High-performing products are rare, making it difficult for the model to learn the "Push" class without generating false positives.
* **Linearity:** The current model assumes linear relationships; a Random Forest or XGBoost model might capture more complex sales patterns.
* **Seasonality:** The current features do not fully account for seasonal spikes (e.g., holiday shoppers).

---

## Repository Structure
* `README.md`: Project overview.
* `end_to_end_retail_product_strategy_decision_framework.ipynb`: Complete analysis, feature engineering, and modeling code.
