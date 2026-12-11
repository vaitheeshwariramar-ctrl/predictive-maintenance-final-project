# predictive-maintenance-final-project
A Machine Learning-based Predictive Maintenance System that analyzes industrial sensor data to predict machine failures using classification algorithms such as Logistic Regression and Random Forest.

Project Overview

This project focuses on developing a Machine Learning-based Predictive Maintenance System to predict industrial machine failures before they occur.

It analyzes historical industrial sensor data, including air temperature, process temperature, rotational speed, torque, and tool wear, to identify early warning signs of machine failure.

The system uses classification algorithms to detect machine failures and helps industries reduce downtime, maintenance costs, and production losses.

Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Imbalanced-learn (SMOTE)
* SHAP
* Joblib
* Jupyter Notebook

Dataset

AI4I 2020 Predictive Maintenance Dataset (Kaggle).

* Total Records: 10,000
* Total Features: 14
* Target Variable: Machine Failure

Important Features

* Air Temperature
* Process Temperature
* Rotational Speed
* Torque
* Tool Wear
* Machine Type
* Machine Failure

Project Workflow

1. Data Collection and Understanding
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Train-Test Splitting
6. Feature Scaling
7. Handling Class Imbalance using SMOTE
8. Machine Learning Model Building
9. Model Evaluation
10. Model Explainability using SHAP
11. Model Saving using Joblib

Machine Learning Algorithms

* Logistic Regression
* Random Forest Classifier
* Decision Tree Classifier

Model Evaluation

The models are evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix
* ROC-AUC Score
* Precision-Recall Curve

The Random Forest model achieved approximately 99.91% mean accuracy and 97.34% mean recall during 5-fold cross-validation, as reported in the project.

Key Features

* Predicts potential machine failures.
* Identifies different types of machine failures.
* Handles imbalanced datasets using SMOTE.
* Uses SHAP to explain model predictions.
* Estimates simulated Remaining Useful Life (RUL).
* Provides maintenance recommendations based on predictions.
* Saves trained models for future use.

Future Improvements

* Develop a real-time machine monitoring system.
* Integrate IoT sensor data.
* Build a web-based prediction dashboard.
* Improve failure prediction using advanced ML algorithms.
* Integrate real-time maintenance alerts.

Conclusion

This project demonstrates how Machine Learning can be applied to industrial predictive maintenance. By identifying possible machine failures in advance, the system supports better maintenance planning, reduces unexpected downtime, and improves industrial operational efficiency.
