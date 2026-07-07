# Report Template - P04: Categorical Analysis, Grouping and Pivot Tables

## 1. Objective

The objective of this practical was to analyze categorical data using grouping and pivot tables. The dataset was grouped by region, category, and channel to compare sales, profit, and quantity. This analysis helps identify the performance of different business categories and supports better decision-making.

## 2. Dataset Used

- Dataset file: retail_operations_messy.csv
- Number of rows: 481
- Number of columns: 13
- Key columns:
  - region
  - category
  - channel
  - sales
  - profit
  - quantity

## 3. Method

The dataset was loaded using the Pandas library. The `groupby()` function and pivot tables were used to summarize sales, profit, and quantity by region, category, and channel. The grouped summaries were saved as CSV files for further analysis.

Python libraries used:
- pandas
- numpy

## 4. Code and Outputs

The following output files were generated:

- pivot_region.csv
- pivot_category.csv
- pivot_channel.csv

These files were saved in the `outputs` folder.

## 5. Statistical Interpretation

The grouped analysis showed how sales, profit, and quantity vary across different regions, categories, and sales channels. The pivot tables made it easy to compare business performance between groups and identify the highest and lowest performing categories. These summaries provide useful insights for business planning and decision-making.

## 6. Conclusion

- **The main finding is** that sales, profit, and quantity differ across regions, categories, and channels.
- **The evidence is** the generated pivot tables (`pivot_region.csv`, `pivot_category.csv`, and `pivot_channel.csv`).
- **This matters because** grouping and pivot tables simplify comparisons and highlight business performance across different categories.
- **One limitation is** that grouped summaries do not explain the reasons behind the observed differences.
- **My recommendation is** to combine grouped analysis with visualizations and further statistical analysis for deeper business insights.
