# Predicting Customer Churn in the Telecommunications Industry

## 1. Business Understanding

### 1.1 Project Overview

##### Many telecommunications companies often lose customers when the customers decide to stop using their services. This is normally known as customer churn and it is what SyriaTel is facing. Customer churn is a big problem that needs to be addressed because it leads to loss of revenue and most importantly it is even more expensive to try and get new customers than to keep the already existing ones.

##### So, the goal of this project will be to build a model that can help predict whether a customer is likely to leave the company soon. With this model, the company can be able to identify these customers early and give the company a chance to take action in order to retain the customers before they leave

### 1.2 Stakeholders

- Customer retention team.
- Marketing department.
- Customer service department.

### 1.3 Business Problem

##### The company is facing a big business challenge of customer retention specifically the ability to accurately identify which customers are likely to discontinue their service. In the era we are in, the market is becoming increasingly competitive and without a reliable way to anticipate churn, the company loses customers, losses revenue and also the cost of trying to acquire new customers increases.

### 1.4 Objectives

- Analyze customer data to find if there are any patterns related to customer churn.
- Build a classification model that predicts whether a customer is likely to discontinue their service.
- Provide insights that help the company understand why customers leave.

## Data Understanding

##### The dataset contains 3,333 customer records with 21 features, including customer usage, service plans, and account information.

##### Key observations:

- No missing values in the dataset
- A mix of numerical and categorical variables
- The target variable (churn) is imbalanced, with fewer churn cases than non-churn cases

##### Exploratory Data Analysis (EDA) revealed important patterns:

- Customers who make more customer service calls have a higher customer churn.
- Customers who churn have higher total day minutes.
- Customers with a voice mail plan are less likely to churn.

## Data Preparation

##### To prepare the data for modeling:

- Removed unnecessary columns such as "phone number" and "state"
- Converted categorical variables into numerical format (yes/no → 1/0)
- Split the dataset into training and testing sets (80/20 split)
- Applied feature scaling to standardize the data

## Modeling

##### Multiple machine learning models were built and compared:

- Logistic Regression (baseline model)
- Decision Tree
- Tuned Decision Tree (using hyperparameter tuning)

##### The goal was to iteratively improve model performance and identify the best model for predicting churn.

## 6. Findings and Intepretation

#### This project analyzed customer data to try and figure out what really influences customers to churn and from that, I build a model that predicted which customers were likely to discontinue their service.

##### From the analysis we found:

- Customers who make more customer service calls have a higher customer churn.
- Customers who churn have higher total day minutes.
- Customers with a voice mail plan are less likely to churn.

#### Also from the same analysis, among all the models tested, the tuned decision tree had an accuracy of 93.70% which was the best model in predicting customer churn.

## 7. Recommendations

#### Based on the findings, I would recommend that the company can take the following actions:

- Improve their Customer Service since the findings showed that customers who contact customer service frequently are more likely to leave.
- Target High-Risk Customers by using the model to identify customers who are likely to churn and take actions such as maybe offering customers promotions
- Increase Customer Engagement by encouraging their customers to use additional services such as voice mail plans in order to increase engagement and reduce the likelihood of churn.

#### By doing this, the company will reduce customer loss and increase their revenue.
