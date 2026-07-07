# Report Template - P09: Hypothesis Testing for Business Questions

## 1. Objective

The objective of this practical was to perform hypothesis testing to determine whether the observed differences in business data are statistically significant. The analysis helps decide whether a claim about profit, discount, or regional performance is supported by the data. The practical also demonstrates how p-values are used for decision-making.

## 2. Dataset Used

- **Dataset file:** sales_data.csv
- **Number of rows:** 481
- **Number of columns:** 10
- **Key columns:** Region, Sales, Profit, Discount, Quantity, Unit Price, Delivery Days, Customer Satisfaction

## 3. Method

The dataset was first cleaned by converting numeric columns into the correct data type and handling missing values. A hypothesis test (Independent t-test) was performed to compare profit between two groups. The p-value obtained from the test was compared with the significance level (α = 0.05) to decide whether to reject or fail to reject the null hypothesis. The analysis was carried out using **Pandas**, **NumPy**, and **SciPy** libraries.

## 4. Code and Outputs

The analysis generated the following outputs:

- `region_profit_comparison.csv`
- `hypothesis_test_summary.md`

Important code included:
- Data preparation
- Hypothesis testing using `ttest_ind()`
- Saving summary results to the outputs folder

## 5. Statistical Interpretation

The hypothesis test compared the average profit between two groups. The p-value indicates whether the observed difference is statistically significant. If the p-value is less than 0.05, the null hypothesis is rejected, meaning that the difference is unlikely to have occurred by chance. If the p-value is greater than 0.05, there is not enough statistical evidence to conclude that a real difference exists. This analysis helps make reliable business decisions using statistical evidence instead of assumptions.

## 6. Conclusion

- **The main finding is** that hypothesis testing was used to determine whether the observed difference between groups was statistically significant.
- **The evidence is** the calculated p-value obtained from the statistical test.
- **This matters because** business decisions should be based on statistically significant evidence rather than random variation.
- **One limitation is** that the conclusion depends on the quality, size, and representativeness of the dataset.
- **My recommendation is** to use hypothesis testing together with other statistical analyses before making important business decisions.