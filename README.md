# Applied Data Science Analytics

A comprehensive data science project demonstrating data preprocessing, exploratory data analysis, natural language processing, statistical modelling, and machine learning using Bash and R.

## Project Overview

This project consists of three analytical tasks covering different applications of data science.

### Task A: Consumer Complaints Analysis

**Technologies:** Bash, AWK, grep, sort, uniq

Analysed consumer financial complaint records to identify data quality issues, examine complaint patterns, and investigate common consumer concerns.

**Key Results:**
- Identified 285,336 invalid complaint IDs.
- Analysed 21 financial product categories.
- Identified frequently reported financial products.
- Investigated complaints involving credit card fraud and long waiting times.

### Task B: Melbourne Property Market Analysis

**Technologies:** R, dplyr, ggplot2, tidytext, Linear Regression

Conducted exploratory data analysis on Melbourne property transactions from 2010 to 2023.

**Key Activities:**
- Analysed property transaction trends across Melbourne suburbs.
- Investigated keywords associated with property prices.
- Calculated capital gains from repeat property sales.
- Developed a multiple linear regression model to estimate house prices.

**Key Results:**
- Identified Melbourne, Toorak, and Clyde North as the suburbs with the highest recorded transaction counts.
- Identified luxury-related property description keywords associated with higher prices.
- Achieved a validation MAPE of 16.10% for house-price predictions.

### Task C: Forum Post Classification Using Machine Learning

**Technologies:** R, Random Forest, Logistic Regression, LASSO

Developed machine learning models to classify university discussion forum posts as content-relevant or content-irrelevant using linguistic features.

**Models Evaluated:**
- Logistic Regression
- LASSO Logistic Regression
- Random Forest

**Best Model: Random Forest**

| Metric | Validation Score |
|---|---:|
| Precision | 0.9007 |
| Recall | 0.9429 |
| F1 Score | 0.9213 |

The Random Forest model achieved the highest validation F1 score among the evaluated configurations.

## Technical Skills Demonstrated

- Data cleaning and preprocessing
- Shell scripting and regular expressions
- Exploratory data analysis
- Data visualisation
- Natural language processing
- Regression modelling
- Machine learning classification
- Model evaluation and comparison
- Data quality assessment

## Tools and Libraries

**Languages:** Bash, R

**R Libraries:** dplyr, readr, ggplot2, tidyr, tidytext, randomForest, glmnet

## Data Availability

The analyses use datasets provided for academic coursework. These datasets are not redistributed in this repository.

## Project Context

Developed as part of FIT5145 — Foundations of Data Science at Monash University.

This repository is currently maintained privately as an academic project.
