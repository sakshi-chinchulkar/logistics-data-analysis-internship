# Logistics Data Analysis Project
 
A 4-week analytics project on the **DataCo Smart Supply Chain** dataset, progressing from strategic
planning through data cleaning, exploratory analysis, and (upcoming) predictive modeling.
 
**Dataset:** [DataCo Smart Supply Chain for Big Data Analysis](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) (Kaggle) — 180,000+ order records across customer, product, shipping, and financial fields.
 
**Tools:** Python, pandas, NumPy, scikit-learn, matplotlib, seaborn
 
## Structure
 
| Folder | Focus |
|---|---|
| [`week1/`](./week1) | Strategic planning — scenario definition, KPI selection, baseline metrics |
| [`week2/`](./week2) | Data cleaning — missing values, outlier treatment, normalization |
| [`week3/`](./week3) | Exploratory analysis & visualization — distributions, correlations, four core charts |
| `week4/` | Predictive modeling *(in progress)* |
 
## Key Findings So Far
 
- **On-time performance:** the dataset shows orders shipped consistently *ahead* of schedule, not late — delivery gap is right-skewed and negative across nearly the full dataset.
- **Shipping mode drives consistency:** Second Class and Standard Class show the widest variance in delivery timing; Same Day carries the smallest schedule buffer and the highest exposure to delay.
- **Order size ≠ profitability:** order quantity shows almost no correlation with profit per order (r ≈ 0.05), suggesting profitability is driven by other factors (category, discount rate, shipping mode).
