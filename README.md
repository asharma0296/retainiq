# RetainIQ

### Customer Retention & Revenue Intelligence
**Predict. Retain. Grow.**

RetainIQ is an in-development Python and Streamlit application designed to help subscription-based businesses understand customer attrition, assess recurring revenue exposure, and explore data-driven retention strategies.

> **Project status:** In development. The planned capabilities below are not yet a deployed or validated product.

## Business problem

Customer churn can erode predictable subscription revenue and make renewal planning difficult. Revenue operations and strategy teams need ways to understand potential churn drivers, quantify revenue at risk, and evaluate retention interventions before committing resources.

RetainIQ aims to turn customer-level data into interpretable forecasts and practical, scenario-based decisions.

## Planned MVP capabilities

- **Executive overview:** Customer counts, annual recurring revenue (ARR), historical churn and retention metrics.
- **Churn intelligence:** Customer-level churn risk estimates and interpretable risk drivers.
- **Revenue scenarios:** Baseline and adjusted retention assumptions with transparent financial projections.
- **Retention prioritization:** Segment accounts by risk and potential revenue impact.
- **Interactive exploration:** Streamlit dashboards and filters for strategy and operations stakeholders.

## Technical stack

| Layer | Planned tools |
| --- | --- |
| Data generation and processing | Python, Pandas, NumPy |
| Predictive modeling | Scikit-learn |
| Data analysis | SQL / SQLite |
| Visualization | Plotly |
| Web application | Streamlit |
| Version control and hosting | GitHub, Streamlit Community Cloud |

## Data and methodology

The initial MVP will use a **synthetic, reproducibly generated SaaS customer dataset**. It will contain customer characteristics, subscription information, engagement signals, support activity, renewal indicators, and a simulated churn outcome.

Synthetic data is used for portfolio demonstration only. Any model evaluation will measure performance against this simulated process, **not** real-world churn prediction quality.

Planned methodological safeguards include:

- Separate training and test sets.
- Avoiding post-outcome information and target leakage.
- Comparing model performance with a simple baseline.
- Distinguishing historical churn, predicted churn risk, and scenario assumptions.
- Describing revenue estimates as modeled scenarios rather than guaranteed savings.

## MVP roadmap

- [x] Create GitHub repository
- [x] Document project vision and planned architecture
- [ ] Generate and validate synthetic SaaS customer data
- [ ] Explore customer segments and churn patterns
- [ ] Train and evaluate a churn classification model
- [ ] Implement ARR exposure and retention scenario calculations
- [ ] Build and test a Streamlit interface
- [ ] Deploy a public demo and add screenshots

## Intended audience

Strategy & Operations, Revenue Operations, Customer Success, Product Analytics, and Business Intelligence teams.

## Running the app

Local installation and launch instructions will be added once the first functional app version is committed.

## Limitations

RetainIQ is a demonstration project. Its synthetic data, modeling assumptions, and recommendations should not be used as empirical evidence of performance at any real company.

## Author

[Ankur Sharma — GitHub](https://github.com/asharma0296)

---
*RetainIQ is an independent portfolio project and is not affiliated with Salesforce or any other company.*
