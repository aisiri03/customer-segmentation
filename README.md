# 🛍️ Customer Segmentation Analysis

> RFM analysis and K-Means clustering on 500K+ real-world retail transactions to segment customers into actionable business groups — built with Python, Scikit-Learn, and Tableau.

---

## 📌 Project Overview

Understanding who your customers are is the foundation of any effective marketing strategy. This project applies RFM (Recency, Frequency, Monetary) analysis and K-Means clustering to a real-world online retail dataset to identify distinct customer segments and translate them into actionable business recommendations.

---

## 🎯 Objectives

- Segment customers based on purchasing behaviour using RFM scoring
- Identify high-value, at-risk, and dormant customer groups
- Build an interactive Tableau dashboard to communicate findings visually
- Translate data insights into concrete business recommendations

---

## 📊 Dataset

- **Source**: [UCI Machine Learning Repository — Online Retail Dataset](https://archive.ics.uci.edu/ml/datasets/Online+Retail)
- **Size**: 500,000+ transactions
- **Period**: 2010–2011
- **Features**: InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core analysis and modelling |
| Pandas | Data cleaning and RFM calculation |
| Scikit-Learn | K-Means clustering |
| Matplotlib / Seaborn | Exploratory visualisations |
| Tableau | Interactive dashboard |

---

## 🔍 Methodology

### 1. Data Cleaning
- Removed cancelled transactions and null CustomerIDs
- Filtered out negative quantities and zero unit prices
- Standardised date formats and derived transaction-level metrics

### 2. RFM Scoring
- **Recency** — days since last purchase
- **Frequency** — total number of transactions
- **Monetary** — total spend per customer
- Scored each dimension using quartile analysis (1–4 scale)

### 3. Customer Segmentation
- Applied K-Means clustering (optimal k selected via Elbow Method)
- Identified 8 distinct customer segments:

| Segment | Description |
|---------|-------------|
| 🏆 Champions | Bought recently, buy often, spend the most |
| 💛 Loyal Customers | Regular buyers with strong monetary value |
| 🌱 Potential Loyalists | Recent customers with growing frequency |
| 🆕 New Customers | Bought recently but infrequently |
| ⚠️ At Risk | Previously frequent buyers going quiet |
| 😴 Requires Activation | Low recency, frequency, and spend |
| 💤 Hibernating | Haven't bought in a long time |
| 🔴 Lost | Lowest scores across all RFM dimensions |

### 4. Tableau Dashboard
- RFM distribution charts
- Country-wise sales trends
- Geographic cluster maps
- Top product rankings by segment



---

## 📸 Dashboard Preview

![Dashboard Preview](images/dashboard_preview.png)

---

## 💡 Business Recommendations

1. **Retain Champions** — reward with loyalty programmes and early access to new products
2. **Re-engage At Risk customers** — trigger win-back email campaigns with personalised offers
3. **Cross-sell to Loyal Customers** — recommend complementary products based on purchase history
4. **Activate dormant segments** — target with time-limited discounts to prompt first re-purchase

---

## 📁 Repository Structure

```
customer-segmentation-analysis/
│
├── data/
│   └── README.md                  # Dataset download instructions
│
├── notebooks/
│   └── customer_segmentation.ipynb  # Full analysis notebook
│
├── images/
│   └── dashboard_preview.png      # Tableau dashboard screenshot
│
└── README.md
```

---

## ⚙️ How to Run

1. Clone the repository
   ```bash
   git clone https://github.com/yourusername/customer-segmentation-analysis.git
   ```

2. Install dependencies
   ```bash
   pip install pandas scikit-learn matplotlib seaborn jupyter
   ```

3. Download the dataset from [UCI Repository](https://archive.ics.uci.edu/ml/datasets/Online+Retail) and place `online_retail.xlsx` in the `/data` folder

4. Open and run the notebook
   ```bash
   jupyter notebook notebooks/customer_segmentation.ipynb
   ```

---

## 📈 Key Findings

- Champions (top segment) generate significantly above-average revenue despite being a small % of customers
- 8 distinct clusters identified using K-Means with optimal k determined via Elbow Method
- The UK accounts for the majority of transactions; significant opportunity exists in Germany and France
- A large portion of customers fall into At Risk or dormant segments — retention campaigns could unlock meaningful revenue

---

## 👩‍💻 Author

**Aisiri Bhandary**  
MSc Business Analytics — Queen Mary University of London  
(https://www.linkedin.com/in/aisiri2000/)

---

## 📄 License

This project is for educational and portfolio purposes. Dataset credit: UCI Machine Learning Repository.
