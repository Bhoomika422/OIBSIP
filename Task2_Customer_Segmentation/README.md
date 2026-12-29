# Customer Segmentation Analysis using RFM and K-Means

## Project Overview
Oasis Infobyte Data Analytics Internship — Level 1, Task 2. This project segments customers by purchasing behaviour using RFM analysis and K-Means clustering.

## Dataset
- Online Retail, UCI Machine Learning Repository
- Original records: 541,909
- Unique customers analyzed: 4,338
- Period: December 2010 – December 2011
- License: CC BY 4.0

[Dataset source](https://archive.ics.uci.edu/dataset/352/online+retail)

## Tools
Python, Jupyter Notebook, Pandas, NumPy, Matplotlib, Seaborn and Scikit-learn.

## Workflow
1. Load, inspect and clean data.
2. Perform exploratory data analysis.
3. Calculate customer-level RFM metrics.
4. Transform and scale features.
5. Evaluate cluster counts using the elbow method and silhouette score.
6. Apply K-Means, profile segments and recommend business actions.

## RFM Analysis
- Recency: Days since the last purchase, relative to the reference date.
- Frequency: Number of distinct invoices per customer.
- Monetary: Total purchase value per customer.

## Customer Segmentation Results
| Cluster | Customer segment | Customers | Percentage |
|---|---|---:|---:|
| 0 | High-value active | 713 | 16.44% |
| 1 | Low-engagement | 1,622 | 37.39% |
| 2 | Recent, low-frequency | 837 | 19.29% |
| 3 | High-value at-risk | 1,166 | 26.88% |

## Key Findings
- Cluster 0 has the highest average monetary value (8,088.02) and average purchase frequency (13.75).
- Cluster 1 is the largest segment (37.39%) and has the highest average recency (181.51 days).
- Cluster 2 contains relatively recent, low-frequency customers.
- Cluster 3 has an average monetary value of 1,801.78 and average recency of 71.64 days.

## Business Recommendations
| Segment | Suggested strategy |
|---|---|
| High-value active | Loyalty rewards and exclusive offers |
| Low-engagement | Re-engagement campaigns |
| Recent, low-frequency | Second-purchase incentives |
| High-value at-risk | Personalized win-back campaigns |

## Visualizations
- Monthly revenue and revenue by country
- RFM distributions
- Elbow method and silhouette score
- Customer cluster and segment visualizations

## Project Structure
```text
Task2_Customer_Segmentation/
├── Customer_Segmentation.ipynb
├── Online Retail.xlsx
├── customer_segments.csv
├── cluster_profile.csv
└── README.md
```

## How to Run
1. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
   ```
2. Place the dataset in the same folder as the notebook.
3. Open the notebook in Jupyter and run all cells sequentially.

## Conclusion
The project segmented 4,338 customers into four groups with different purchasing behaviours. These profiles can inform targeted retention, loyalty and marketing strategies.

## Limitations
- The data represents one retailer during a historical period.
- Records with missing customer IDs, cancelled invoices and non-positive quantities or prices were excluded.
- Results depend on feature scaling and the selected cluster count.
- Segment names are interpretive and should be checked against cluster profiles.

## Dataset Citation
Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository.

DOI: https://doi.org/10.24432/C5BW33
