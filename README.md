Amazon Delivery Prediction Project
Project Overview

This project focuses on analyzing Amazon delivery data to predict delivery times and identify factors affecting delivery efficiency. Using machine learning models, we aim to optimize delivery performance and improve customer satisfaction. The project involves data preprocessing, feature engineering, exploratory data analysis (EDA), and predictive modeling.

Dataset

The dataset contains delivery records with features such as:

Order_ID

Agent_Age

Agent_Rating

Store_Latitude & Store_Longitude

Delivery_Latitude & Delivery_Longitude

Distance

Delivery_Time

Shape: (43739, 43) after encoding categorical variables.

Key Features

Agent information: Age, rating, and performance.

Delivery details: Distance, location coordinates, and delivery status.

Time analysis: Hour, day, and month of delivery.

Categorical encoding: One-hot and label encoding used for categorical features.

Methodology

Data Cleaning & Preprocessing

Handling missing values and outliers

Encoding categorical features

Feature scaling

Exploratory Data Analysis (EDA)

Visualizing delivery time distribution

Identifying key factors affecting delivery delays

Correlation analysis

Modeling

Implemented multiple ML models including:

Linear Regression

Random Forest Regressor

Gradient Boosting

Hyperparameter tuning for optimal performance

Evaluation

Metrics used: RMSE, MAE, MAPE, R² score

Visualization of model performance for comparison

Insights & Findings

Delivery time is significantly affected by distance and agent rating.

Peak hours and certain locations contribute to delays.

Random Forest Regressor provided the best predictive accuracy among tested models.
