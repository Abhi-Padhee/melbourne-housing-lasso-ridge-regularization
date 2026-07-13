# 🏠 Melbourne Housing Price Prediction using L1 & L2 Regularization

This project demonstrates how to build a machine learning regression model for predicting house prices using the Melbourne Housing Dataset. It covers data preprocessing, missing value handling, categorical feature encoding using Scikit-learn Pipelines, and the implementation of Linear Regression, Lasso (L1), and Ridge (L2) Regularization.

---

## 📌 Project Objectives

- Handle missing values efficiently.
- Encode categorical features using OneHotEncoder.
- Build preprocessing pipelines using ColumnTransformer.
- Train and evaluate:
  - Linear Regression
  - Lasso Regression (L1 Regularization)
  - Ridge Regression (L2 Regularization)
- Compare the performance of different regression models.

---

## 📂 Dataset

**Dataset:** Melbourne Housing Dataset

Features include:

- Suburb
- Rooms
- Type
- Method
- SellerG
- Regionname
- Propertycount
- Distance
- CouncilArea
- Bedroom2
- Bathroom
- Car
- Landsize
- BuildingArea
- Price (Target)

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

---

## 📚 Workflow

1. Load the dataset
2. Explore missing values
3. Handle missing values
4. Separate numerical and categorical features
5. Build preprocessing pipeline using:
   - ColumnTransformer
   - OneHotEncoder
6. Split dataset into training and testing sets
7. Train:
   - Linear Regression
   - Lasso Regression
   - Ridge Regression
8. Evaluate model performance using R² Score

---

## 📈 Models Used

- Linear Regression
- Lasso Regression (L1)
- Ridge Regression (L2)

---

## 📁 Project Structure

```
16_lasso_Ridge_Regularization/
│
├── Melbourne_housing_FULL.csv
├── lasso_ridge_regularization.ipynb
├── README.md
├── .gitignore
└── img/
```

---

## 📖 Key Concepts Covered

- Missing Value Imputation
- Feature Engineering
- One-Hot Encoding
- ColumnTransformer
- Scikit-learn Pipeline
- Linear Regression
- L1 Regularization (Lasso)
- L2 Regularization (Ridge)
- Model Evaluation

---

