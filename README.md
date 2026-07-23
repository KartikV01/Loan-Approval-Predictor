# Loan Approval Predictor

## Overview
This project is a Machine Learning application developed as part of the CodeTech Internship. The model predicts whether a loan application will be approved or rejected based on applicant details using a Random Forest Classifier.

## Features
- Load and analyze the loan dataset
- Perform data preprocessing
- Handle missing values
- Encode categorical features
- Remove unnecessary columns
- Split data into training and testing sets
- Train a Random Forest Classifier
- Evaluate model performance
- Display accuracy score
- Display confusion matrix
- Generate classification report
- Predict loan approval for a sample applicant
- Save the trained model using Pickle

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Pickle

## Dataset
Dataset File: `train_u6lujuX_CVtuZ9i.csv`

The dataset contains applicant information such as gender, marital status, education, income, loan amount, credit history, and loan status.

## Machine Learning Algorithm
- Random Forest Classifier

## How to Run
1. Open `Loan_Approval_Predictor.ipynb` in Google Colab.
2. Upload `train_u6lujuX_CVtuZ9i.csv`.
3. Run all notebook cells.
4. View the model accuracy, confusion matrix, classification report, and prediction output.

## Project Structure

```
Loan_Approval_Predictor/
│── Loan_Approval_Predictor.ipynb
│── train_u6lujuX_CVtuZ9i.csv
│── loan_approval_model.pkl
│── README.md
└── screenshots/
```

## Results
The Random Forest Classifier was successfully trained on the loan prediction dataset. The model was evaluated using accuracy score, confusion matrix, and classification report, and was able to predict whether a loan application would be approved or rejected.

## Conclusion
This project demonstrates a complete machine learning workflow for loan approval prediction, including data preprocessing, model training, evaluation, and prediction using Python and Scikit-learn.

## Future Scope
- Improve model accuracy using hyperparameter tuning.
- Compare multiple machine learning algorithms.
- Build a web application for real-time loan prediction using Streamlit or Flask.
- Deploy the model on a cloud platform for online access.

## Author
**Kartik Vashisht**

Machine Learning Internship Project – CodeTech