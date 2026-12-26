# E-Commerce Customer Satisfaction Score Prediction

A customer-support analytics and predictive modeling project exploring the relationship between support interactions and customer satisfaction (CSAT).

## Business objective
Identify patterns linked to customer experience and demonstrate a prototype for predicting satisfaction scores.

## Project workflow
1. Explore customer-support data and inspect missing values and feature distributions.
2. Encode categorical features and scale numerical inputs.
3. Train an artificial neural network (ANN) to predict the numeric CSAT score.
4. Explore K-fold validation and hyperparameter tuning; evaluate MAE, MSE and R².
5. Demonstrate model serving with a Flask API prototype.

## Project files
| File | Purpose |
| --- | --- |
| [Analysis and modeling notebook](Project_of_E_Commerce_Customer_Satisfaction_Score_Prediction.ipynb) | Data exploration, preprocessing, ANN and evaluation |
| [Flask API notebook](The_project_of_flask_E_Commerce_Customer_Satisfaction_Score_Prediction.ipynb) | Prototype inference service |

## Technology
Python, Pandas, NumPy, Scikit-learn, TensorFlow/Keras, Keras Tuner, Flask, Matplotlib and Seaborn.

## Reproduce the project
Supply the original permitted customer-support CSV, adjust the Colab data path, install the notebook dependencies and run the modeling notebook before starting the Flask prototype. Required trained artifacts should be produced by the notebook; they are not bundled here.

## Evaluation notes
The implemented objective is numeric regression despite the original notebook's classification label. The exploratory experiment uses the test set for model validation/tuning; a future benchmark should use separate train, validation and test sets, fit preprocessing on training data only and compare against simple baselines. Reported metrics should be treated as exploratory.

## Business application
Use validated insights to prioritize service-quality investigations and identify potential improvement opportunities; do not interpret model correlations as causal effects.

**Author:** Mukesh Regar
