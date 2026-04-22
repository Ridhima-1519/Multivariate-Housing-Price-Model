# Housing Price Prediction using Linear Regression

## Overview

This project implements a multiple linear regression model to predict housing prices based on various features. The objective is to understand how different factors influence price and to evaluate model performance using standard regression metrics.

---

## Objective

* Build a regression model for continuous value prediction
* Understand the impact of multiple input features
* Evaluate model performance using statistical metrics
* Visualize prediction accuracy

---

## Dataset

The dataset contains housing-related attributes such as area, number of bedrooms, bathrooms, and other features affecting price.

Target Variable:

* price (continuous numerical value)

---

## Methodology

### Data Preprocessing

* Loaded dataset using pandas
* Converted categorical variables into numerical format using one-hot encoding

### Model Training

* Split dataset into training and testing sets
* Trained a Linear Regression model using scikit-learn

### Prediction

* Generated predictions on test data

### Evaluation Metrics

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* R-squared (R² Score)

---

## Results

The model demonstrates the relationship between housing features and price, achieving a reasonable R² score indicating how well the model explains the variance in data.

---

## Visualization

A scatter plot of actual vs predicted prices is used to assess model performance visually.

---

## How to Run

1. Ensure `Housing.csv` is in the same directory
2. Run the script:

```
python task3_linear.py
```

---

## Key Concepts

* Simple vs Multiple Linear Regression
* Feature Encoding
* Model Evaluation Metrics
* Overfitting and Generalization

---

## Author

Ridhima Panigrahi
