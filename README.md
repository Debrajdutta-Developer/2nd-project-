# Sales Performance Analysis

A Python/pandas notebook-style analysis script for exploring a tabular sales dataset. The project demonstrates basic data cleaning, KPI calculation, aggregation, and chart generation.

## Analysis workflow

1. Load a CSV dataset with pandas.
2. Remove duplicate rows and rows containing missing values.
3. Parse the `Order Date` column.
4. Calculate total sales, total profit, and average order value.
5. Aggregate sales by region and product.
6. Plot regional sales and sales over time with Matplotlib.

## Requirements

- Python 3.10+
- pandas
- Matplotlib

Install dependencies:

```bash
python -m pip install pandas matplotlib
```

## Run

The script currently expects a file named `your_dataset.csv` in the working directory:

```bash
python "Python code.py"
```

The CSV must contain the columns `Order Date`, `Sales`, `Profit`, `Order ID`, `Region`, and `Product`.

## Important limitations

- The repository does not include the source CSV used by the script.
- The README's example insights are not verified results from a committed dataset.
- The script uses `dropna()`, which removes any row with a missing value; review this policy before analyzing real business data.
- This is an educational analysis example, not a validated business intelligence pipeline.

Use a properly licensed dataset and avoid committing confidential or personally identifiable sales records.
