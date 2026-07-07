# Report Template - P08: Sampling, Standard Error and Confidence Intervals

## 1. Objective

The objective of this practical is to understand how sampling can be used to estimate population characteristics. It also demonstrates the calculation of the sample mean, standard error, and 95% confidence interval. This helps measure the reliability and accuracy of sample-based estimates for decision-making.

---

## 2. Dataset Used

- **Dataset file:** sales_data.csv
- **Number of rows:** 481
- **Number of columns:** 13
- **Key columns:** quantity, unit_price, discount, sales, profit, delivery_days, customer_satisfaction

---

## 3. Method

The dataset was loaded and numeric columns were converted into the correct data type. A random sample of sales values was selected from the dataset. The sample mean, standard error, and 95% confidence interval were calculated using Python. The results were saved as `sampling_experiment.csv` and `confidence_interval_notes.md`.

**Python libraries used:**
- pandas
- numpy
- scipy

---

## 4. Code and Outputs

### Important Outputs
- `sampling_experiment.csv`
- `confidence_interval_notes.md`

### Main Code Used

```python
sample = work["sales"].dropna().sample(n=50, random_state=42)
sample_mean = sample.mean()
sample_std = sample.std(ddof=1)
se = sample_std / np.sqrt(len(sample))
```

---

## 5. Statistical Interpretation

The sample mean represents the average sales value obtained from a random sample instead of the entire dataset. The standard error measures how much the sample mean is expected to vary if different samples are selected. The 95% confidence interval provides a range that is likely to contain the true population mean. A smaller standard error and narrower confidence interval indicate more reliable estimates, making sample-based analysis useful for business decision-making.

---

## 6. Conclusion

- **The main finding is** that the sample mean provides a reliable estimate of the population mean.
- **The evidence is** the calculated standard error and the 95% confidence interval obtained from the sampling experiment.
- **This matters because** organizations can make accurate decisions using sample data instead of analyzing the complete dataset.
- **One limitation is** that different random samples may produce slightly different confidence intervals.
- **My recommendation is** to use sufficiently large random samples and always report confidence intervals to improve the reliability of statistical conclusions.