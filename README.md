<div align="center">

# 🛍️ Retail Sales Intelligence

### Python Data Visualisation & Business Insights | 2025

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualisation-0C7BDC?style=for-the-badge)
![Colab](https://img.shields.io/badge/Google-Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-16A34A?style=for-the-badge)

**Six charts · 384 transactions · Four regions · Four product categories**

A practical analysis of simulated retail sales data, turning transaction records into visual evidence and recommendations for business decision making.

[📓 Explore the Notebook](retail_sales_analysis.ipynb) · [📄 Read the Report](report/retail-sales-visualisation-report.pdf) · [📊 View the Dataset](data/retail_sales_2025.csv)

</div>

---

## 📌 Project at a glance

| Metric | Value |
|:--|--:|
| Total revenue | **€492,594.60** |
| Transactions | **384** |
| Average revenue per transaction | **€1,282.80** |
| Reporting period | **8 January to 22 December 2025** |
| Regions | **4** |
| Product categories | **4** |
| Visualisations | **6** |

> **Dataset note:** This is a simulated retail dataset supplied for academic teaching, not real commercial sales data.

## 🎯 Project objectives

The project explores regional revenue, product category performance, monthly revenue trends, discount rates and sales volume. The aim is to communicate insights clearly and identify business decisions that merit further investigation.

## 🧰 Tools and workflow

**Python**, **Pandas**, **Matplotlib**, and **Google Colab**.

1. Load and inspect the CSV dataset.
2. Check missing values and duplicate rows.
3. Convert `Order_Date` from text to datetime using the day/month/year format.
4. Calculate descriptive statistics and grouped summaries.
5. Create six charts and interpret each result.
6. Recommend areas for management review.

### Dataset fields

`Order_ID` · `Order_Date` · `Region` · `Product_Category` · `Units_Sold` · `Unit_Price_EUR` · `Discount_Rate` · `Revenue_EUR`

**Quality checks:** No missing values or fully duplicated rows were found. Date conversion was required for monthly analysis.

---

## 📸 Visualisation gallery

All six screenshots below are extracted from the **actual saved outputs of the submitted Python notebook**.

### 01 · Revenue by region

![Bar chart showing total revenue by region](images/01_revenue_by_region.png)

**Insight:** West recorded the highest revenue (**€131,358.50**), while North recorded the lowest (**€111,719.45**). Each region had 96 transactions, making differences in transaction value worth investigating.

### 02 · Revenue by product category

![Bar chart showing revenue by product category](images/02_revenue_by_category.png)

**Insight:** Electronics generated **€171,154.20**, the largest category total. Clothing generated **€82,726.00**, the smallest.

### 03 · Monthly revenue trend

![Line chart showing monthly revenue during 2025](images/03_monthly_revenue_trend.png)

**Insight:** Revenue increased from **€34,831.80 in January** to **€46,199.95 in December**, approximately **32.6%** higher. The trend does not establish what caused the increase.

### 04 · Discount rate versus revenue

![Scatter plot showing discount rate against transaction revenue](images/04_discount_vs_revenue.png)

**Insight:** The plot shows no immediately obvious linear relationship between discount rate and transaction revenue. Other factors, including units sold and price, may matter.

### 05 · Units sold by product category

![Bar chart showing units sold by category](images/05_units_sold_by_category.png)

**Insight:** Sports led by volume (**2,156 units**). Electronics sold the fewest units (**1,660**) despite generating the most revenue.

### 06 · Revenue contribution by category

![Pie chart showing percentage of revenue contributed by category](images/06_revenue_contribution.png)

**Insight:** Electronics contributed **34.7%** of total revenue, followed by Sports (**24.3%**), Home (**24.2%**) and Clothing (**16.8%**).

---

## 💡 Business recommendations

### 1. Investigate the North region

North generated **€19,639.05 less revenue** than West despite the same number of transactions. Management should compare average transaction value, product mix, pricing and discounting to identify potential reasons for the difference.

### 2. Review category pricing and product mix

Electronics contributes the most revenue despite having the lowest unit volume. Clothing has relatively high volume but the lowest revenue. Review category performance, pricing, stock levels and product mix before making changes.

> **Interpretation caution:** These are descriptive findings. The charts do not prove causal relationships or establish profitability.

## 🚀 Run this project

1. Download or clone this repository.
2. Open `retail_sales_analysis.ipynb` in [Google Colab](https://colab.research.google.com/) or Jupyter.
3. In Colab, create a `data` folder and upload `data/retail_sales_2025.csv` into it. Locally, run the notebook from the repository folder.
4. Run the notebook cells in order. The notebook reads `data/retail_sales_2025.csv`.

For a local Python environment, install the packages below.

```bash
pip install pandas matplotlib
```

## 📁 Repository structure

```text
retail-sales-performance-analysis/
├── README.md
├── retail_sales_analysis.ipynb
├── data/
│   └── retail_sales_2025.csv
├── report/
│   └── retail-sales-visualisation-report.pdf
└── images/
    ├── 01_revenue_by_region.png
    ├── 02_revenue_by_category.png
    ├── 03_monthly_revenue_trend.png
    ├── 04_discount_vs_revenue.png
    ├── 05_units_sold_by_category.png
    └── 06_revenue_contribution.png
```

## 🎓 Academic context

Completed as part of **CA1.2: Data Visualisation & Insights**, **BUST09045 Business Analytics and Intelligence**, **PGDip in Business Analytics**, Atlantic Technological University, Galway.

**Data source:** Simulated retail sales dataset supplied with the assignment.

<div align="center">

### From raw transactions to business insights 📈

*Python · Analytics · Visual Storytelling*

</div>
