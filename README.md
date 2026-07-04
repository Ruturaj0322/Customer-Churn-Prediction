# Customer Churn Prediction using Machine Learning

## Overview

This project predicts whether a customer is likely to churn using machine learning classification algorithms. It demonstrates an end-to-end machine learning workflow, including data preprocessing, exploratory data analysis (EDA), feature engineering, model training, hyperparameter tuning, evaluation, and deployment through a Streamlit web application.

---

## Features

- Data preprocessing and cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Feature Scaling using StandardScaler
- Training and comparison of multiple classification models
- Hyperparameter tuning using GridSearchCV (5-Fold Cross Validation)
- Model serialization using Joblib
- Interactive prediction interface built with Streamlit

---

## Dataset

The dataset contains customer information used to predict customer churn.

### Input Features

- Age
- Gender
- Tenure
- Monthly Charges

### Target Variable

- Churn (Yes / No)

---

## Machine Learning Models

The following classification algorithms were trained and evaluated:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Decision Tree Classifier
- Random Forest Classifier

Hyperparameter tuning was performed using **GridSearchCV** to obtain the best-performing model.

---

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Streamlit
- Joblib

---

## Project Workflow

1. Data Collection
2. Data Cleaning & Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Feature Scaling
6. Model Training
7. Hyperparameter Tuning using GridSearchCV
8. Model Evaluation
9. Model Saving using Joblib
10. Streamlit Web App Deployment

---

## Project Structure

```
Customer-Churn-Prediction/
│
├── app.py
├── Customer_Churn_Prediction.ipynb
├── customer_churn_data.csv
├── model.pkl
├── scaler.pkl
├── requirements.txt
├── README.md
└── .gitignore
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/<your-github-username>/Customer-Churn-Prediction.git
```

Move into the project directory

```bash
cd Customer-Churn-Prediction
```

Install the required libraries

```bash
pip install -r requirements.txt
```

Run the Streamlit application

```bash
streamlit run app.py
```

---

## Future Improvements

- Deploy the application on Streamlit Community Cloud.
- Improve model performance using advanced ensemble techniques.
- Add explainable AI (SHAP/LIME) for prediction interpretation.
- Include additional customer features to improve prediction accuracy.

---

## Author

**Ruturaj Yadav**

Aspiring Data Scientist | Machine Learning Enthusiast
