# Customer Churn Prediction & Retention Analysis

A learning project exploring customer churn using Python,
SQL, machine learning and Power BI.

## Overview

Customer churn occurs when customers stop using a company's
services. This project explores customer characteristics and
service usage to understand churn patterns and predict which
customers may leave.

## Objectives

- Clean and prepare customer data for analysis.
- Explore churn across customer groups.
- Use SQL to answer business questions.
- Compare classification models for churn prediction.
- Present customer retention insights through Power BI.

## Dataset

The original project uses the IBM Telco Customer Churn dataset,
containing 7,043 customer records and information about:

- Customer demographics
- Account tenure
- Service subscriptions
- Contract type and payment method
- Monthly and total charges
- Churn status

## Tools and Libraries

| Tool / Library | Purpose |
|---|---|
| Python | Data analysis and machine learning |
| pandas | Data cleaning and transformation |
| NumPy | Numerical operations |
| Matplotlib and Seaborn | Data visualisation |
| scikit-learn | Model training and evaluation |
| MySQL | SQL analysis |
| Power BI | Interactive reporting |
| Jupyter Notebook | Documented analysis workflow |

## Workflow

1. Load and inspect the dataset.
2. Check missing values, duplicates and data types.
3. Clean and prepare the data.
4. Explore churn patterns through charts and SQL queries.
5. Prepare features for machine learning.
6. Split data into training and test sets.
7. Train and compare classification models.
8. Evaluate predictions and interpret limitations.
9. Present findings in a Power BI dashboard.

## Machine Learning Models

The original project compares:

- Logistic Regression
- Decision Tree
- Random Forest

## Evaluation Metrics

- Accuracy: overall proportion of correct predictions.
- Precision: how many predicted churners actually churned.
- Recall: how many actual churners were identified.
- F1 score: balance between precision and recall.
- ROC-AUC: ability to distinguish churners from non-churners
  across classification thresholds.

## Questions Explored

- How does churn differ by contract type?
- Is customer tenure associated with churn?
- How do monthly charges vary between customer groups?
- Which payment methods are associated with higher churn?
- Which customers might benefit from retention initiatives?

These relationships show associations and do not establish
that a particular factor causes churn.

## Repository Structure

- data/ — datasets used in the project
- notebooks/ — Python analysis and modelling notebooks
- sql/ — SQL analysis queries
- dashboard/ — Power BI report
- images/ — dashboard screenshots
- requirements.txt — Python dependencies

## Getting Started

1. Download or clone this repository.
2. Create and activate a Python virtual environment.
3. Install dependencies:

   pip install -r requirements.txt

4. Open notebooks/01_data_cleaning_eda.ipynb in Jupyter.
5. Update dataset paths and database settings as required.
6. Run the notebook cells in order.
7. Run the SQL scripts against your configured MySQL database.
8. Open dashboard/churn_dashboard.pbix in Power BI Desktop
   and update its data source paths if needed.

## Learning Status and Contributions

This repository is an adaptation of an existing open-source
project for learning and practice.

Independent reproduction of the results is not yet documented.
Any additional queries, model experiments, dashboard changes
and findings will be recorded here after completion.

## Attribution

Original project: Customer Churn Prediction & Retention Analytics
Author: S-Thirumalesh

Original repository:
https://github.com/S-Thirumalesh/customer-churn-prediction

Credit for the original implementation remains with its author.

## License

Refer to the included LICENSE file for the original MIT license.
Preserve the original copyright and permission notices.

## Maintainer

Pavan Kumar Doupati

- GitHub: https://github.com/PavanKumarDoupati
- LinkedIn: https://www.linkedin.com/in/doupatipavankumar
