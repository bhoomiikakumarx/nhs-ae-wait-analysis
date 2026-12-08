# NHS England Type 1 A&E Waiting Times Analysis

This project looks at monthly NHS England Type 1 (major A&E) performance across 120 hospital trusts—roughly 1.52 million visits—using Python, Pandas, SQLite, and SciPy inside a Jupyter Notebook.

## Questions I Wanted to Answer

1. How much does 4-hour A&E performance vary across NHS regions?
2. Do busier hospitals actually have worse waiting times?
3. Where are the longest waits (12+ hours) concentrated?

## What the Data Showed ([Month Year])

* **Busier hospitals aren't necessarily slower.** A Spearman rank correlation between monthly attendances and 4-hour performance showed no statistically significant link (`r = 0.150`, `p = 0.1026`). Trusts with similar patient volumes are spread widely around the **59.1% median**, pointing toward bed capacity and discharge bottlenecks rather than front-door demand alone.
* **4-hour targets can hide severe waits.** London had the best regional 4-hour rate (**62.8%**, compared to **57.5%** in the North West), yet still logged **10,642 waits of 12+ hours**. That is more than double North East & Yorkshire (**4,543**), even though North East & Yorkshire had a lower 4-hour rate (**60.2%**).
* **A handful of trusts carry a huge share of 12+ hour delays.** Just 5 of the 120 trusts accounted for **15.6%** (9,009 out of 57,840) of all 12+ hour decision-to-admit waits nationwide, led by University Hospitals Birmingham (2,232) and Royal Free London (2,128).

![Hospital Size vs 4-Hour Performance](outputs/wait_times_chart.png)

## What's Inside

* `analysis.ipynb` – Walks through the full workflow: checking the raw NHS CSV, filtering down to Type 1 departments (removing totals and zero-attendance rows), loading the cleaned data into a local SQLite database for weighted regional queries, running the Spearman correlation, and saving the chart.
* `outputs/wait_times_chart.png` – Scatter plot comparing monthly Type 1 attendances against 4-hour performance.

## Running It Locally

```bash
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Open `analysis.ipynb` in VS Code (with the Jupyter extension) or launch Jupyter Notebook (`jupyter notebook`) and run the cells from top to bottom.
