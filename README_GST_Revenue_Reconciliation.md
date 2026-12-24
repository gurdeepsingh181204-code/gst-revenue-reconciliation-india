<div align="center">

# 🇮🇳 GST Revenue Reconciliation & Financial Analytics

### Turning India's monthly GST collection data into clear financial insights with Python

<p>
  <img src="https://img.shields.io/badge/Domain-Finance%20%7C%20Taxation-17365D?style=for-the-badge" alt="Domain"/>
  <img src="https://img.shields.io/badge/Python-Data%20Analytics-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Platform-Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white" alt="Google Colab"/>
  <img src="https://img.shields.io/badge/Project-MBA%20Finance-159A91?style=for-the-badge" alt="MBA Finance"/>
</p>

**A practical financial data analytics project covering GST revenue trends, domestic vs. import collections, financial-year performance, data quality and reconciliation controls.**

</div>

---

## 📌 Project at a glance

| | |
|---|---|
| **Project domain** | Finance • Taxation • Government Revenue • Data Analytics |
| **Analysis period** | July 2017 – March 2026 |
| **Dataset size** | 105 monthly observations × 18 fields |
| **Measurement unit** | ₹ Crore |
| **Environment** | Google Colab / Jupyter Notebook |
| **Core tools** | Python, Pandas, NumPy, Matplotlib, Seaborn |
| **Primary business user** | Finance Manager / Revenue Analyst |

> **Project objective:** Convert raw monthly GST collection data into a structured, reproducible analysis that helps a finance professional understand revenue movements, compare collection components, assess data reliability and identify reconciliation exceptions.

---

## 🧭 Business context

Goods and Services Tax (GST) is a significant component of India's indirect tax system and government revenue. Monthly collection data can provide useful signals about revenue trends and the composition of collections. However, meaningful analysis depends on more than plotting totals: data completeness, consistent reporting periods, component definitions and reconciliation checks also matter.

This project approaches the dataset from a **finance and reporting perspective**. It explores monthly gross GST collections, compares domestic and import components, summarises financial-year totals and tests whether the reported gross collection agrees with the sum of its components.

### 🎯 Questions explored

- How has monthly gross GST collection moved across the period?
- Which financial year recorded the highest reported total?
- What is the cumulative contribution of domestic and import collections?
- Are the records complete, correctly dated and free from exact duplicates?
- Do domestic plus import collections match reported gross GST in every month?
- What limitations should be disclosed before using the results in financial reporting?

---

## 📊 Key findings

The figures below are based on the supplied dataset and the analysis performed in the notebook.

| Indicator | Result |
|---|---:|
| Monthly observations | **105** |
| Dataset fields | **18** |
| Cumulative reported gross GST | **₹14,131,771 crore** |
| Average monthly gross GST | **₹134,588.3 crore** |
| Median monthly gross GST | **₹131,526 crore** |
| Highest financial-year total | **FY 2025–26: ₹2,331,818 crore** |
| FY 2024–25 to FY 2025–26 change | **Approximately +5.6%** |
| Domestic collection total | **₹10,584,015 crore** |
| Import collection total | **₹3,547,756.1 crore** |
| Domestic / import share of reported gross | **Approximately 74.9% / 25.1%** |
| Highest monthly collection | **April 2025: ₹236,716 crore** |
| Lowest monthly collection | **July 2017: ₹21,572 crore** |

### 🔍 What the results indicate

- Domestic collections account for the larger share of the cumulative reported gross total in this dataset.
- FY 2025–26 has the highest financial-year total in the supplied series.
- The dataset contains no missing values or exact duplicate monthly records according to the notebook's checks.
- The monthly component-to-gross reconciliation difference is small but non-zero in some periods, reaching a maximum absolute difference of **₹4 crore**.
- FY 2017–18 contains only nine months because the series begins in July 2017; it is therefore a partial year and should not be compared directly with full-year totals.

> **Analytical integrity note:** A small difference is still a difference. The project flags the component reconciliation variance for source-level verification rather than describing the data as perfectly reconciled. The dataset is descriptive and does not, by itself, establish the economic or policy causes of collection movements.

---

## 🛠️ Technology stack

| Technology | How it is used |
|---|---|
| **Python** | Core programming and analysis |
| **Pandas** | CSV ingestion, data inspection, cleaning, grouping and aggregation |
| **NumPy** | Numerical operations and analytical calculations |
| **Matplotlib** | Statistical and financial charts |
| **Seaborn** | Exploratory visualisation |
| **Google Colab / Jupyter** | Notebook-based, reproducible workflow |

---

## 🔄 Project workflow

The notebook follows an end-to-end analytical process:

1. **Business understanding** — define the finance questions and analysis scope.
2. **Data ingestion** — load the monthly GST collection CSV.
3. **Data inspection** — review dimensions, column names, data types and descriptive statistics.
4. **Data quality assessment** — check missing values, duplicates, dates, numeric fields and monthly coverage.
5. **Data preparation** — prepare the analysis dataset and retain source traceability.
6. **Exploratory analysis** — examine monthly collection behaviour and component composition.
7. **Financial aggregation** — calculate monthly and financial-year summaries.
8. **Visualisation** — build trend, comparison and distribution charts.
9. **Reconciliation** — compare reported gross GST with domestic plus import totals.
10. **Reporting and export** — communicate findings and save prepared analysis outputs.

---

## 📈 Visual analysis

The notebook includes the following visualisations:

