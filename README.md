# Econometric Analysis of Development Indicators

# Project Overview

In this project, we aimed to see explore various predictors of GDP per capita across countries. We obtained World Bank data -- uploaded on Kaggle -- and carried out a comprehensive analysis using Python.


# Main Features
- Dataset: World Bank development indicators including GDP per capita, infant mortality, birth rate, life expectancy, population density, and unemployment

- Data Cleaning & Transformation: Log transformations applied to skewed variables (e.g., infant mortality, birth rate, population density) to improve model fit

- Exploratory Analysis: Correlation analysis, pairwise scatterplots, and summary statistics to understand relationships between predictors and GDP per capita

- Econometric Modeling:

  - Ordinary Least Squares (OLS): Baseline model to estimate relationships between development indicators and GDP per capita

  - Regularized Models: Ridge and Lasso regressions to assess model stability and variable importance

  - Cross-Validation: 5-fold cross-validation to compare model performance and avoid overfitting

- Model Diagnostics: including normality of residuals, linearity checks, and multicollinearity assessment (VIF)


Files

WorldBank.xlsx — Dataset obtained from Kaggle (Data is from World Bank)

Project_1_Econometrics_Code.ipynb — Jupyter notebook of main script (mostly Python code, some R code chunks for specific uses)

Econometrics Project 1.pdf — Final write up of the project 
