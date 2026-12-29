# Manufacturing Cost Analytics

## Project Overview

This project explores how operational and quality-related
factors are associated with manufacturing costs.

Using Python, I analyzed a dataset of 10,000 manufacturing
events to identify cost patterns and develop a multiple
linear regression model that supports informed business decisions.


## Business Challenge

Manufacturers collect extensive operational and quality data,
but identifying the factors associated with higher costs
remains a challenge.


## Analytical Objective

Determine whether five operational and quality measures
can explain more than 50% of the variation in
manufacturing costs.


## Dataset Overview

The analysis uses a publicly available Manufacturing Quality
Decisions dataset containing operational, quality, and cost information.

### Data Source and License

- **Dataset:** Manufacturing Quality Decisions
- **Author:** William Sewell
- **Source:** [Kaggle](https://www.kaggle.com/datasets/williamsewell/manufacturing-quality-decisions)
- **License:** [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)
- **Date retrieved:** November 2, 2026
- **Dataset file:** `manufacturing_quality_decisions_10000.csv`

The original dataset snapshot retrieved on November 2, 2026,
is included in this repository to support reproducibility
and maintain consistency with the reported analytical results.

Future updates to the source dataset may differ from the
version used in this analysis.

Credit for the dataset belongs to its original creator.
The analysis, statistical modeling, visualizations, and
business recommendations were developed for this project.


| Dataset Characteristic | Value |
|---|---:|
| Manufacturing events | 10,000 |
| Recorded variables | 23 |
| Observation period | July 2025 - January 2026 |
| Average cost per event | $29.04 |
| Missing values | 0 |
| Duplicate records | 0 |


## Selected Variables

### Independent Variables

- Machine age
- Process speed
- Defect severity
- Rework time
- Energy consumption

### Dependent Variable

Manufacturing cost per event (USD).



## Tools and Technologies

| Library | Application in This Project | Why It Was Selected |
|---|---|---|
| pandas | Data loading, manipulation, validation, and preparation | Provides efficient tools for working with structured datasets. |
| NumPy | Numerical calculations, percentiles, square roots, and bootstrap resampling | Supports efficient numerical operations and uncertainty estimation. |
| Matplotlib | Chart creation and customization | Provides control over chart layout, labels, colors, and formatting. |
| Seaborn | Statistical visualization | Helps identify distributions, relationships, and patterns in the data. |
| SciPy | Shapiro-Wilk normality test | Assesses whether regression residuals are consistent with a normal distribution. |
| statsmodels | OLS regression, HC3 robust standard errors, Breusch-Pagan testing, and VIF analysis | Supports statistical inference, coefficient interpretation, and regression diagnostics. |
| scikit-learn | Training and testing split, R², MAE, and MSE calculations | Supports model evaluation using consistent performance metrics and unseen observations. |

### Development and Portfolio Tools

| Tool | Purpose |
|---|---|
| Python | Primary programming language for the analytical workflow. |
| Jupyter Notebook | Combines executable code, visualizations, and analytical explanations. |
| Visual Studio Code | Project organization and documentation development. |
| Git | Version control and change tracking. |
| GitHub | Project hosting, technical documentation, and portfolio presentation. |


## Analytical Methodology

1. **Data Quality Validation** - Checked completeness,
   uniqueness, and valid value ranges.

2. **Exploratory Data Analysis** - Examined distributions
   and relationships between predictors and manufacturing costs.

3. **Data Preparation** - Encoded defect severity and
   applied an 80/20 training and testing split.

4. **Model Development** - Built a multiple linear
   regression model using 8,000 manufacturing events.

5. **Model Validation** - Evaluated performance on 2,000
   unseen events and assessed uncertainty through bootstrap
   resampling.



## Key Findings

### 1. Model Performance Exceeded the Project Benchmark

The multiple linear regression model explained 61.4%
of manufacturing cost variation in the holdout test dataset,
exceeding the project-defined benchmark of 50% by
11.4 percentage points.

### 2. Defect Severity Was Associated With Higher Costs

Holding other model predictors constant, the estimated
cost differences per manufacturing event, compared with
events without defects, were:

| Defect Severity | Estimated Additional Cost |
|---|---:|
| Severity 1 | $2.01 |
| Severity 2 | $19.35 |
| Severity 3 | $31.04 |

### 3. Defects Were Disproportionately Common in High-Cost Events

- Approximately 16% of all manufacturing events involved
  a recorded defect.
- Approximately 97% of high-cost events involved
  a recorded defect.
- High-cost events were defined as events costing
  more than $40.43.

These findings suggest that quality-related processes
should be a priority for further cost investigation.

The observed statistical associations do not establish
causation.


### 4. Rework Time and Energy Consumption Were Associated With Higher Costs

Holding the remaining predictors constant:

- Each additional minute of rework was associated with an
  estimated cost increase of $0.31.
- Each additional kWh of energy consumption was associated
  with an estimated cost increase of $19.28.
- Each additional year of machine age was associated with
  an estimated cost increase of $0.12.
- Process speed was not statistically significant.

### 5. High-Severity Defects Represent a Cost Improvement Opportunity

Severity 2 and severity 3 defects accounted for 994
manufacturing events, representing 9.94% of the dataset.

Their combined estimated incremental cost association was
$22,771.94, equivalent to 7.84% of total observed
manufacturing costs.


## Model Performance

| Performance Metric | Training | Testing |
|---|---:|---:|
| R-squared | 0.6018 | 0.6142 |
| MAE (USD) | 5.02 | 4.84 |
| RMSE (USD) | 10.89 | 10.63 |

### Statistical Validation

| Bootstrap Method | One-Sided 95% Lower Confidence Bound |
|---|---:|
| Event-level bootstrap | 0.5896 |
| Machine-level bootstrap | 0.5893 |

Both lower confidence bounds exceeded the proposed
R-squared benchmark of 0.50.

HC3 robust standard errors were applied to account for
heteroscedasticity in coefficient inference.


## Business Impact

The analysis identifies quality improvement, rework
reduction, and energy efficiency as areas for further
operational investigation.

### Illustrative Cost Reduction Scenarios

| High-Severity Defect Reduction | Illustrative Cost Reduction |
|---|---:|
| 10% | $2,277.19 |
| 25% | $5,692.98 |
| 50% | $11,385.97 |

These scenarios represent hypothetical opportunities
based on regression associations, not validated
financial savings.

### Recommendations

- Prioritize root cause analysis of high-severity defects.
- Investigate opportunities to reduce rework.
- Monitor energy consumption and operational efficiency.
- Evaluate equipment maintenance practices.
- Track manufacturing quality and cost through dashboards.
- Validate improvement initiatives through controlled pilots.


## Selected Visualizations

### Manufacturing Cost by Defect Severity

![Cost by Defect Severity](visualizations/09_defect_severity_vs_cost.png)

### Defect Prevalence Among High-Cost Events

![Defect Prevalence](visualizations/12_high_cost_defect_prevalence.png)

### Actual vs. Predicted Manufacturing Cost

![Actual vs Predicted Cost](visualizations/17_actual_vs_predicted_cost.png)

### Bootstrap Sensitivity Analysis

![Bootstrap Distributions](visualizations/18_bootstrap_r2_distributions.png)



## Project Limitations

- Statistical associations do not establish causality.
- The model underestimates some unusually high-cost
  manufacturing events.
- Residual nonnormality and heteroscedasticity were identified.
- Multicollinearity requires cautious interpretation of
  individual predictors.
- Independent machine-level and temporal validation
  is recommended.
- Illustrative cost reduction scenarios require
  operational validation.


 ## Repository Structure

```text
manufacturing-cost-analytics/
├── data/
├── visualizations/
├── Manufacturing Cost Analysis.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```


## Installation and Usage

1. Clone or download this repository.
2. Open a terminal in the project directory.
3. Create a Python virtual environment:

   ```bash
   python -m venv .venv
   ```

4. Activate the virtual environment (Windows Command Prompt):

   ```bash
   .venv\Scripts\activate.bat
   ```

5. Install the required dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

6. Place the dataset in the following location:

   ```text
   data/manufacturing_quality_decisions_10000.csv
   ```

7. Launch JupyterLab:

   ```bash
   python -m jupyterlab
   ```

8. Open the analysis notebook and run all cells.


## Author

**Bibiane Nsah**

- Data Engineer and Business Intelligence Professional
- M.S. Data Analytics – Data Engineering
- Certified AI Consultant
- Founder, RiseBeyond AI and Analytics LLC

Focused on reliable data, operational improvement,
responsible AI, and informed business decision-making.


