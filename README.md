# Customer Shopping Behavior Analysis

This project analyzes customer shopping behavior using transactional data from **3,900 purchases** across multiple product categories. The goal is to uncover insights into **spending patterns, customer segments, product preferences, and subscription behavior** to support better business decisions. :contentReference[oaicite:0]{index=0}

---

## Project Highlights
- **Dataset size:** 3,900 rows × 18 columns :contentReference[oaicite:1]{index=1}  
- **Missing values:** 37 missing values in `review_rating` :contentReference[oaicite:2]{index=2}  
- **Work done:**
  - Python data cleaning + feature engineering
  - SQL business analysis (10 key questions)
  - Power BI interactive dashboard :contentReference[oaicite:3]{index=3}  

---

## Dataset Summary
The dataset includes:
- **Customer demographics:** age, gender, location, subscription status :contentReference[oaicite:4]{index=4}  
- **Purchase details:** item purchased, category, purchase amount, season, size, color :contentReference[oaicite:5]{index=5}  
- **Shopping behavior:** discount applied, promo code usage, previous purchases, frequency, review rating, shipping type :contentReference[oaicite:6]{index=6}  

---

## Tools & Technologies
- **Python:** pandas (EDA, cleaning, feature engineering) :contentReference[oaicite:7]{index=7}  
- **SQL:** business queries for insights (revenue, segments, product ranking, etc.) :contentReference[oaicite:8]{index=8}  
- **Power BI:** interactive dashboard for KPI visualization :contentReference[oaicite:9]{index=9}  

---

## Data Cleaning & Feature Engineering (Python)
Main steps performed:
- Checked structure and summary stats (`info()`, `describe()`) :contentReference[oaicite:10]{index=10}  
- **Handled missing values:** imputed missing `review_rating` using **median rating per product category** :contentReference[oaicite:11]{index=11}  
- Renamed columns to **snake_case** :contentReference[oaicite:12]{index=12}  
- Feature engineering:
  - `age_group` created by binning ages :contentReference[oaicite:13]{index=13}  
  - `purchase_frequency_days` created from purchase behavior :contentReference[oaicite:14]{index=14}  
- Removed redundancy:
  - Verified `discount_applied` vs `promo_code_used`; **dropped `promo_code_used`** :contentReference[oaicite:15]{index=15}  
- Loaded cleaned data into a database for SQL analysis :contentReference[oaicite:16]{index=16}  

---

## SQL Analysis (Business Questions)
The SQL analysis answers key questions such as:
1. **Revenue by gender** :contentReference[oaicite:17]{index=17}  
2. **High-spending discount users** (discounted purchases above average spend) :contentReference[oaicite:18]{index=18}  
3. **Top 5 products by average rating** :contentReference[oaicite:19]{index=19}  
4. **Standard vs Express shipping** average spend comparison :contentReference[oaicite:20]{index=20}  
5. **Subscribers vs non-subscribers** (avg spend + total revenue) :contentReference[oaicite:21]{index=21}  
6. **Most discount-dependent products** (top 5 by discounted purchase %) :contentReference[oaicite:22]{index=22}  
7. **Customer segmentation:** New / Returning / Loyal :contentReference[oaicite:23]{index=23}  
8. **Top 3 products per category** :contentReference[oaicite:24]{index=24}  
9. **Repeat buyers & subscriptions** (>5 purchases vs subscription likelihood) :contentReference[oaicite:25]{index=25}  
10. **Revenue by age group** :contentReference[oaicite:26]{index=26}  

---

## Power BI Dashboard
An interactive dashboard was created to visualize:
- Total customers
- Average purchase amount
- Average review rating
- Subscription split
- Revenue and sales breakdowns by category and age group :contentReference[oaicite:27]{index=27}  

---

## Business Recommendations
Key recommendations from the analysis:
- **Boost subscriptions:** subscribers are ~27%; improve benefits to increase value :contentReference[oaicite:28]{index=28}  
- **Loyalty program:** most customers fall into the “Loyal” segment (~93%); retention matters :contentReference[oaicite:29]{index=29}  
- **Smarter discount policy:** discounts are frequent (~43%); use targeting/thresholds to protect margin :contentReference[oaicite:30]{index=30}  
- **Hero product positioning:** clothing is the top revenue category; bundle to raise AOV :contentReference[oaicite:31]{index=31}  
- **Target high-value groups:** express-shipping buyers spend more; tailor campaigns to high-value ages :contentReference[oaicite:32]{index=32}  

---

## Repository Structure

Customer-behavior-analysis/
│── data_cleaning_modeling.ipynb # Python cleaning + analysis notebook
│── customer_shopping_behavior.csv # Dataset
│── customer_behavior_power_bi.pbix # Power BI dashboard
│── Customer_behavior_pdf.pdf # Report (PDF)
│── Customer_behavior_word.docx # Report (Word)
└── README.md # Project documentation


---

## How to Run (Quick Start)
1. Open `data_cleaning_modeling.ipynb` in Jupyter Notebook / VS Code.
2. Ensure the dataset file `customer_shopping_behavior.csv` is in the same folder.
3. Run cells top-to-bottom to reproduce cleaning + analysis.

---

## Notes
- If you want to view the dashboard without Power BI editing, check the report PDF for visuals. :contentReference[oaicite:33]{index=33}  

---

## Author
- Oshadha



