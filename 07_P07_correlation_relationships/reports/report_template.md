# Report Template - P07: Correlation Relationships

## 1. Objective

The objective of this practical was to study the relationships between numeric variables using correlation analysis. A correlation matrix and heatmap were used to identify positive and negative relationships. The analysis helps understand which variables move together and supports better business decisions.

## 2. Dataset Used

- Dataset file: retail_operations_messy.csv
- Number of rows: 481
- Number of columns: 13
- Key columns:
  - quantity
  - unit_price
  - discount
  - sales
  - profit
  - delivery_days
  - customer_satisfaction

## 3. Method

The dataset was loaded using Pandas and numeric columns were converted to numeric data types. A correlation matrix was calculated using the Pearson correlation method. The results were visualized with a heatmap using Matplotlib. Finally, the correlation matrix, heatmap, and relationship notes were saved in the outputs folder.

**Libraries Used:**
- pandas
- numpy
- matplotlib.pyplot

## 4. Code and Outputs

Included:
- Correlation matrix
- Correlation heatmap
- relationship_notes.md

Generated output files:
- correlation_matrix.csv
- correlation_heatmap.png
- relationship_notes.md

## 5. Statistical Interpretation

The correlation analysis shows that Sales and Profit have a positive relationship, meaning higher sales are generally associated with higher profits. Discount has a negative relationship with Profit, suggesting that larger discounts may reduce profitability. Quantity shows a moderate positive relationship with Sales. The heatmap clearly highlights strong and weak relationships. However, correlation measures only association and should not be interpreted as proof of causation.

## 6. Conclusion

- **The main finding is** that Sales and Profit are positively correlated, while Discount is negatively correlated with Profit.
- **The evidence is** the correlation matrix and heatmap, which show the strength and direction of relationships among variables.
- **This matters because** it helps businesses improve pricing strategies and increase profitability.
- **One limitation is** that correlation does not establish a cause-and-effect relationship.
- **My recommendation is** to combine correlation analysis with additional statistical methods and business knowledge before making important decisions.