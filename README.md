# Loan-status-prediction
ML-based loan approval prediction system using applicant financial and personal data.

## - Project Overview
- This project builds a machine learning model to predict whether a loan will be approved or not
- The system uses applicant details to make predictions

## - Dataset
- File Name - train_.csv
- The dataset contains the following features
- Gender
- Married
- Dependents
- Education
- Self_Employed
- ApplicantIncome
- CoapplicantIncome
- LoanAmount
- Loan_Amount_Term
- Credit_History
- Property_Area
- Loan_Status (Target)

## - Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn

## - Data Preprocessing
- Missing values handled using
- Mode for categorical data
- Median for numerical data
- Dropped column
- Loan_ID
- Converted categorical values into numerical using Label Encoding

## - Model Building
- Algorithm used
- Logistic Regression
- Data split
- 80 percent training data
- 20 percent testing data
- Feature scaling using StandardScaler

## - Model Evaluation
- Accuracy score is used to evaluate performance
- Predictions are compared with actual values

## - Prediction System
- A prediction function is created
- Input data is converted into array
- Data is scaled using trained scaler
- Prediction is made using trained model

## - Input Format
- Gender
- Married
- Dependents
- Education
- Self_Employed
- ApplicantIncome
- CoapplicantIncome
- LoanAmount
- Loan_Amount_Term
- Credit_History
- Property_Area

## - Output
- Loan Approved
- Loan Not Approved

## - How to Run
- Install required libraries
- pip install pandas numpy scikit-learn
- Run the Python file or Jupyter Notebook
- Provide input to prediction function

## - Future Improvements
- Add advanced models like Random Forest and SVM
- Improve accuracy with feature engineering
- Build web app using Streamlit
- Add visualizations