| Visual | Analytical purpose |
|---|---|
| 📉 Monthly trend line | Examine gross GST collection over time |
| 📊 Financial-year bar chart | Compare reported annual collection totals |
| ⚖️ Domestic vs. import comparison | Understand the cumulative collection mix |
| 📦 Histogram | Review the distribution of monthly gross collections |
| 🔎 Box plot / IQR screening | Screen for unusually high monthly observations |
| 🧩 Summary dashboard | Bring key views together for quick review |

### Dashboard preview

Add the exported dashboard image to `outputs/GST_Revenue_Dashboard.png` and it will render here:

![GST Revenue Analysis Dashboard](outputs/GST_Revenue_Dashboard.png)

---

## 🧪 Data quality & reconciliation controls

Data reliability is a core part of this project—not an afterthought.

### Data quality checks

- Missing-value assessment
- Exact duplicate-row check
- Duplicate monthly-date check
- Date parsing and reporting-period review
- Numeric-field validation
- Financial-year month-count review
- IQR-based screening for unusually high monthly values

### Reconciliation checks

**Financial-year aggregation check**

The notebook checks whether financial-year aggregation is consistent with the monthly reported gross GST values.

**Component-to-gross check**

The notebook calculates:

```python
Reconciliation_Difference = (
    Gross_GST_Collection
    - (Gross_Domestic + Gross_Imports)
)
```

The maximum absolute monthly difference identified is **₹4 crore**. This variance should be checked against the original source publication and the field definitions before the analysis is used for formal reporting.

---

## 🗂️ Repository structure

A clean, recruiter-friendly structure is recommended:

```text
gst-revenue-reconciliation-india/
│
├── GST_Revenue_Reconciliation.ipynb
│
├── data/
│   └── GST_Monthly_Collections.csv
│
├── outputs/
│   ├── GST_Revenue_Dashboard.png
│   ├── GST_Analysis_Prepared.csv
│   └── GST_Financial_Year_Summary.csv
│
├── README.md
└── requirements.txt
```

Keep the raw dataset unchanged in `data/` and save prepared files separately in `outputs/`. This makes the workflow easier to review and reproduce.

---

## 🚀 Run the project

### Option 1 — Google Colab

1. Download or clone this repository.
2. Open `GST_Revenue_Reconciliation.ipynb` in Google Colab.
3. Upload `GST_Monthly_Collections.csv` when prompted, or update the notebook's data path to the file in your Colab session.
4. Run the notebook cells from top to bottom.
5. Review the charts, reconciliation checks and exported outputs.

### Option 2 — Run locally

**1. Clone the repository**

```bash
git clone https://github.com/<your-username>/gst-revenue-reconciliation-india.git
cd gst-revenue-reconciliation-india
```

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

**3. Launch Jupyter**

```bash
jupyter notebook
```

Open `GST_Revenue_Reconciliation.ipynb` and run the cells in sequence. Ensure the CSV path in the notebook matches the location of the dataset.

### `requirements.txt`

```text
pandas
numpy
matplotlib
seaborn
jupyter
```

---

## 💼 Skills demonstrated

This project provides practical evidence of the following capabilities:

- **Financial analysis:** monthly revenue trends, financial-year summaries and component contribution analysis.
- **Python for finance:** working with structured financial datasets using Pandas and NumPy.
- **Exploratory data analysis:** understanding distributions, movements and patterns in time-based data.
- **Data cleaning and validation:** checking completeness, duplicates, date consistency and numeric fields.
- **Reconciliation mindset:** calculating differences, validating totals and documenting exceptions.
- **Data visualisation:** communicating findings through clear charts and a summary dashboard.
- **Business communication:** translating analytical results into finance-focused observations and review points.

### 🎯 Relevant role areas

- Financial Analyst
- Finance / MIS Analyst
- Junior Data Analyst
- Tax or Revenue Operations Analyst
- Business Analyst — Finance

---

## 🧠 Limitations & responsible interpretation

- The analysis covers only the period and fields available in the supplied dataset.
- FY 2017–18 is a nine-month partial year; comparisons with full financial years require care.
- Domestic plus import totals do not exactly match reported gross GST in every month. The maximum absolute difference is ₹4 crore and requires source-level verification.
- IQR screening is a statistical screening method; it does not prove that all unusual business movements have been identified.
- The dataset alone cannot explain why GST collections increased or decreased. Economic, policy or administrative explanations would require additional supporting data.
- Source definitions and publication details should be verified before external or formal reporting.

---

## 📚 Data source & attribution

The supplied dataset records the source attribution as:

**“GSTN - 9 Years of GST Statistical Report (2017-2026)”**

Source URL recorded in the dataset: [GSTN](https://gstn.org.in/)

This repository presents an independent academic analysis of the supplied data. It is not an official GSTN publication, government report or assurance opinion. Please retain source attribution when reusing the dataset and verify the original publication's definitions before drawing formal conclusions.

---

## 👤 About the author

**[Your Name]**  
MBA Finance | Aspiring Finance & Data Analytics Professional

I am developing practical skills at the intersection of finance and data analytics, with an interest in using Python to organise financial data, validate reported figures and communicate business-relevant insights.

- **GitHub:** [Your GitHub profile](https://github.com/<your-username>)
- **LinkedIn:** [Your LinkedIn profile](https://www.linkedin.com/in/<your-linkedin-id>/)
- **Email:** [Your professional email]

---

## ⭐ If you find this project useful

If this project demonstrates a useful approach to financial data analysis, feel free to ⭐ star the repository or share feedback and suggestions.

<div align="center">

**Built with 📊 financial thinking, 🐍 Python and a focus on data quality.**

*GST Revenue Reconciliation | MBA Finance Project*

</div>
