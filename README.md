🔄 Project workflow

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
