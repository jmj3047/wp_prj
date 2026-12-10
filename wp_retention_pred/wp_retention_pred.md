# [SuperPeople] Predicting FCBT Players Likely to Return for Early Access (EA)

> 🇰🇷 Korean version: [`korean` branch](https://github.com/jmj3047/wp_prj/blob/korean/wp_retention_pred/wp_retention_pred.md)

- **Stack:** BigQuery, PostgreSQL, Python
- **Role:** EDA, Data Extraction, Machine Learning Modeling
- **Period:** 2022/09/13 → 2022/09/27

## 👩‍🏫 Project Overview

🗓️ **Duration:** 2022.09

👨‍💻 **Team Size:** 2 members

📒 **Key Responsibilities**

- Exploratory Data Analysis (EDA)
- Feature selection and machine learning model benchmarking
- Business insights and conservative forecast delivery

🌱 **Skills & Tools**

`PostgreSQL` `BigQuery` `Python`

## 🖌️ Details

- **Exploratory Data Analysis (EDA)**
  - Conducted metric-by-metric EDA across target player segments (boxplots, descriptive statistics, distribution checks)
- **Feature & Model Selection**
  - Analyzed metric differences between active and inactive users across CBT and FCBT cohorts
  - Benchmarked K-Means, GMM, DBSCAN, Random Forest, Bagging, and XGBoost with a focus on Accuracy and F1-score
  - Tuned model hyperparameters using GridSearchCV
- **Key Findings & Next Steps**
  - Because the initial feature set was compact and non-returning users formed the majority class, recall remained lower even when overall accuracy was high
  - Further feature engineering and refinement are valuable for improving sensitivity
  - Class-imbalance techniques such as oversampling should be explored to strengthen recall

![](pic.png)
