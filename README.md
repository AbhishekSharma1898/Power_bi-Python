#  Business Analytics Project – Flipkart E-commerce Data Analysis

##  Project Overview
This project focuses on **exploratory data analysis (EDA)** and **business insights generation** using a large Flipkart e-commerce product dataset.  
The objective is to clean raw data, perform statistical analysis, visualize trends, and extract actionable insights that support **business and pricing decisions**.

This project demonstrates my skills in **data cleaning, feature engineering, analysis, and visualization** using Python.

---

##  Dataset Information
- **Source**: Flipkart E-commerce Product Catalog  
- **Initial Size**: 20,002 rows × 15 columns  
- **Final Size (after cleaning)**: 20,001 products  
- **Key Features**:
  - `retail_price`
  - `discounted_price`
  - `discount_pct` (engineered feature)
  - `product_rating`
  - `brand`
  - `product_category_tree`
  - `main_category` (derived)
  - `crawl_timestamp`

---

##  Data Cleaning & Preparation
- Removed duplicate records based on `uniq_id`
- Handled missing values in price and brand columns
- Converted price and rating columns to numeric format
- Converted timestamp to datetime format
- Applied **IQR-based outlier capping** to normalize extreme prices
- Created a new feature: **Discount Percentage**

---

##  Exploratory Data Analysis (EDA)
### Key Analyses Performed:
- Descriptive statistics for prices, discounts, and ratings
- Category-wise product distribution
- Brand and category diversity analysis
- Price vs discount correlation analysis
- Rated vs non-rated product comparison

---

## Visualizations
- Line chart: Discounted price trend
- Histogram: Discount percentage distribution
- Bar chart: Top product categories
- Pie chart: Rated vs non-rated products
- Heatmap: Correlation between numeric variables
- Box plot: Discounted price by category
- Scatter plot: Retail price vs discount %

Libraries used:
- **Matplotlib**
- **Seaborn**

---

##  Key Insights
- The dataset contains **20,001 products across 267 categories and 3,499 brands**
- Average retail price is around **₹1,488**, with an average discount of **~42.6%**
- **Clothing** is the largest category by product count
- Heavy discounting is common, with many products offering **30–60% discounts**
- Product ratings show **very weak correlation** with price and discount
- Higher-priced products tend to have slightly higher discounts, but with high variability

---

## 🛠 Tools & Technologies
- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **Google Colab**

---

## 📎 Project Links
- 📘 Google Colab Notebook:  
  https://colab.research.google.com/drive/1rYIDclav3CziE7S1j7wdkrns9NXsj36V

---

## 👤 Author
**Abhishek Sharma**  
MBA (Business Analytics) | Data & Business Analytics Enthusiast  
    abhisheksharma7184@gmail.com  
🔗 GitHub: https://github.com/AbhishekSharma1898  
🔗 LinkedIn: https://linkedin.com/in/abhisheksharma

