# Traffic Flow Prediction Using Machine Learning

## Project Overview

Traffic congestion is a major challenge in modern urban transportation systems. Accurate prediction of traffic volume can help transportation planners and city authorities manage road networks more efficiently.

This project focuses on predicting **traffic flow (traffic volume)** using machine learning techniques. Different regression models are implemented and compared to determine which model best captures traffic patterns.

The project demonstrates how machine learning can be applied to **transportation engineering problems** to improve traffic prediction and planning.

---

# Objectives

The main objectives of this project are:

- Analyze traffic flow patterns using historical traffic data
- Understand the relationship between traffic volume and influencing factors
- Implement regression-based machine learning models
- Compare model performance for traffic prediction
- Identify the most suitable model for predicting traffic flow

---

# Dataset

The dataset used in this project contains historical traffic data along with environmental and temporal features.

### Key Variables

| Feature | Description |
|------|------|
| traffic_volume | Number of vehicles passing the road (target variable) |
| temp | Temperature |
| rain_1h | Rainfall in the last hour |
| snow_1h | Snowfall in the last hour |
| clouds_all | Cloud coverage percentage |
| date_time | Timestamp of observation |

From the `date_time` column, additional features such as **hour of the day** were extracted to analyze daily traffic patterns.

---

# Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib
- Jupyter Notebook

These tools were used for **data preprocessing, machine learning model development, evaluation, and visualization**.

---

# Methodology

The project follows a standard machine learning workflow.

## 1 Data Preprocessing

- Loaded and explored the dataset
- Converted the `date_time` column to datetime format
- Extracted time-based features such as **hour of the day**
- Selected relevant features for model training

---

# Exploratory Analysis

Single-variable regression analysis was performed to understand how individual features influence traffic volume.

Examples include:

- Traffic Volume vs Hour
- Traffic Volume vs Temperature
- Traffic Volume vs Weather Conditions

This helps identify the importance of multiple factors affecting traffic flow.

---

# Machine Learning Models

Two regression models were implemented and compared.

---

## Linear Regression

Linear Regression was used as a baseline model.

It assumes a **linear relationship** between predictor variables and the target variable.

### Model Equation

Traffic = a + b₁X₁ + b₂X₂ + ... + bₙXₙ

Where:

- X represents features such as temperature, rainfall, cloud coverage, and hour.

### Results

- RMSE ≈ **1842**
- R² ≈ **0.14**

### Interpretation

The model explains only **14% of the variation in traffic volume**, indicating poor predictive performance.

Traffic flow patterns are influenced by complex nonlinear factors such as rush hour peaks, weather changes, and daily commuting patterns. Therefore, linear regression cannot fully capture these relationships.

---

## Random Forest Regression

To overcome the limitations of linear regression, a **Random Forest Regressor** was implemented.

Random Forest is an **ensemble learning algorithm** that builds multiple decision trees and combines their predictions to improve accuracy.

### Advantages of Random Forest

- Captures nonlinear relationships
- Handles interactions between variables
- Reduces overfitting using ensemble learning
- Provides more robust predictions

### Results

- RMSE ≈ **925**
- R² ≈ **0.78**

### Interpretation

The Random Forest model explains approximately **78% of the variability in traffic volume**, which is a significant improvement compared to linear regression.

The scatter plot of **Actual vs Predicted values** shows that predictions are much closer to the ideal prediction line.

---

# Model Comparison

| Model | RMSE | R² Score |
|------|------|------|
| Linear Regression | ~1842 | 0.14 |
| Random Forest | ~925 | 0.78 |

Random Forest clearly outperforms Linear Regression because it can capture nonlinear patterns present in traffic flow data.

---

# Key Insights

- Traffic flow depends on multiple factors including **time of day and weather conditions**.
- Simple linear models cannot capture complex real-world traffic patterns.
- Ensemble learning methods such as **Random Forest significantly improve prediction accuracy**.
- Machine learning can support intelligent traffic management systems.

---