# 🏦 Loan Approval Prediction Using Machine Learning

## 📌 Project Overview

This project aims to predict whether a loan application will be approved or rejected based on an applicant's personal, financial, and credit-related information.

The project uses **Machine Learning and Logistic Regression** to classify loan applications into two categories:

- **Y:** Loan Approved
- **N:** Loan Rejected

The objective is to build a classification model that can analyse applicant information and predict loan approval status.

## 🎯 Objectives

- Analyse loan application data.
- Handle missing values and preprocess categorical and numerical features.
- Apply feature encoding and feature scaling.
- Build a Logistic Regression classification model.
- Evaluate model performance using accuracy and a confusion matrix.
- Generate predictions for unseen loan applications.

## 🛠️ Technologies & Libraries Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## 📂 Dataset Description

The project uses two datasets:

1. `train_loan.csv` – Contains historical loan application data with loan approval status.
2. `test_loan.csv` – Contains unseen loan applications for prediction.

### Features Used

| Feature | Description |
|---|---|
| Gender | Applicant's gender |
| Married | Marital status |
| Dependents | Number of dependents |
| Education | Education level |
| Self_Employed | Employment status |
| ApplicantIncome | Applicant's income |
| CoapplicantIncome | Co-applicant's income |
| LoanAmount | Requested loan amount |
| Loan_Amount_Term | Loan repayment duration |
| Credit_History | Credit history indicator |
| Property_Area | Property location category |
| Loan_Status | Target variable (Y/N) |

## ⚙️ Project Workflow

### 1. Data Loading
Loaded training and testing datasets using Pandas.

### 2. Data Cleaning
- Converted the `3+` dependents category into a numerical value.
- Removed the unnecessary `Loan_ID` column from model features.
- Identified missing values.

### 3. Missing Value Treatment
- Numerical features: Median imputation.
- Categorical features: Mode imputation.

### 4. Feature Engineering
Created a new feature:

`Total_income = ApplicantIncome + CoapplicantIncome`

### 5. Data Preprocessing
Used Scikit-learn preprocessing techniques:

- StandardScaler for numerical feature scaling.
- OneHotEncoder for nominal categorical features.
- OrdinalEncoder for ordinal categorical features.
- ColumnTransformer to apply transformations to selected columns.

### 6. Model Building
Implemented a Logistic Regression classifier using a Scikit-learn Pipeline.

### 7. Model Evaluation
Split the training dataset into:
- 80% Training data
- 20% Validation data

Used stratified sampling with `random_state=42`.

### 8. Prediction
Generated predictions for the test dataset and converted the output into `Y` and `N` loan approval labels.

## 📊 Model Performance

**Algorithm:** Logistic Regression

**Validation Accuracy:**

### 86.18%

Confusion Matrix:

| Actual / Predicted | Rejected (N) | Approved (Y) |
|---|---:|---:|
| Rejected (N) | 22 | 16 |
| Approved (Y) | 1 | 84 |

The model achieved approximately 86.18% validation accuracy on the held-out dataset.

## 📁 Project Structure

```text
Loan-Prediction/
│
├── Loan_prediction.ipynb
├── train_loan.csv
├── test_loan.csv
├── prediction_analysis_Loan.csv
└── README.md
```

## 🚀 How to Run the Project

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project directory

```bash
cd Loan-Prediction
```

### 3. Install dependencies

```bash
pip install pandas numpy scikit-learn matplotlib jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open and execute

Open `Loan_prediction.ipynb` and execute the notebook cells sequentially.

Ensure that `train_loan.csv` and `test_loan.csv` are available in the project directory.

## 🔮 Future Improvements

- Experiment with Random Forest, Decision Tree, and XGBoost classifiers.
- Perform hyperparameter tuning.
- Improve feature engineering.
- Apply cross-validation for more reliable evaluation.
- Evaluate precision, recall, F1-score and ROC-AUC.
- Deploy the trained model using Streamlit or FastAPI.

## 👨‍💻 Author

**Param Bhatt**

Aspiring AI/ML Engineer | Data Science Enthusiast

Interested in Machine Learning, Artificial Intelligence, and solving real-world problems through data-driven approaches.

---

⭐ If you find this project interesting, feel free to explore the repository and share your feedback!
