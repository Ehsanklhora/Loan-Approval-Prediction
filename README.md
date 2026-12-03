
# Loan Approval Prediction

## Project Overview
This project uses Machine Learning classification algorithms
to predict whether a loan application will be approved or rejected.

## Objective
To analyze applicant information and predict loan approval status
using different classification models.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Google Colab

## Dataset
Loan Approval Dataset containing applicant details such as:
- Gender
- Marital Status
- Dependents
- Education
- Applicant Income
- Coapplicant Income
- Loan Amount
- Credit History
- Property Area

## Machine Learning Workflow
1. Import Libraries
2. Load Dataset
3. Exploratory Data Analysis (EDA)
4. Data Inspection
5. Data Cleaning
6. Feature Selection
7. Data Encoding
8. Feature Engineering
9. Feature and Target Separation
10. Train-Test Split
11. Model Training
12. Model Prediction
13. Model Evaluation
14. Confusion Matrix Analysis
15. Model Comparison
16. Final Model Selection
17. Data Visualization
18. Model Saving
19. Model Loading
20. New Applicant Prediction
21. Prediction Probability

## Models Used
- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)

## Model Performance

| Model | Accuracy |
|---|---:|
| Logistic Regression | 86.18% |
| Random Forest | 83.74% |
| Decision Tree | 74.80% |
| SVM | 69.11% |

## Final Model
Logistic Regression was selected based on its overall
performance in this experiment.

Accuracy: 86.18%

## Confusion Matrix

Logistic Regression:

[[22, 16],
 [1, 84]]

## Project Files
- Loan_Approval_Prediction.ipynb
- loan_approval_model.pkl
- loan_feature_columns.pkl
- model_comparison.png
- confusion_matrix.png
- README.md

## Future Improvements
- Improve data preprocessing using Scikit-learn Pipelines.
- Perform hyperparameter tuning.
- Evaluate model performance with additional validation.
- Improve prediction performance for rejected applicants.

## Author
Ehsan Ali

## Disclaimer
This project is for educational purposes only.
Its predictions should not be used as the sole basis
for real-world loan approval decisions.
