# Fannie Mae Loan Performance Analysis

Exploratory analysis of Fannie Mae's Single-Family Loan Performance data with PySpark: delinquency, default risk, recovery and property values.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Apache Spark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

## Questions explored

- How do delinquency rates differ by loan term?
- How are FICO score, loan-to-value ratio, interest rate and loan status related?
- How does default risk change over time?
- What share of the loan amount is recovered after a default?
- How do property values move over the life of a loan?

## Data

Quarterly files (such as 2006 and 2007) from [Fannie Mae](https://capitalmarkets.fanniemae.com/credit-risk-transfer/single-family-credit-risk-transfer/fannie-mae-single-family-loan-performance-data). A free account is needed to download them. Selected columns are converted to Parquet before analysis. The raw data is not included here.

## Contents

| File | What it is |
|---|---|
| `Bigdata_Loan_Performance_Data_Insights (1).ipynb` | Full analysis (written for Google Colab) |
| `loan_performance.pdf`, `document.pdf` | Written material |

---

By [Vishal Fulsundar](https://github.com/vishalgwu) · [Portfolio](https://vishalgwu.github.io/vishal-portfolio/) · [LinkedIn](https://www.linkedin.com/in/vishalfulsundar/)
