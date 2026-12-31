# 🍽️ Zomato Data Cleaning & Analysis — Python

Python data cleaning and exploratory analysis of Zomato restaurant data (Bangalore).

## 🛠️ Tools Used
- **Python (Pandas, NumPy, Matplotlib, Seaborn)** — cleaning and analysis in `Python/zomato_cleaned.ipynb`

## 🧹 Data Cleaning Done
- Filled missing values: location, phone, rate, restaurant type, dish liked, cuisines
- Converted approx cost for two people to numeric, filled missing with mean
- Cleaned rating: removed NEW / - / Not Rated, stripped /5, converted to numeric
- Removed duplicate restaurants by name + address
- Exported cleaned dataset as `zomato_cleaned.csv`

## 📈 Analysis Done
- Online order vs offline: average rating, median votes, restaurant count, rating boxplot
- Area-wise: restaurant count, average rating, median cost; competition vs rating scatter plot
- Area opportunities: fewer restaurants (≤100) with high rating (≥3.8)
- Top 10 most popular cuisines in Bangalore
- Price range (Under 300 / 300–600 / 600–1000 / Above 1000) vs average rating
