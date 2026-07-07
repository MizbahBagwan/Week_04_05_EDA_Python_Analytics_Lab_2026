# Report Template - P02: Data Quality Audit, Missing Values and Cleaning

## 1. Objective

The objective of this practical was to examine the quality of the retail operations dataset. The dataset was checked for missing values, data types, duplicate records, and overall consistency. The cleaned dataset was then prepared for further exploratory data analysis.

## 2. Dataset Used

- Dataset file: retail_operations_messy.csv
- Number of rows: 481
- Number of columns: 13
- Key columns:
  - order_id
  - order_date
  - region
  - category
  - product
  - quantity
  - unit_price
  - sales
  - profit

## 3. Method

The dataset was loaded using the Pandas library. Data quality was examined by checking data types, missing values, and unique values. A quality audit report and missing value report were created. Missing records were removed to generate a cleaned dataset.

Python libraries used:
- pandas
- numpy

## 4. Code and Outputs

The following output files were generated:

- quality_audit.csv
- missing_report.csv
- retail_operations_cleaned.csv

These files are saved in the outputs folder.

## 5. Statistical Interpretation

The dataset contained missing values in a few columns, which could affect the accuracy of data analysis. After identifying these missing values, the incomplete records were removed to create a clean dataset. The cleaned dataset is more reliable for statistical analysis and visualization.

## 6. Conclusion

- The main finding is that the dataset contained missing values requiring cleaning.
- The evidence is the quality audit and missing value reports generated during the practical.
- This matters because clean data produces more accurate analysis and reliable business decisions.
- One limitation is that removing missing records may reduce the total number of observations.
- My recommendation is to always perform a data quality audit before starting exploratory data analysis.