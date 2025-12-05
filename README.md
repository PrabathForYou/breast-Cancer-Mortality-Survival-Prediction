# 01_data_preparation_and_eda.ipynb

## Data Understanding and Preprocessing for Breast Cancer Prediction

This notebook is dedicated to the foundational phase of the project: **data understanding and preparation** for the Breast Cancer prediction project.

### Key Contents:

* **Exploratory Data Analysis (EDA):** Initial statistical summaries and visual analysis to understand data distribution, feature relationships, and identify data quality issues.
* **Data Cleaning:** Handling inconsistencies, correcting data types, and dealing with outliers.
* **Missing Value Imputation:** Strategically addressing and imputing missing values to prepare the dataset for modeling.
* **Feature Engineering:** Creating new predictive features and transforming existing ones (e.g., encoding categorical features, scaling numerical features).

The primary output of this notebook is the final, ready-to-use dataset, which is split and saved for subsequent use in both the **Classification** (predicting mortality status) and **Regression** (predicting survival months) modeling tasks.

# 02_classification_modeling_and_tuning.ipynb

## Classification Modeling & Hyperparameter Optimization

This notebook addresses the **Classification** task of the project: predicting **breast cancer mortality status** (Survive/Deceased).

### Key Contents:

* **Model Implementation:** Training and evaluation of various base classification algorithms (e.g., Logistic Regression, K-Nearest Neighbors, Support Vector Machines, Decision Trees).
* **Performance Metrics:** Detailed evaluation using appropriate classification metrics (Accuracy, Precision, Recall, F1-Score, ROC AUC).
* **Hyperparameter Tuning:** A core component detailing the systematic use of **GridSearchCV** or **RandomizedSearchCV** for robust hyperparameter optimization of the best-performing models.
* **Final Model Selection:** Identifying and saving the optimal, tuned classifier for the mortality prediction task.

# 03_regression_ensemble_modeling.ipynb

## Decision Tree Regression and Ensemble Learning

This notebook focuses on two distinct advanced modeling tasks, fulfilling both the Regression and Ensemble requirements.

### Key Contents:

#### 1. Regression Task: Predicting Survival

* Implementation and evaluation of **Decision Tree Regression** models to estimate the patient's **survival period in months**.
* Comparative analysis of fully-grown versus pruned Decision Trees to manage overfitting and improve generalization.
* Evaluation using regression-specific metrics (e.g., Mean Squared Error, R-squared).

#### 2. Ensemble Classification Learner

* Construction and evaluation of a robust **Ensemble Classification Learner** (e.g., a Voting Classifier, Bagging, or Boosting method) for the breast cancer mortality prediction task.
* Comparison of the Ensemble Learner's performance metrics against the individual base classifiers developed in the previous notebook (`02_classification_modeling_and_tuning.ipynb`).