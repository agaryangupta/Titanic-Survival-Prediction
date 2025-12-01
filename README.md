# Titanic Survival Prediction Using Machine Learning

This project focuses on predicting the survival of passengers aboard the Titanic using machine learning techniques. It includes data preprocessing, exploratory analysis, model building, evaluation, and generating final predictions.

## Project Overview
This project demonstrates a complete machine learning workflow on the classic Titanic dataset:
- Loading and understanding the data
- Cleaning and preprocessing
- Exploratory data analysis (EDA)
- Building multiple models
- Selecting the best-performing model
- Making predictions on the test dataset

## Libraries Used
The following Python libraries are used:
- pandas
- numpy
- seaborn
- matplotlib.pyplot
- scikit-learn
- LightGBM
- XGBoost

## Data Loading
The data is loaded from CSV files using pandas.  
It includes key features such as:
- Passenger Class
- Age
- SibSp (siblings/spouses)
- Parch (parents/children)
- Fare

These attributes help predict survival chances.

## Exploratory Data Analysis (EDA)
EDA includes:
- Understanding distributions of numerical features like Age, SibSp, Parch, and Fare
- Observing correlations
- Identifying outliers
- Detecting missing values

This step reveals patterns related to passenger survival.

## Data Cleaning and Feature Engineering
Key steps:
- Handling missing values using imputation
- Dropping irrelevant columns:
  - PassengerId
  - Cabin
  - Name
  - Ticket
- Encoding categorical variables
- Creating or modifying features to improve accuracy

## Model Training and Evaluation
Models tested:
- Decision Tree
- Random Forest
- Extra Trees
- Logistic Regression
- LightGBM
- XGBoost

The best model achieved:
**73.8% accuracy**

## Test Set Prediction
The selected model was used to:
- Predict survival outcomes on the test dataset
- Generate a submission file with PassengerId and Survived columns

## Conclusion
With an accuracy of 73.8%, the model successfully predicts survival outcomes on the Titanic dataset.  
The project demonstrates:
- Importance of data cleaning
- Power of EDA
- Impact of different machine learning models
