# E-Commerce A/B Testing – Conversion Analysis

## Project Overview

This project analyzes the performance of two e-commerce webpages using A/B testing to determine whether the new webpage improves user conversion rates compared to the existing webpage.

The project includes data cleaning, exploratory data analysis, statistical hypothesis testing, business recommendations and an interactive Power BI dashboard.

## Business Objective

To determine whether the new webpage should replace the existing webpage based on conversion performance and statistical evidence.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Google Colab
- Microsoft Power BI
- DAX (Data Analysis Expressions)

## Dataset Description

Dataset Source: Kaggle – E-commerce A/B Testing Dataset.

The original dataset contains 294,478 records and five columns.

| Column | Description |
|---|---|
| user_id | Unique user identifier |
| timestamp | Date and time of user interaction |
| group | Control or treatment group |
| landing_page | Old or new webpage |
| converted | Conversion status (0 or 1) |

## Project Workflow

1. Dataset collection and inspection
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Data visualization
5. Statistical hypothesis testing
6. Business recommendations
7. Power BI dashboard development

## Data Cleaning

- Checked for missing values.
- Identified duplicate records and user IDs.
- Removed 3,893 mismatched group and webpage records.
- Removed one remaining duplicate user record.
- Converted timestamps into datetime format.
- Validated the cleaned dataset.

Final dataset: 290,584 unique user records.

## Key Performance Indicators

| Metric | Value |
|---|---:|
| Total Users | 290,584 |
| Total Conversions | 34,753 |
| Non-Conversions | 255,831 |
| Overall Conversion Rate | 11.96% |
| Old Webpage Conversion Rate | 12.04% |
| New Webpage Conversion Rate | 11.88% |
| Conversion Rate Difference (New - Old) | -0.1578 percentage points |

## Statistical Hypothesis Testing

### Null Hypothesis (H0)

There is no difference between the conversion rates of the old and new webpages.

### Alternative Hypothesis (H1)

There is a difference between the conversion rates of the old and new webpages.

### Test Results

- Statistical test: Two-proportion Z-test
- Significance level: 0.05
- Z-statistic: 1.3109
- P-value: 0.1899
- Decision: Fail to reject the null hypothesis.

The difference in conversion rates is not statistically significant at the 5% significance level.

## Power BI Dashboard

The dashboard includes:

- Total users
- Total conversions
- Non-conversions
- Overall conversion rate
- Conversion rate comparison
- Conversion outcomes by webpage
- Daily conversion rate trends
- A/B testing results
- Business recommendation

### Dashboard Preview

![Power BI Dashboard](screenshots/power-bi-dashboard.png)

[View Power BI Dashboard (PDF)](AB_Testing_Dashboard.pdf)

## Business Recommendation

Retain the existing webpage until further testing provides sufficient statistical evidence that the new webpage improves conversion rates.

## Limitations

- Removing mismatched records may introduce selection bias.
- The analysis focuses primarily on conversion rates.
- Additional metrics such as revenue, engagement and customer retention were not included.
- Statistical insignificance does not establish that both webpages are equally effective.

## Project Structure

```text
ab-testing-ecommerce-conversion/
├── screenshots/
│   └── power-bi-dashboard.png
├── AB_Testing_Analysis.ipynb
├── AB_Testing_Dashboard.pdf
├── README.md
└── .gitignore
```

The dataset files and Power BI source file are maintained locally.


## Conclusion

The existing webpage achieved a slightly higher conversion rate than the new webpage. However, the difference was not statistically significant.

This project demonstrates how data analysis, statistical testing and business intelligence can support evidence-based business decisions.

## Author

Irfaan Alee

B.Tech – Information Technology
