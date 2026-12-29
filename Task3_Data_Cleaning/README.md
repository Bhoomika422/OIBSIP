# Task 3 – Cleaning Data

**Oasis Infobyte | Data Analytics Internship | Level 1**

## Objective
Transform a deliberately messy café sales dataset into an analysis-ready dataset using Python, pandas, NumPy and Jupyter Notebook. Document cleaning decisions and audit results.

## Dataset
[Cafe Sales – Dirty Data for Cleaning Training (Kaggle)](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training)

The source CSV is `dirty_cafe_sales.csv` (10,000 rows, 8 columns).

## Cleaning workflow
- Audit missing markers, duplicates, numeric parsing and data types.
- Standardise categorical labels and convert missing markers to nulls.
- Impute categorical fields using the mode and numeric fields using reconstruction where possible, then median imputation.
- Check duplicate rows and transaction IDs.
- Convert numeric columns and parse transaction dates.
- Screen numeric columns using the 1.5 × IQR rule; retain flagged values for review.
- Export the cleaned data and audit reports.

## Results
| Metric | Before | After |
|---|---:|---:|
| Rows | 10,000 | 10,000 |
| Null / placeholder cells | 10,082 | 460 |
| Exact duplicate rows | 0 | 0 |
| Numeric/date dtype issues | 4 | 0 |

### Outlier report
| Column | IQR outliers | Decision |
|---|---:|---|
| Quantity | 0 | Retain for review |
| Price Per Unit | 0 | Retain for review |
| Total Spent | 268 | Retain for review |

## Limitations
460 transaction dates remain missing rather than inventing dates. Mode and median imputations are estimates, not verified original values. The total-spent missing count of 40 in the imputation log is after reconstruction; the initial count was 502. Review imputed values and flagged outliers before downstream analysis.

## Files
- `Task3_Data_Cleaning.ipynb` – documented cleaning notebook
- `Cafe_Sales_Cleaned.csv` – cleaned dataset
- `Data_Quality_Before.csv` and `Data_Quality_After.csv` – quality audits
- `Before_After_Summary.csv` – comparison
- `Outlier_Report.csv` – IQR screening results
- `Imputation_Log.csv` – missing-value treatment log

## How to run
1. Download the source CSV and place it alongside the notebook.
2. Install pandas, NumPy and Jupyter if needed.
3. Open the notebook and run all cells in order.
4. Review the exported CSV reports and remaining missing dates.
