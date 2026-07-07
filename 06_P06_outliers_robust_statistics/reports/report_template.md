# Report Template - P06: Outlier Detection and Robust Statistics

## 1. Objective

The objective of this practical is to identify outliers in the dataset using the IQR method and visualize them with a boxplot. The analysis helps determine whether extreme values should be removed, capped, or retained. This improves the accuracy and reliability of data analysis.

---

## 2. Dataset Used

- **Dataset file:** retail_operations_messy.csv
- **Number of rows:** 481
- **Number of columns:** 13
- **Key columns:** profit, sales, quantity, discount, region, category

---

## 3. Method

The dataset was loaded using Pandas and numeric columns were prepared for analysis. The IQR (Interquartile Range) method was used to identify outliers in the profit column. A boxplot was created using Matplotlib to visualize the outliers. The detected outliers, decision log, and boxplot were saved in the outputs folder.

**Python libraries used:**
- Pandas
- NumPy
- Matplotlib

---

## 4. Code and Outputs

Include important code snippets or screenshots from the notebook.

**Generated Outputs:**
- outlier_table.csv
- outlier_decision_log.md
- profit_boxplot.png

---

## 5. Statistical Interpretation

The IQR method detected several profit values outside the normal range. These values are considered outliers because they lie beyond the lower and upper IQR limits. The boxplot clearly highlights these extreme observations. Outliers may influence averages and other statistical measures, so they should be reviewed carefully before making business decisions.

---

## 6. Conclusion

- **The main finding is** that the dataset contains outliers in the profit values.
- **The evidence is** the IQR calculation, outlier table, and profit boxplot, which identified values outside the normal range.
- **This matters because** outliers can affect statistical analysis and business decisions if they are not handled properly.
- **One limitation is** that some outliers may represent genuine business transactions rather than data errors.
- **My recommendation is** to review all detected outliers carefully and remove or cap only those confirmed to be incorrect before further analysis.