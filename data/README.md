
# Dataset Documentation

## Dataset Source

- Dataset: Digital Marketing Performance Dataset
- Publisher: alinaboulsi
- Platform: Kaggle
- Dataset Type: Synthetic, benchmark-based marketing data
- Observations: 30,000
- Original Variables: 35
- Period: 2023–2025

Original source:

https://www.kaggle.com/datasets/alinaboulsi/digital-marketing-performance-dataset

The identified source matches the dataset schema and filename used in the academic capstone project. Full record-level equivalence remains unverified.

## Data Access

The original dataset is not included in this repository pending confirmation of redistribution permissions.

Download the dataset from Kaggle and place it in this directory using either of the following filenames:

- digital_marketing_dataset_30k.xlsx
- digital_marketing_dataset_30k.csv

The Jupyter Notebook supports both formats.

## Data Dictionary

| Variable | Description |
|---|---|
| date | Campaign observation date |
| year | Calendar year |
| month | Numerical month |
| month_name | Month abbreviation |
| week | Calendar week number |
| day_of_week | Day of the week |
| post_hour | Advertisement posting hour |
| season | Seasonal category |
| is_holiday | Binary holiday indicator |
| is_holiday (text) | Text-based holiday indicator |
| is_weekend | Binary weekend indicator |
| is_weekend (text) | Text-based weekend indicator |
| country | Target geographic market |
| market_tier | Market classification |
| account | Advertising account name |
| account_type | Advertising account category |
| platform | Digital advertising platform |
| placement | Advertisement placement |
| funnel_stage | Marketing funnel stage |
| objective | Campaign objective |
| theme | Campaign theme |
| campaign_id | Campaign identifier |
| campaign_name | Campaign name |
| ad_group_id | Advertisement group identifier |
| ad_group_name | Advertisement group name |
| ad_id | Advertisement identifier |
| ad_name | Advertisement name |
| spend | Advertising expenditure |
| impressions | Number of advertisement displays |
| reach | Audience reach |
| frequency | Average advertisement exposure frequency |
| clicks | Number of advertisement clicks |
| conversions | Number of recorded conversions |
| revenue | Revenue attributed to advertising |
| video_views | Number of video views |

## Engineered Features

The notebook calculates additional marketing performance indicators.

| Feature | Description | Formula |
|---|---|---|
| ctr_calc | Click-Through Rate | Clicks / Impressions |
| cpc_calc | Cost Per Click | Spend / Clicks |
| cvr_calc | Conversion Rate | Conversions / Clicks |
| cpa_calc | Cost Per Acquisition | Spend / Conversions |
| roas_calc | Return on Ad Spend | Revenue / Spend |

The notebook uses zero-value placeholders when denominators are zero. Campaigns without conversions are excluded from CPA-specific statistical analysis.

## Data Governance and Limitations

- The dataset is synthetic and intended for educational and analytical purposes.
- Findings should not be interpreted as actual commercial campaign outcomes.
- Predictive relationships do not establish causality.
- Budget optimization scenarios represent hypothetical outcomes.
- Redistribution permissions have not yet been independently confirmed.

## Acknowledgment

Credit for the original dataset belongs to its publisher, alinaboulsi.
