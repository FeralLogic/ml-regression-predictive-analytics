# Machine Learning: Regression & Predictive Analytics

## Project Overview

An end-to-end machine learning project exploring regression modeling and predictive analytics using approximately 100,000 U.S. rental listings.

The objective was to develop predictive models for a continuous target variable (rental price), compare model performance, identify influential features, and evaluate how well predictions generalize across geographic markets. This project was developed as part of a graduate program predictive analytics course to demonstrate Machine Learning and predictive analytics techniques using Python and Scikit-learn.

## Project Goals & Skills Demonstrated

- Data cleaning, preparation, and feature engineering
- Exploratory data analysis and visualization
- Regression modeling and model comparison
- Linear regression, Lasso, polynomial regression, and Decision Trees
- Random Forest modeling and hyperparameter tuning
- Cross-validation and model evaluation
- Feature importance and permutation importance
- Geographic performance analysis

## Model Comparison
Models were evaluated using Mean Absolute Error, Root Mean Squared Error, and R² (Train and Test for comparison)

Random Forest achieved the strongest performance, with an average cross-validation R² of **0.8144**.

<img width="496" height="243" alt="image" src="https://github.com/user-attachments/assets/f98c54dc-92b1-4660-b42d-073c6175f14a" />

<img width="773" height="451" alt="image" src="https://github.com/user-attachments/assets/a00640ac-621f-4751-b44f-0808c14a7482" />



## Feature Importance

Permutation importance identified geographic variables and square footage as the strongest contributors to predictive performance.

<img width="633" height="467" alt="image" src="https://github.com/user-attachments/assets/3b76b5c0-9ff0-422f-b0ba-ccfc0f48f928" />


## Geographic Model Performance

Prediction accuracy varied across states, highlighting differences in how well a nationwide model generalizes across regional rental markets.

<img width="718" height="884" alt="image" src="https://github.com/user-attachments/assets/e3894096-1b65-40a9-91c1-62745a74388e" />


## Tools & Technologies

Python | Pandas | NumPy | Matplotlib | Scikit-learn | Jupyter Notebook

## Project Files

- `ML_Predictive_Analytics.ipynb` – Data preparation, exploratory analysis, model development, and evaluation.


**Data Source:** [Kaggle – Original Dataset](https://www.kaggle.com/datasets/adithyaawati/apartments-for-rent-classified/data)
