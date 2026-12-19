# Digital Marketing Performance Analytics

### How Effective Is Your Marketing Plan?

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Scikit--learn-orange)
![XGBoost](https://img.shields.io/badge/XGBoost-Predictive%20Analytics-green)
![SHAP](https://img.shields.io/badge/SHAP-Explainable%20AI-purple)
![Status](https://img.shields.io/badge/Status-Academic%20Project-blue)

## Project Overview

This graduate capstone project evaluates the effectiveness of digital marketing campaigns through an integrated framework of descriptive, diagnostic, predictive, and prescriptive analytics.

The project investigates how advertising platforms, geographic markets, marketing funnel stages, campaign objectives, and seasonal periods are associated with marketing performance.

Statistical hypothesis testing, machine learning, model explainability, and scenario-based analysis are combined to support evidence-based advertising budget allocation and strategic business decision-making.

## Academic Information

| Item | Details |
|---|---|
| Program | Master of Data Analytics |
| Institution | University of Niagara Falls Canada |
| Course | DAMO 699 – Capstone Project |
| Supervisor | Professor Mohamad Fawaz |
| Project Type | Team-Based Graduate Capstone |
| Team Members | Tayo Noah Abe and Pablo Cruz |
| Completion | September 2026 |

## Business Problem

Organizations operating across multiple digital advertising platforms face challenges in allocating limited marketing budgets effectively.

Historical campaign performance alone may not adequately explain differences in conversion efficiency, customer acquisition costs, and financial returns.

This project addresses the following business questions:

- Which advertising platforms achieve higher conversion rates?
- Is geographic localization significantly associated with ROAS?
- How does marketing funnel stage relate to customer acquisition costs?
- How does seasonality influence advertising performance?
- Can predictive analytics support more informed budget allocation?

## Project Objectives

- Evaluate digital marketing campaign performance.
- Develop and interpret key marketing performance indicators.
- Test statistical relationships between campaign characteristics and performance.
- Compare machine learning models for ROAS prediction.
- Apply SHAP to explain predictive model outputs.
- Evaluate fixed-budget reallocation scenarios.
- Translate analytical findings into actionable business recommendations.

## Dataset Overview

| Attribute | Details |
|---|---|
| Observations | 30,000 |
| Original Variables | 35 |
| Period | 2023–2025 |
| Advertising Platforms | 6 |
| Target Countries | 12 |
| Dataset Type | Synthetic marketing campaign data |

### Dataset Source

Digital Marketing Performance Dataset — alinaboulsi, Kaggle.

https://www.kaggle.com/datasets/alinaboulsi/digital-marketing-performance-dataset

The dataset contains synthetic, benchmark-based digital marketing campaign observations designed for analytical and educational purposes.

The identified source matches the uploaded dataset's filename and schema. Full record-level equivalence has not yet been independently verified.

The original dataset is not redistributed in this repository pending confirmation of its license.

## Key Performance Indicators

| KPI | Calculation |
|---|---|
| Click-Through Rate (CTR) | Clicks / Impressions |
| Cost Per Click (CPC) | Spend / Clicks |
| Conversion Rate (CVR) | Conversions / Clicks |
| Cost Per Acquisition (CPA) | Spend / Conversions |
| Return on Ad Spend (ROAS) | Revenue / Spend |

Campaigns with zero conversions are excluded from CPA-specific analyses because CPA is undefined in these cases.

## Analytical Framework

### 1. Descriptive Analytics

- Data quality assessment
- Exploratory data analysis
- Missing value and duplicate detection
- Marketing KPI development
- Campaign performance visualization
- Platform, geographic, funnel-stage and seasonal analysis

### 2. Diagnostic Analytics

Statistical techniques used include:

- One-Way Analysis of Variance (ANOVA)
- Tukey Honestly Significant Difference (HSD)
- Multiple Linear Regression
- Type II ANOVA
- Statistical hypothesis testing

A significance level of 0.05 was adopted.

### 3. Predictive Analytics

Approximately 69.38% of campaign observations generated zero revenue.

To address this zero-heavy distribution, the project implemented a two-stage predictive framework.

**Stage 1: Revenue Classification**

Classify campaigns according to whether they generate positive or zero revenue.

**Stage 2: Conditional ROAS Regression**

Estimate ROAS magnitude for positive-revenue campaigns.

Regression models evaluated include:

- Multiple Linear Regression
- Random Forest
- XGBoost

Additional techniques include:

- One-hot encoding
- Chronological train-test splitting
- Shuffled five-fold cross-validation
- GridSearchCV hyperparameter optimization
- Model performance evaluation

### 4. Explainable Artificial Intelligence

SHAP (SHapley Additive exPlanations) was applied to investigate the contribution of campaign characteristics to predicted ROAS.

The analysis supports model interpretability without treating predictive feature importance as evidence of causality.

### 5. Prescriptive Analytics

A fixed-budget scenario analysis was developed to evaluate the potential impact of reallocating advertising expenditure between campaign segments.

The simulation maintains a fixed overall advertising budget while examining alternative spending allocations.

These scenarios represent hypothetical decision-support outcomes rather than guaranteed financial returns.

## Statistical Findings

| Research Question | Result |
|---|---|
| Advertising platform and conversion rate | Statistically significant |
| Target country and ROAS after controlling for other campaign characteristics | Not statistically significant |
| Marketing funnel stage and CPA | Statistically significant |
| Seasonality and ROAS | Statistically significant |

### Key Business Insights

- Google Search recorded the highest average conversion rate in the observed dataset.
- Geographic targeting alone was not a statistically significant independent predictor of ROAS in the adjusted analysis.
- Conversion-stage campaigns recorded lower average acquisition costs than awareness-stage campaigns.
- Fall recorded the highest average ROAS, while summer recorded the lowest.

These findings represent statistical associations within the dataset and should not be interpreted as causal relationships.

## Model Evaluation

### Revenue Classification

| Metric | Reported Result |
|---|---|
| Accuracy | Approximately 98% |
| ROC-AUC | 0.9975 |

### Conditional ROAS Regression — Updated Model Performance

Five regression configurations were evaluated using positive-revenue campaign observations, with 6,183 training records from 2023–2024 and 3,002 testing records from 2025.

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression (Baseline) | 2.2493 | 4.5697 | 0.4778 |
| Random Forest | 1.7499 | 4.1161 | 0.5763 |
| XGBoost | 1.7476 | 4.1098 | 0.5776 |
| Tuned Random Forest | 1.7381 | 4.0948 | 0.5807 |
| **Tuned XGBoost** | **1.7304** | **4.0746** | **0.5848** |

The tuned XGBoost model achieved the strongest observed regression performance in the enhanced portfolio notebook.

Compared with the Linear Regression baseline, tuned XGBoost achieved:

- 23.07% reduction in Mean Absolute Error.
- 10.83% reduction in Root Mean Square Error.
- An improvement in R² from 0.4778 to 0.5848.

The original academic report selected Random Forest as its preferred regression model. The updated portfolio notebook extends the original analysis through additional model comparison and tuned XGBoost explainability.

These results represent conditional regression performance on observed positive-revenue campaigns, rather than end-to-end prediction across all campaigns.

### Validation Strategy

| Dataset | Period | Observations |
|---|---|---:|
| Training | 2023–2024 | 20,086 |
| Holdout Testing | 2025 | 9,914 |

The chronological holdout strategy was designed to evaluate model generalization to a later campaign period. Both stages use 26 one-hot encoded predictors derived from platform, country, funnel stage, objective, and season. Revenue and other observed outcome variables are excluded from the predictor matrix. Hyperparameter tuning uses shuffled five-fold cross-validation within the training period. The 2025 holdout was also used to compare model configurations, so the best observed score is not an independent final estimate after model selection.

### Reproducibility Note

The saved notebook contains regression results that differ from those presented in the submitted academic report.

The enhanced notebook was rerun locally by the author. The updated results above are distinct from the original academic report; independent replication and full reconciliation of historical differences remain outstanding.


## Analytical Visualizations

The following visualizations include original capstone notebook outputs and subsequent portfolio enhancements.

### 1. Conversion Rate by Advertising Platform

Comparison of conversion efficiency across six digital advertising platforms.

![Conversion Rate by Platform](visualizations/conversion-rate-by-platform.png)

### 2. Return on Ad Spend by Country

Exploratory comparison of advertising returns across geographic markets.

![ROAS by Country](visualizations/roas-by-country.png)

### 3. Customer Acquisition Cost by Funnel Stage

Evaluation of acquisition cost differences across awareness, consideration, and conversion stages.

![CPA by Funnel Stage](visualizations/cpa-by-funnel-stage.png)

### 4. Seasonal Marketing Performance

Analysis of ROAS distributions across seasonal periods to support marketing planning.

![ROAS by Season](visualizations/roas-distribution-by-season.png)

## Machine Learning and Predictive Analytics

### 5. Revenue Classification Performance

Confusion matrix evaluating the classification of positive-revenue and zero-revenue campaigns.

![Classification Confusion Matrix](visualizations/revenue-classification-confusion-matrix.png)

### 6. Regression Model Performance

<details>
<summary>View Linear Regression results</summary>

![Linear Regression](visualizations/linear-regression-actual-vs-predicted.png)

</details>

<details>
<summary>View Random Forest results</summary>

![Random Forest](visualizations/random-forest-actual-vs-predicted.png)

</details>

<details>
<summary>View XGBoost results</summary>

![XGBoost](visualizations/xgboost-actual-vs-predicted.png)

</details>

### 7. Machine Learning Model Comparison

Comparison of regression model performance based on saved notebook outputs.

![Model Comparison](visualizations/model-comparison-table.png)

**Note:** The updated numerical comparison in Model Evaluation reflects the latest locally rerun notebook. The saved comparison image is retained from the earlier analysis and may differ from the updated table.

## Explainable Artificial Intelligence (SHAP)


### 8. SHAP Feature Importance — Original Random Forest

Identification of influential features contributing to predicted ROAS.

![SHAP Feature Importance](visualizations/shap-feature-importance.png)

### 9. SHAP Summary Plot — Original Random Forest

Visualization of feature contributions and their relationship with model predictions.

![SHAP Summary](visualizations/shap-summary.png)

SHAP values explain model predictions and should not be interpreted as evidence of causal relationships.


### Enhanced Model Explainability — Tuned XGBoost

To extend the original Random Forest explainability analysis, SHAP TreeExplainer was applied to the tuned XGBoost model using the 2025 positive-revenue test dataset.

#### SHAP Feature Importance

![Tuned XGBoost SHAP Feature Importance](visualizations/shap-xgboost-feature-importance.png)

#### SHAP Summary Plot

![Tuned XGBoost SHAP Summary](visualizations/shap-xgboost-summary.png)

#### Key Findings

- Google Search remained the strongest contributor to predicted ROAS across both tree-based models.
- Lead-generation objectives were generally associated with lower predicted ROAS.
- Seasonal characteristics, particularly Summer and Spring, contributed to lower predictions.
- Advertising platform and campaign objective demonstrated greater predictive importance than the displayed geographic features.
- The consistency of major findings across Random Forest and XGBoost supports the interpretation of important predictive patterns within the dataset.

SHAP values explain model predictions and should not be interpreted as evidence of causal relationships.


## Prescriptive Analytics — Budget Reallocation Simulation

A retrospective simulation using 2025 campaign observations reallocates 15% of spending from non-Google Search campaigns with Leads objectives or Summer seasonality toward Google Search campaigns with Sales objectives.

| Metric | Result |
|---|---:|
| Total Advertising Budget | $4,207,208.68 |
| Baseline Revenue | $4,541,159.41 |
| Baseline ROAS | 1.0794x |
| Reallocated Budget | $153,241.15 |
| Simulated Revenue | $7,173,697.32 |
| Simulated Net Revenue Uplift | $2,632,537.91 |
| Simulated ROAS | 1.7051x |
| Relative ROAS Improvement | 57.97% |

The reallocation represents approximately 3.64% of total advertising expenditure. The overall budget remains unchanged.

The simulation uses observed historical segment-level ROAS, not machine learning forecasts. The same 2025 observations inform segment selection and return estimates; therefore, this is a retrospective scenario, not an independent forecast. It assumes constant marginal returns and does not establish causal effects or guarantee financial gains.

## Business Recommendations

- Evaluate advertising platforms using multiple performance indicators rather than conversion rate alone.
- Establish funnel-stage-specific acquisition cost benchmarks.
- Incorporate seasonal performance patterns into marketing budget planning.
- Avoid allocating advertising expenditure solely on geographic ROAS averages.
- Use predictive analytics and explainability to complement managerial judgment.
- Validate proposed budget reallocations through controlled business experiments before implementation.

## Technologies and Tools

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Statistical Analysis | SciPy, Statsmodels |
| Machine Learning | Scikit-learn, Random Forest, XGBoost |
| Explainable AI | SHAP |
| Visualization | Matplotlib, Seaborn |
| Development | Jupyter Notebook |
| Version Control | Git, GitHub |

## Individual Contributions — Tayo Noah Abe

My contributions focused on connecting analytical methods with business objectives and strategic marketing decisions.

- Contributed to defining the business problem and analytical objectives.
- Developed research questions and statistical hypotheses collaboratively.
- Interpreted marketing KPIs, including CTR, CPC, CVR, CPA, and ROAS.
- Contributed to the interpretation of statistical and predictive findings.
- Connected analytical results with marketing performance and budget-allocation decisions.
- Supported project integration, technical documentation, poster development, and final presentation.
- Collaborated with my teammate to communicate evidence-based business recommendations.

My teammate, Pablo Cruz, led several statistical and machine learning implementation components. The analytical models and overall project results represent collaborative team achievements.

## Business Value

This project demonstrates how an integrated analytics framework can support:

- Marketing campaign performance evaluation
- Advertising expenditure planning
- Customer acquisition analysis
- Predictive decision support
- Marketing performance reporting
- Explainable machine learning
- Evidence-based business strategy

## Methodological Limitations and Future Improvements

- The synthetic dataset may not fully represent real-world advertising environments.
- Shuffled five-fold cross-validation was used for hyperparameter tuning despite the chronological holdout split.
- One-hot encoding was performed before the temporal split.
- Conditional regression was evaluated on observed positive-revenue campaigns rather than the complete two-stage prediction pipeline.
- SHAP feature contributions do not establish causality.
- Budget simulations assume constant segment-level returns and do not explicitly account for market saturation or diminishing returns.
- Future improvements include training-only preprocessing, time-aware cross-validation, end-to-end pipeline evaluation, and validation using real-world advertising data.

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/abetayonoah/digital-marketing-performance-analytics.git
cd digital-marketing-performance-analytics
```

### 2. Create a Virtual Environment

```bash
python3 -m venv .venv
```

Activate on macOS or Linux:

```bash
source .venv/bin/activate
```

Activate on Windows:

```bash
.venv\Scripts\activate
```
### macOS System Dependency

XGBoost may require the OpenMP runtime on macOS.

If you encounter an error related to `libomp.dylib`,
install OpenMP using Homebrew:

    brew install libomp

Restart the notebook kernel after installation.

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Obtain the Dataset

Download the original dataset from Kaggle:

https://www.kaggle.com/datasets/alinaboulsi/digital-marketing-performance-dataset

Place the downloaded dataset in the data directory as either:

- data/digital_marketing_dataset_30k.xlsx
- data/digital_marketing_dataset_30k.csv

See the [Dataset Documentation](data/README.md) for additional information and the complete data dictionary.

### 5. Launch Jupyter Notebook

```bash
jupyter notebook Capstone_Project.ipynb
```

Run the notebook cells sequentially.

## Repository Structure

```text
digital-marketing-performance-analytics/
├── data/
│   └── README.md
├── visualizations/
├── Capstone_Project.ipynb
├── requirements.txt
├── Capstone-Final-Report.pdf
├── Capstone-Portfolio-Poster.png
├── Capstone-Portfolio-Poster.pdf
├── .gitignore
└── README.md
```

## Reproducibility Status

The notebook has been adapted to support local Excel and CSV datasets while preserving historical analytical outputs.

The author reports successful end-to-end execution in VS Code on macOS after resolving Python dependencies and the XGBoost OpenMP runtime requirement. Independent replication in a clean environment and full reconciliation with the original academic report remain pending.

The original dataset is not redistributed in this repository.

Access to the repository is currently restricted while portfolio preparation is underway.


## Academic Report

The complete academic capstone report provides detailed documentation of the research methodology, statistical analysis, predictive models, business recommendations, and budget reallocation scenarios.

[View Full Capstone Report (PDF)](Capstone-Final-Report.pdf)

Student identification numbers have been removed for privacy. The original academic findings have been preserved.


## Capstone Research Poster

The redesigned portfolio poster summarizes the research objectives,
statistical findings, predictive analytics, SHAP explainability,
budget reallocation scenarios, and strategic business recommendations.

![Capstone Research Poster](Capstone-Portfolio-Poster.png)

[View High-Resolution Research Poster (PDF)](Capstone-Portfolio-Poster.pdf)

The poster is a portfolio adaptation of the original academic
presentation. It distinguishes submitted report results from saved
notebook outputs and identifies simulated financial outcomes.



## Acknowledgments

University of Niagara Falls Canada

Professor Mohamad Fawaz

Pablo Cruz — Capstone Project Teammate

alinaboulsi — Original Dataset Publisher

## Author

**Tayo Noah Abe**

Master of Data Analytics

Data Analytics | Business Intelligence | Marketing Analytics | Predictive Analytics

- LinkedIn: https://www.linkedin.com/in/abetayonoah
- GitHub: https://github.com/abetayonoah
- Medium: https://medium.com/@tayoabe969
