🚗 Used Car Price Prediction | Machine Learning Project
📌 Project Overview

This project aims to predict the market value of used cars using historical data, including vehicle specifications, condition, and pricing. The goal is to build a model that balances prediction accuracy, training time, and inference speed to support real-time price estimation.

🎯 Objectives

Predict car prices using machine learning models

Compare different algorithms (baseline vs advanced models)

Optimize model performance using RMSE

Evaluate trade-offs between accuracy, training time, and prediction speed

📊 Dataset

The dataset includes vehicle-related features such as:

VehicleType

RegistrationYear

Gearbox

Power

Model

Mileage

FuelType

Brand

NotRepaired

Target: Price (EUR)

⚙️ Data Preprocessing

Handled missing values

Removed irrelevant features

Encoded categorical variables (OHE / built-in encoders)

Scaled numerical features when necessary

🤖 Models Used

Linear Regression (baseline model)

Decision Tree Regressor

Random Forest Regressor

Gradient Boosting Models:

LightGBM

CatBoost

XGBoost

📈 Evaluation Metric

RMSE (Root Mean Squared Error)

🔍 Key Steps

Data cleaning and preprocessing

Model training and hyperparameter tuning

Model comparison

Performance evaluation (accuracy vs speed)

Selection of the best model

🚀 Results

Tree-based and boosting models outperformed linear regression

Gradient boosting models achieved the best accuracy

Random Forest provided a strong balance between performance and speed

Final model selected based on RMSE and computational efficiency

🧠 Key Learnings

Importance of baseline models for validation

Trade-offs between model complexity and performance

Handling categorical variables in different algorithms

Model selection based on real-world constraints

🛠️ Tools & Technologies

Python

Pandas

NumPy

Scikit-learn

LightGBM

CatBoost

XGBoost

Matplotlib

📌 Conclusion

This project demonstrates how machine learning can be applied to estimate vehicle prices accurately while considering performance constraints. It highlights the importance of model comparison and optimization in real-world applications.
