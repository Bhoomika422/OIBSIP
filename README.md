# Retail Sales Data Analysis (EDA)

**Internship:** Oasis Infobyte -- Data Analytics\
**Project:** Exploratory Data Analysis on Retail Sales Data\
**Dataset:** [Retail Sales Dataset --
Kaggle](https://www.kaggle.com/datasets/mohammadtalib786/retail-sales-dataset)

## Project Overview

This project performs exploratory data analysis (EDA) on a retail sales
dataset to understand revenue trends, product-category performance, and
customer purchasing patterns. The analysis uses Python, Pandas,
Matplotlib, and Seaborn.

## Objectives

-   Inspect the structure and quality of the dataset.
-   Check missing values, duplicate records, and data consistency.
-   Analyse monthly and quarterly revenue trends.
-   Compare revenue and quantity sold across product categories.
-   Explore purchasing patterns by gender and age group.
-   Examine correlations between numerical variables.
-   Communicate findings through tables and visualizations.

## Dataset Description

The dataset contains **1,000 records and 9 columns**:

  Column             Description
  ------------------ -------------------------------
  Transaction ID     Unique transaction identifier
  Date               Transaction date
  Customer ID        Customer identifier
  Gender             Customer gender
  Age                Customer age
  Product Category   Product category
  Quantity           Number of units purchased
  Price per Unit     Price of one unit
  Total Amount       Total transaction amount

**Data note:** The Kaggle dataset description identifies this dataset as
synthetic. It is used here for educational and exploratory practice;
results should not be generalized to actual retail customers or markets.

## Tools and Libraries

-   Python
-   Jupyter Notebook
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn

## Project Workflow

1.  Imported the required Python libraries.
2.  Loaded the CSV dataset and inspected its structure.
3.  Checked missing values and duplicate records.
4.  Converted the transaction date to datetime format.
5.  Validated `Total Amount` against `Quantity × Price per Unit`.
6.  Created year, month, quarter, day, and age-group features.
7.  Analysed monthly and quarterly revenue.
8.  Compared revenue and transaction counts across product categories.
9.  Examined gender-wise and age-group purchasing patterns.
10. Visualized numerical correlations, price distributions, and
    quantities sold.
11. Summarized the findings and limitations.

## Key Findings

-   The dataset contains **1,000 records and 9 original columns**.
-   Initial quality checks found **no missing values and no duplicate
    rows**.
-   Total recorded revenue is **456,000**.
-   **Electronics** generated the highest category revenue
    (**156,905**), followed by Clothing (**155,580**) and Beauty
    (**143,515**).
-   **Clothing** had the highest quantity sold (**894 units**), while
    Electronics generated the highest revenue.
-   Female customers contributed **232,840** in revenue; male customers
    contributed **223,160**.
-   The **46--55** age group generated the highest total revenue
    (**100,690**).
-   The **18--25** age group had the highest average spend per
    transaction (**500.30**).
-   **May 2023** was the highest-revenue complete month (**53,150**).
    September 2023 was the lowest-revenue complete month (**23,620**).
-   January 2024 contains only **2 transactions across 1 recorded day**,
    so it is treated as an incomplete month and is not directly compared
    with full months.

*All monetary figures are reported in the dataset's units; the dataset
does not establish a currency.*

## Visualizations

The notebook includes:

-   Monthly revenue trend
-   Quarterly revenue comparison
-   Revenue by product category
-   Transaction counts by product category
-   Gender-wise revenue comparison
-   Revenue by age group
-   Gender vs. product-category heatmap
-   Numerical correlation heatmap
-   Product price distribution by category
-   Total quantity sold by product category

## Repository Structure

``` text
OIBSIP/
└── Task1_Retail_Sales_EDA/
    ├── Retail_Sales_EDA.ipynb
    ├── README.md
    └── dataset/
        └── retail_sales.csv
```

## How to Run

1.  Download or clone this repository.
2.  Download the dataset from the Kaggle link above.
3.  Place the CSV file in the project folder, or update the `DATA_PATH`
    variable in the notebook.
4.  Install the required libraries:

``` bash
pip install pandas numpy matplotlib seaborn jupyter
```

5.  Open Jupyter Notebook and run `Retail_Sales_EDA.ipynb` from top to
    bottom.

## Conclusion

This project demonstrates a structured EDA workflow using Python. It
highlights differences between revenue and quantity sold across product
categories, and explores customer purchasing patterns by gender and age
group. Since the dataset is synthetic and January 2024 is only partially
represented, the results are educational observations rather than
evidence of real-world retail behaviour.

## Limitations and Future Scope

-   The dataset is synthetic and may not reflect actual customer
    behaviour.
-   The time period includes only one recorded day in January 2024.
-   The dataset contains a limited number of product categories and
    price points.
-   Future analysis could include customer-level segmentation,
    repeat-purchase analysis, and larger real-world datasets.

------------------------------------------------------------------------

**Project completed as part of the Oasis Infobyte Data Analytics
internship.**
