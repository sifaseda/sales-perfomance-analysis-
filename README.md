# 🛒 Sales Performance Analysis — Superstore Dataset

![Status](https://img.shields.io/badge/Status-Active-brightgreen)
![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Records](https://img.shields.io/badge/Records-9%2C994-orange)
![License](https://img.shields.io/badge/License-MIT-yellow)

## 📌 Overview

This project performs an end-to-end sales performance analysis on the **Sample Superstore dataset** — a popular retail dataset containing transactional sales data across the United States. The analysis uncovers trends in revenue, profitability, discount impact, and regional/category performance to support data-driven business decisions.

---

## 📂 Dataset Summary

| Attribute | Details |
|---|---|
| **File** | `Sample - Superstore.csv` |
| **Records** | 9,994 transactions |
| **Columns** | 21 |
| **Period Covered** | 2017 |
| **Geography** | United States (4 Regions) |
| **Categories** | Furniture, Office Supplies, Technology |
| **Customer Segments** | Consumer, Corporate, Home Office |

---

## 🗂️ Column Reference

| Column | Type | Description |
|---|---|---|
| `Row ID` | Integer | Unique row identifier |
| `Order ID` | String | Unique order reference |
| `Order Date` | Date | Date the order was placed |
| `Ship Date` | Date | Date the order was shipped |
| `Ship Mode` | String | Shipping method (Same Day / First Class / Second Class / Standard Class) |
| `Customer ID` | String | Unique customer identifier |
| `Customer Name` | String | Name of the customer |
| `Segment` | String | Customer segment (Consumer / Corporate / Home Office) |
| `Country` | String | Country of sale |
| `City` | String | City of sale |
| `State` | String | State of sale |
| `Postal Code` | Integer | Postal/ZIP code |
| `Region` | String | Sales region (East / West / Central / South) |
| `Product ID` | String | Unique product identifier |
| `Category` | String | Product category |
| `Sub-Category` | String | Product sub-category (17 types) |
| `Product Name` | String | Full product name |
| `Sales` | Float | Revenue from the transaction ($) |
| `Quantity` | Integer | Number of units sold |
| `Discount` | Float | Discount applied (0.0 – 0.8) |
| `Profit` | Float | Profit or loss from the transaction ($) |

---

## 📊 Key Metrics at a Glance

| Metric | Value |
|---|---|
| Average Order Value | **$229.86** |
| Average Profit per Order | **$28.66** |
| Average Quantity per Order | **~4 units** |
| Average Discount Rate | **15.6%** |
| Max Single Sale | **$22,638.48** |
| Highest Profit | **$8,399.98** |
| Highest Loss | **-$6,599.98** |

---

## 🔍 Analysis Areas

- **Sales & Revenue Trends** — Monthly and quarterly sales performance
- **Profitability Analysis** — Profit margins by category, sub-category, and region
- **Discount Impact** — Effect of discounting on profit margins
- **Regional Performance** — East vs West vs Central vs South comparison
- **Customer Segment Analysis** — Consumer vs Corporate vs Home Office behaviour
- **Top & Bottom Products** — Best and worst performing products by sales and profit
- **Shipping Analysis** — Delivery time and shipping mode distribution
- **Loss-Making Transactions** — Identifying negative-profit orders and root causes

---

## 📁 Repository Structure

```
sales-performance-analysis/
│
├── data/
│   ├── raw/
│   │   └── Sample - Superstore.csv    # Original dataset
│   └── cleaned/
│       └── superstore_clean.csv       # Processed data
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_exploratory_analysis.ipynb
│   ├── 03_sales_trends.ipynb
│   ├── 04_profitability_analysis.ipynb
│   └── 05_regional_performance.ipynb
│
├── scripts/
│   ├── clean_data.py
│   └── generate_report.py
│
├── outputs/
│   ├── figures/                       # Charts and visualizations
│   └── reports/                       # Summary reports
│
├── README.md
└── requirements.txt
```

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Core analysis language |
| Pandas | Data cleaning & manipulation |
| Matplotlib / Seaborn | Static visualizations |
| Plotly | Interactive charts |
| Jupyter Notebook | Exploratory analysis |
| NumPy | Numerical computation |
| Power BI / Tableau | Dashboard reporting *(optional)* |

---

## 🚀 Getting Started

### Prerequisites

Python 3.8+ required.

### Installation

```bash
# Clone the repository
git clone https://github.com/your-username/sales-performance-analysis.git

# Navigate into the project
cd sales-performance-analysis

# Install dependencies
pip install -r requirements.txt
```

### requirements.txt

```
pandas
numpy
matplotlib
seaborn
plotly
jupyter
openpyxl
```

### Running the Analysis

```bash
# Clean and prepare the data
python scripts/clean_data.py

# Launch Jupyter notebooks
jupyter notebook notebooks/
```

---

## 💡 Sample Insights

- 📌 **Technology** generates the highest average sale but **Office Supplies** has the most consistent profit margins
- 📌 **High discounts (>40%)** are strongly correlated with negative profit — a key business risk
- 📌 **The West region** leads in total sales volume
- 📌 **Tables** and **Bookcases** sub-categories frequently operate at a loss
- 📌 **Same Day shipping** is the least used but most expensive mode

---

## 🤝 Contributing

Contributions are welcome! To get started:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add new analysis'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

> The Superstore dataset is a publicly available sample dataset commonly used for business intelligence and data analysis practice.

---

## 📬 Contact

**Your Name**  
📧 your.email@example.com  
🔗 [LinkedIn](https://linkedin.com/in/yourprofile)  
🐙 [GitHub](https://github.com/your-username)

---

*Last updated: April 2026*
