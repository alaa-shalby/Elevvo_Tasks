# Loan Approval Prediction

This repository contains a **Jupyter Notebook** for predicting loan approval outcomes based on various financial and personal factors using machine learning techniques.

---

## Project Overview

The primary goal of this project is to build a predictive model that determines whether a **loan application** should be **approved** or **rejected**. The workflow includes:

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Implementation of classification algorithms

---

## Dataset

The project uses `loan_approval_dataset.csv`, which includes the following key features:

### Demographics
- Number of dependents
- Education level

### Financial Details
- Annual income
- Self-employment status

### Loan Information
- Loan amount
- Loan term
- CIBIL score

### Assets
- Residential, commercial, luxury, and bank assets

### Target Variable
- Loan status (**Approved** / **Rejected**)

---

## Key Features

### Data Preprocessing
- Handling missing values (including custom tags like `"?"`, `"na"`, `"null"`)
- Encoding categorical variables using **LabelEncoder**
- Feature scaling with **StandardScaler**

### Class Imbalance Handling
- Applied **SMOTE (Synthetic Minority Over-sampling Technique)** to balance target classes

### Machine Learning Models
- **Logistic Regression**
- **Decision Tree Classifier**
  - Achieved approximately **97.7% accuracy**

### Evaluation
- Accuracy scores
- Confusion matrices
- Classification reports

---

## Results

The **Decision Tree Classifier** demonstrated high predictive performance, making it a reliable tool for automated loan risk assessment in this context.

---

