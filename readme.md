# Customer Churn Prediction using Logistic Regression

## Overview

Customer churn prediction helps businesses identify customers who are likely to leave their services. This project uses Machine Learning to predict whether a bank customer will churn based on demographic and account-related information.

The model is built using Logistic Regression and includes data preprocessing, feature engineering, model training, evaluation, and prediction on new customer data.

---

## Dataset Information

The dataset contains customer information such as:

* Credit Score
* Geography
* Gender
* Age
* Tenure
* Balance
* Number of Products
* Has Credit Card
* Is Active Member
* Estimated Salary

### Target Variable

* **Exited = 1** → Customer Churned
* **Exited = 0** → Customer Stayed

---

## Technologies Used

* Python
* Pandas
* NumPy
* MySQL
* Scikit-Learn
* Matplotlib

---

## Project Workflow

### Data Extraction

* Connected to a MySQL database using Python.
* Retrieved customer data using SQL queries.

### Data Preprocessing

* Removed unnecessary columns.
* Encoded categorical variables.
* Applied One-Hot Encoding to geographical data.

### Feature Engineering

* Created feature matrix and target variable.
* Split data into training and testing sets.

### Feature Scaling

* Standardized numerical features using StandardScaler.

### Model Training

* Trained a Logistic Regression model.

### Model Evaluation

* Accuracy Score
* Confusion Matrix
* Classification Report

### Prediction

* Predicted whether a new customer is likely to churn.

---

## Model Performance

### Confusion Matrix

![Confusion Matrix](images/confusion_matrix.png)

The confusion matrix provides a detailed breakdown of correct and incorrect predictions made by the model.

---

## Project Structure

```text
Customer-Churn-Prediction/
│
├── images/
│   └── confusion_matrix.png
│
├── main.ipynb
├── Churn_Modelling.csv
├── requirements.txt
└── README.md
```

---

## Installation

Clone the repository:

```bash
git clone <your-repository-url>
cd Customer-Churn-Prediction
```

Install dependencies:

```bash
pip install -r requirements.txt
```


---

## Author

**Agrima Prajapat**


GitHub: https://github.com/agrimaprajapat
