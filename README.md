# Student Academic Performance and Dropout Risk

## Project Overview
This project analyzes the relationship between students' academic performance and dropout risk using data science and machine learning techniques.

The goal is to identify academic patterns associated with student dropout records and evaluate whether a machine learning model can help classify dropout risk.

## Objectives
- Explore the relationship between academic performance and dropout status.
- Examine factors such as GPA, attendance, assignment submissions, and failed units.
- Clean and prepare the dataset for analysis.
- Train and evaluate a Decision Tree classification model.

## Dataset
**Source:** [Student Academic Performance and Dropout Risk – Kaggle](https://www.kaggle.com/datasets/mohankrishnathalla/student-academic-performance-and-dropout-risk)

The dataset contains 100,000 records and 34 original columns. It is a synthetic dataset.

After removing the sequential ID column, the cleaned dataset contains 100,000 records and 33 columns.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Orange Data Mining
- Jupyter Notebook

## Data Preparation
The dataset was checked for missing values and duplicate records. Text categories were standardized, and the target variable (`dropout`) was converted into a numeric format.

The cleaned dataset was exported as `EDA.csv`.

## Exploratory Data Analysis
The project explored:
- Student dropout distribution
- GPA by dropout status
- Attendance rate by dropout status
- Assignment submission rate by dropout status
- Failed units by dropout status
- Relationship between GPA and attendance

## Machine Learning
A Decision Tree Classifier with a maximum depth of 5 was trained using an 80/20 stratified train-test split.

A Dummy Classifier was also used as a baseline for comparison.

### Model Results

| Metric | Baseline | Decision Tree |
|---|---:|---:|
| Accuracy | 68.00% | 80.63% |
| Precision | 0.00% | 73.17% |
| Recall | 0.00% | 62.33% |
| F1-Score | 0.00% | 67.32% |

Precision, recall, and F1-score are measured for the dropout class.

## Orange Data Mining
Orange Data Mining was used for visual exploration of the dataset through distributions, box plots, and scatter plots. Model training and evaluation were performed in Python.

## Limitations
- The dataset may not fully represent real-world student experiences.
- The dataset does not identify a specific school or academic year.
- Model evaluation used one train-test split.
- The findings show associations and patterns, not proof of causation.

## Project Files
The repository contains the project's documentation and supporting files, including the research paper, Python notebook, cleaned dataset, Orange workflow, and presentation materials, where uploaded.

## Conclusion
The analysis found differences in GPA, attendance, assignment submission rates, and failed units between dropout and non-dropout records. The Decision Tree performed better than the baseline model on the test dataset.

These results demonstrate how data analysis and machine learning can be used to explore academic patterns related to student dropout risk.
