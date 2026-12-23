# Customer Churn Prediction

## Introduction
Customer Churn Prediction is a Machine Learning project used to identify customers who are likely to stop using telecom services.

## Objective
The main objective is to predict customer churn using customer details such as tenure, monthly charges, total charges, contract and internet service.

## Tools and Libraries
- Python
- NumPy
- Pandas
- Scikit-learn
- Logistic Regression

## Dataset Description
The project uses the Telco Customer Churn dataset containing customer information and service details.

The target variable is **Churn**, which contains Yes and No values.

## Data Preprocessing
- Loaded the dataset using Pandas.
- Selected the required features.
- Converted Total Charges into numeric format.
- Handled missing values using median.
- Applied One-Hot Encoding for categorical columns.

## Model Building
Logistic Regression is used to train the machine learning model. The dataset is divided into 80% training data and 20% testing data.

## Prediction
The trained model predicts whether a customer will leave the telecom company or continue using its services.

## Accuracy
**80.48%**

## Result
The model achieved 80.48% accuracy on the test dataset.

## Conclusion
This project demonstrates how Machine Learning can be used to predict customer churn. It helps telecom companies understand customer behaviour and improve their services.
