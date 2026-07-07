# Report Template - P03: Descriptive Statistics and Distribution Reading

## 1. Objective

The objective of this practical was to calculate descriptive statistics for the numerical columns of the dataset. Measures such as mean, median, mode, standard deviation, quartiles, and interquartile range (IQR) were used to understand the data distribution. This analysis helps identify normal, high, low, and unusual values before further statistical analysis.

## 2. Dataset Used

- Dataset file: retail_operations_messy.csv
- Number of rows: 481
- Number of columns: 13
- Key columns:
  - order_id
  - quantity
  - unit_price
  - sales
  - discount
  - profit

## 3. Method

The dataset was loaded using the Pandas library. Descriptive statistics were calculated using functions such as `describe()`, `mean()`, `median()`, `mode()`, `std()`, and `quantile()`. A summary table containing the statistical measures was generated and saved in the outputs folder.

Python libraries used:
- pandas
- numpy

## 4. Code and Outputs

The following output file was generated:

- numeric_summary.csv

The output was saved in the `outputs` folder.

## 5. Statistical Interpretation

The descriptive statistics summarize the numerical data by showing the average values, spread, and distribution of each variable. The mean and median indicate the central tendency, while the standard deviation measures variability. Quartiles and IQR help identify the spread of the data and detect potential unusual values.

## 6. Conclusion

- **The main finding is** that the numerical variables were successfully summarized using descriptive statistics.
- **The evidence is** the generated `numeric_summary.csv` containing measures such as mean, median, standard deviation, quartiles, and IQR.
- **This matters because** descriptive statistics provide a clear understanding of the data before advanced analysis.
- **One limitation is** that descriptive statistics alone cannot identify all relationships or patterns in the dataset.
- **My recommendation is** to use these statistics along with visualization and further exploratory analysis for better insights.