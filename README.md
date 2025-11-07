# Econometric Analysis of Development Indicators

## Project Overview

In this project, we aimed to see explore various predictors of GDP per capita across countries. We obtained World Bank data -- uploaded on Kaggle -- and carried out a comprehensive analysis using Python.


## Main Features
- Dataset: World Bank development indicators including GDP per capita, infant mortality, birth rate, life expectancy, population density, and unemployment.

- Exploratory Analysis: Correlation analysis, pairwise scatterplots, and summary statistics to understand relationships between predictors and GDP per capita

- Data Cleaning & Transformation: Log transformations applied to skewed variables (e.g., infant mortality, birth rate, population density) to improve model fit. Squared life expectancy.

- Econometric Modeling:

  - Ordinary Least Squares (OLS): Ran 3 different regression models to estimate relationships between development indicators and GDP per capita

  - Cross-Validation: 5-fold cross-validation to compare model performance and test out-of-sample accuracy

- Model Diagnostics: including normality of residuals, linearity checks, and multicollinearity assessment (VIF)

## Results
- Achieved 81% out-of-sample accuracy

#### Files

WorldBank.xlsx — Dataset obtained from Kaggle (Data is from World Bank)

Project_1_Econometrics_Code.ipynb — Jupyter notebook of main script (mostly Python code, some R code chunks for specific uses)

Econometrics Project 1.pdf — Final write up of the project 
