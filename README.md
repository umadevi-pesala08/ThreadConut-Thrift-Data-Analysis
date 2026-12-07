# 🧵 ThreadCount: Thrift Startup Data Analysis

## 📌 Project Overview
ThreadCount is a growing thrift and upcycled-clothing startup. This project analyzes 8,000 donation records and buyer search logs to solve a major business crisis: **Dead Stock**. The startup was paying ₹8 Lakhs annually to store clothes that were never selling.

## 🔍 Key Insights Discovered
1. **The Graveyard Categories:** 4 specific clothing categories (Worn Jeans, Formal Trousers, Kids Wear, and Sarees) account for 78% of unsold inventory.
2. **The Demand-Supply Gap:** The startup is hoarding items with low search volume (like Silk Sarees) while lacking high-demand items (like Vintage Denim).
3. **The 45-Day Cliff:** If an item does not sell within 45 days, the probability of it ever selling drops to 1%.

## 🛠️ Tools Used
*   **Python (Pandas, Matplotlib):** For data generation, cleaning, and visualization.
*   **Jupyter Notebook:** For analysis execution and documentation.

## 📊 The Business Impact
By implementing the data-driven recommendations (such as auto-upcycling items at Day 45), the startup can save and generate **₹19.6 Lakhs annually**.

## 📂 Repository Structure
*   `donations.csv` & `buyer_interest.csv`: The datasets used.
*   `insight*.png`: The visualizations generated from the analysis.
