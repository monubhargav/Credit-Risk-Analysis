# Credit Risk Modeling

## Introduction

This project focuses on **credit risk modeling**, which is the process of estimating the risk involved in lending credit to a borrower. Lenders use these models to make critical decisions, such as whether to approve a loan and what interest rate to charge. The primary goal is to predict the **probability of default (POD)**, or the likelihood that a borrower will fail to meet their loan obligations.

---

## Project Overview

In this project, I used a dataset from Kaggle to classify the credit risk of borrowers. The dataset includes various features like age, income, employment length, and home ownership, as well as loan-specific attributes like interest rate and loan amount.

To find the best-performing algorithm for this task, I trained and evaluated several machine learning models:
* K-Nearest Neighbors (KNN)
* Logistic Regression
* Decision Tree
* Random Forest

The dataset initially presented some challenges, including duplicate entries and missing values. To address these, I employed the following data preprocessing techniques:
* **Data Cleaning:** Duplicate rows were identified and removed.
* **Missing Values:** KNN Imputer was used to fill in missing values in the `loan_int_rate` column.
* **Outlier Detection:** I identified and removed outliers in the `person_age`, `person_income`, and `person_emp_length` columns, as these extreme values could skew the model's performance.
* **Imbalanced Data:** The dataset was found to be imbalanced, with a disproportionately low number of "default" cases. To handle this, I used **SMOTE (Synthetic Minority Over-sampling Technique)** to create synthetic data points and achieve an equal balance between the classes.

---

## Results

After preprocessing the data and addressing the class imbalance with SMOTE, I retrained and evaluated the models. The results showed that the Random Forest Classifier was the most effective algorithm for this task, achieving an accuracy of 93%.
