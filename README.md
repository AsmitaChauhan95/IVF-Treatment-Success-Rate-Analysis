# IVF Treatment Success Rate Analysis

Which patient and treatment factors are linked to IVF success? End-to-end analysis with Python (EDA), SQL and Power BI.

## Business question
Which factors (for example age group and treatment indication) are associated with higher pregnancy and live-birth rates?

## Data
- **Dataset 1 (main):** 755 patient records x 23 attributes: age, spouse age, clinical pregnancy, live birth, abortion, hormone levels (FSH, E2, progesterone, AMH), BHCG, oocytes, embryo transfer day, endometrial thickness, treatment indication.
- **Datasets 2-4:** three further IVF/fertility datasets (mother/offspring/ELISA biomarker data, an ART treatment dataset) explored the same way.
- **Data issues handled:** inconsistent entries in the outcome column (for example `N`, `1(0)`), blanks and missing values.

## Tools
Python (Pandas, NumPy, Matplotlib), SQL (MySQL), Power BI, Excel

## Method
1. **Cleaning and preprocessing:** standardised inconsistent values and handled missing data.
2. **EDA:** descriptive statistics (mean, variance, skewness, kurtosis, percentiles), distributions and outliers per column, and relationships with the outcome.
3. **SQL:** aggregations, `CASE WHEN`, CTEs and window functions (`ROW_NUMBER`) to study treatment data and success trends. See [`sql/`](sql).
4. **Power BI:** dashboard of success rates by age group and treatment type. See [`powerbi/`](powerbi).

## Key findings (dataset 1)
> Check these against the notebook and dashboard before publishing.

- Overall live-birth rate is about **54%** (406 of 755 patients).
- Live-birth rate falls with age: **~60%** under 30, **~57%** at 30-34, **~47%** at 35-39 and **~36%** at 40+ (only 31 patients in the 40+ group).
- Male-factor indication has the lowest live-birth rate (**40%**, but only 25 patients), versus about 52-58% for most other indications.
- TODO: add one finding from the hormone analysis (for example AMH or FSH versus outcome).

## Recommendations
- Counsel older patients (35+) early about lower expected success rates and options.
- TODO: one recommendation based on the dashboard.

## Dashboard
![Dashboard](images/dashboard_overview.png)

## Repository structure
```
├── data/        # four source Excel files (patient names removed)
├── notebooks/   # four EDA notebooks, one per dataset
├── sql/         # three SQL scripts (EDA, cleaning, group comparison)
├── powerbi/     # Power BI dashboard (.pbix)
├── images/      # dashboard screenshots
├── requirements.txt
└── README.md
```
Patient names were removed from dataset 1 before publishing.

## How to run
```
pip install -r requirements.txt
jupyter notebook notebooks/01_eda_first_dataset.ipynb
```

## Limitations
Small, observational sample, so results show association, not cause. The 40+ and male-factor groups are very small.
