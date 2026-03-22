
# 📊  Walmart Sales and Profit Analysis

_🚀 This project presents an end-to-end data analysis solution using Power BI to uncover actionable insights from Walmart sales data. The goal is to transform raw transactional data into meaningful business intelligence that supports decision-making._

---

## 📘 Project Overview

_This project involves:_
- Data cleaning and transformation using Power Query
- Data modeling with a star schema
- Creating DAX measures for business metrics
- Building an interactive dashboard for analysis

---

## 🎯 Business Problem
Walmart generates large volumes of sales data, but lacks clear insights into:
- Which categories are most profitable
- Which products or segments are loss-making
- Regional performance differences
- Sales trends over time

The objective is to analyze this data and provide insights for better business decisions.

---

## 📂 Dataset Summary  
The dataset contains transactional sales data with the following columns:
- Order ID
- Order Date & Ship Date
- Email ID
- Geography (Country, State, City)
- Category & Product Name
- Sales, Quantity, Profit

**Total Records:** 3203 rows

---

## 🧰 Tools & Technologies  
- **Power BI** (Data Visualization & Dashboarding)
- **Power Query** (Data Cleaning & Transformation)
- **DAX (Data Analysis Expressions)** (Calculations & Measures)
- **Excel** (Initial data handling)

---

## 🏗 Project Structure

```

walmart-sales-and-profit-analysis-excel-powerbi/
│
├── README.md
├── Walmart Sales & Profit Analysis Report.pdf
│
├── data/
│   └── walmart.xlsx
│
├── images/                  
│   ├── data_excel.png
│   ├── transform_data.png
│   ├── table_view.png
│   ├── model_view.png
│   ├── powerbi_file.png
│   └── dashboard.png
│
└── dashboard/
    └── Walmart.pbix

```

---

## 🧹 Data Cleaning & Preparation
- Renamed columns for clarity
- Verified and corrected data types
- Checked for null values and data quality
- Split Geography column into:
  - Country
  - State
  - City
- Ensured Ship Date ≥ Order Date
- Created a **Date Table using CALENDARAUTO()**
- Built relationships between fact and dimension tables

---

## 📊 Exploratory Data Analysis (EDA)

### 📈 Sales & Profit Overview
- Total Sales: **$725K**
- Total Profit: **$108K**
- Profit Margin: **~14.9%**

### 🛍️ Category Analysis
- High Profit Margin:
  - Envelopes
  - Paper
  - Labels
- Loss-making:
  - Bookcases
  - Machines

### 🌍 Geographic Analysis
- Top-performing state: **California**
- High concentration of sales in few regions

### 📅 Time Analysis
- Sales increasing year over year
- Peak sales observed in later months (Nov–Dec)

### ⏱️ Operational Insight
- Average Shipping Time: **4 days**

---

## 📊 Dashboard

**Power BI Dashboard shows:**
- KPI Cards (Sales, Profit, Orders, etc.)
- Sales Trend Line Chart (Drill-down enabled)
- Category-wise Sales & Profit Table
- Top States & Cities Bar Charts
- Scatter Plot (Sales vs Profit)
- Interactive Slicers (Year, Month, Category, State, City)

![walmart Sales and Profit Analytics Dashboard](images/dashboard.png)

---

## 💡 Key Insights
- High-margin but low-sales products:
  - Labels, Envelopes → Growth opportunity
- Loss-making categories:
  - Bookcases, Machines → Need cost/pricing review
- High sales but low profitability:
  - Tables, Chairs → Margin optimization needed
- Copiers & Accessories:
  - Strong performers (high sales + high profit)

---

## 🚀 Business Impact
This dashboard enables:
- Better pricing and product strategy
- Identification of profitable segments
- Regional performance analysis
- Improved decision-making using data

---

## 🔮 Future Recommendations
- Promote high-margin low-sales products
- Improve pricing strategy for low-margin categories
- Focus on high-performing regions
- Optimize loss-making product lines

---

## 🔧 Future Work
- Add customer segmentation analysis
- Build sales forecasting models
- Incorporate advanced DAX time intelligence
- Integrate real-time data updates
- Enhance dashboard UI/UX further

---

## 👤 Author & Contact
**Anmol Virdi**  
📧 Email: [anmolvirdi.av@gmail.com](mailto:anmolvirdi.av@gmail.com)  
🔗 LinkedIn: [anmol-virdi-bb4706186](https://www.linkedin.com/in/anmol-virdi-bb4706186/)