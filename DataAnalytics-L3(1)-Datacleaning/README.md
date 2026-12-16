Cafe Sales Data Cleaning Project

 OIBSIP – Data Analytics Internship
Level 1 | Task 3 – Cleaning Data

 1. Project Overview
This project focuses on cleaning and preparing a real-world cafe sales dataset containing inconsistent, missing, and invalid values.

The main objective is to improve data quality, ensure consistency, handle missing values appropriately, and prepare a reliable dataset for further analysis.

The project was completed using Python in Jupyter Notebook.

 2. Dataset Information
- Dataset Name: DataAnalytics-L3(1)-Datacleaning
- Original File: `dirty_cafe_sales.csv`
- Cleaned File: `cafe_sales_cleaned.csv`
- Original Records: 10,000 rows
- Original Columns: 8

Dataset Columns

| Column | Description |
|---|---|
| Transaction ID | Unique transaction identifier |
| Item | Purchased product |
| Quantity | Number of items purchased |
| Price Per Unit | Price of one unit |
| Total Spent | Total transaction amount |
| Payment Method | Payment method used |
| Location | Transaction location |
| Transaction Date | Date of the transaction |

Dataset Source: [Kaggle – Cafe Sales Dirty Data](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-cleaning-training)

 3. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

4. Data Cleaning Process

The following steps were performed during the cleaning process:

4.1 Data Inspection
- Loaded and examined the original dataset.
- Reviewed column names and data types.
- Identified missing values.
- Checked for duplicate records.
- Identified invalid values such as `ERROR` and `UNKNOWN`.

4.2 Handling Missing and Invalid Values
- Converted numeric columns into appropriate numerical data types.
- Replaced invalid numeric entries with missing values.
- Recovered missing `Total Spent` values where possible.
- Imputed missing quantities using the median.
- Recovered missing unit prices using product-specific prices where reliable.
- Standardized missing and invalid categorical values as `Unknown`.

4.3 Data Consistency
- Compared `Total Spent` with the calculated value:
  `Quantity × Price Per Unit`
- Corrected inconsistent transaction totals based on this calculation.
- Preserved the original transaction totals in an auxiliary column during the cleaning process.

 4.4 Date Cleaning
- Converted the transaction date column into datetime format.
- Replaced invalid date entries with missing values.
- Preserved dates that could not be reliably recovered instead of inventing dates.

4.5 Outlier Detection

Applied the Interquartile Range (IQR) method.

Investigated potential outliers in numerical columns.

Retained identified values because the inspected transactions were mathematically plausible and consistent with the business rules.

4.6 Data Type Validation

Validated numerical and categorical data types.

Checked numerical ranges.

Confirmed that quantity and price values were positive.

Retained the original number of records.

 Project Files
DataAnalytics-L3(1)-Datacleaning/
├── Cafe_Sales_Data_Cleaning.ipynb
├── dirty_cafe_sales.csv
├── cafe_sales_cleaned.csv
└── README.md

 Conclusion
This project provided practical experience in identifying and handling common data quality issues using Python.
The cleaning process improved the dataset's consistency and reliability while preserving records that could not be safely corrected.
The final cleaned dataset is prepared for future exploratory data analysis and visualization.

 Author
Data Analytics Intern – OIBSIP
