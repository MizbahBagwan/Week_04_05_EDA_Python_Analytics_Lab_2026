# Report Template - P01: Data Intake, Schema Reading and Data Dictionary

## 1. Objective

The objective of this practical was to understand the structure of the given dataset before starting analysis. The dataset was examined by identifying its columns, data types, missing values, and overall schema. A data dictionary and schema audit were prepared for better understanding of the dataset.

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

The dataset was loaded using the Pandas library. The dataset structure was explored using functions such as `head()`, `info()`, `describe()`, and `isnull()`. A data dictionary and schema audit were created and saved in the outputs folder.

Python libraries used:
- pandas
- numpy

## 4. Code and Outputs

The following output files were generated:

- data_dictionary.csv
- schema_audit.csv

These files were saved in the `outputs` folder.

## 5. Statistical Interpretation

The dataset contains 481 records and 13 columns with both numerical and categorical variables. The schema audit helped identify data types and missing values. Understanding the dataset structure before analysis reduces errors and improves the quality of further statistical analysis.

## 6. Conclusion

- **The main finding is** that the dataset structure and schema were successfully identified.
- **The evidence is** the generated data dictionary and schema audit reports.
- **This matters because** understanding the dataset helps perform accurate exploratory data analysis.
- **One limitation is** that some columns contain missing values that require cleaning.
- **My recommendation is** to complete data quality checks before beginning statistical analysis.