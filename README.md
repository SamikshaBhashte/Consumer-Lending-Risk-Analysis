# 🏦 Consumer Lending Risk Analysis

**Data Cleaning | Exploratory Data Analysis | Statistical Analysis**

## 📌 Project Overview

This project focuses on analyzing consumer lending data to identify factors associated with loan repayment difficulties. It explores applicant information, financial details and previous loan history to understand credit risk patterns.

## 🎯 Objectives

- Analyze applicant demographics and financial information.
- Identify patterns associated with payment difficulties.
- Study previous loan approval and rejection history.
- Perform exploratory data analysis and correlation analysis.
- Apply statistical hypothesis testing.
- Generate meaningful business insights and recommendations.

## 📂 Datasets

The project uses three datasets:

1. `credit_risk_applicants.csv` – Applicant information and repayment status.
2. `credit_risk_previous_loans.csv` – Historical loan application details.
3. `credit_risk_metadata.csv` – Dataset variable descriptions.

**Target Variable:**
- `0` – No payment difficulties.
- `1` – Payment difficulties.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook / Google Colab

## 🔄 Project Workflow

1. Data Loading
2. Data Profiling
3. Data Cleaning
4. Feature Engineering
5. Exploratory Data Analysis
6. Correlation Analysis
7. Statistical Hypothesis Testing
8. Business Insights and Recommendations

## 🧹 Data Cleaning

- Duplicate applicant ID checking and removal.
- Invalid target value filtering.
- Age calculation from birth days.
- Employment anomaly identification.
- Employment duration calculation.
- Previous loan aggregation by applicant.

## 📊 Analysis Performed

- Univariate Analysis
- Bivariate Analysis
- Multivariate Analysis
- Missing Value Analysis
- Outlier Analysis
- Correlation Analysis
- Statistical Hypothesis Testing

## 📁 Project Structure

```text
Consumer-Lending-Risk-Analysis/
│
├── Data/
│   ├── credit_risk_applicants.csv
│   ├── credit_risk_previous_loans.csv
│   ├── credit_risk_metadata.csv
│   └── Processed/
│       ├── applicants_cleaned.csv
│       └── previous_loans_aggregated.csv
│
├── notebooks/
│   ├── Data_Cleaning.ipynb
│   └── EDA_Analysis.ipynb
│
├── scripts/
│   └── data_cleaning.py
│
├── README.md
└── requirements.txt
```

## 🚀 How to Run

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels jupyter
```

Run the data cleaning script:

```bash
python data_cleaning.py
```

Open the notebooks using Jupyter Notebook or Google Colab and execute the cells sequentially.

## 💡 Expected Outcome

The project aims to identify borrower characteristics and historical loan patterns associated with repayment difficulties and provide data-driven insights to support responsible lending risk assessment.
