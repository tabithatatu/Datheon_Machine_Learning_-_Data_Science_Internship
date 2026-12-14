# Dathelion Machine Learning & Data Science Internship

A portfolio of end-to-end machine learning projects built during the **Dathelion Machine Learning & Data Science Internship**, progressing from supervised classification to regularized regression modeling.

---

## Completed Tasks

### 1. Supervised Classification Modeling — Iris Dataset
* **File:** `Task1_Iris_Supervised_Classification.ipynb`
* **Objective:** Multi-class species classification using standardized morphological features.
* **Models & Evaluation:** Benchmarked **Logistic Regression** vs. **Decision Tree Classifier** using Accuracy, Macro Precision/Recall/F1-Score, Confusion Matrix Heatmaps, and 2D Decision Boundaries.

### 2. Real Estate Housing Price Prediction — Ridge & Lasso Regression
* **File:** `Task2_California_Housing_Price_Prediction.ipynb`
* **Objective:** Continuous house price prediction with domain feature engineering and multicollinearity handling.
* **Models & Evaluation:** Built a `ColumnTransformer` preprocessing pipeline (`SimpleImputer`, `StandardScaler`, `OneHotEncoder`) and benchmarked **OLS**, **Ridge (L2)**, and **Lasso (L1)** tuned via 5-fold `GridSearchCV` using RMSE, MAE, $R^2$ Score, coefficient shrinkage analysis, and residual distribution plots.

---

## Tech Stack
* **Languages & Data:** Python, Pandas, NumPy
* **Machine Learning:** Scikit-Learn (`Pipeline`, `ColumnTransformer`, `GridSearchCV`)
* **Visualization:** Matplotlib, Seaborn
