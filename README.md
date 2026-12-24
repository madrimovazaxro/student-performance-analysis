# Student Performance Analysis
![Student Performance Analysis Banner](assets/project-banner.png)
![Project Status](https://img.shields.io/badge/Status-In%20Progress-orange)

## Table of Contents

- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Work Completed](#work-completed)
- [In Progress](#in-progress)
- [Planned Work](#planned-work)
- [Tools and Technologies](#tools-and-technologies)
- [Project Status](#project-status)
## Project Overview

This project explores student academic performance through exploratory data analysis (EDA) and statistical analysis, followed by supervised machine learning.

The goal is to identify patterns in students' mathematics, reading, and writing scores and investigate how selected background factors relate to academic performance.

## Dataset

The dataset contains 1,000 student records and 8 columns, including:

- Gender
- Race/ethnicity
- Parental level of education
- Lunch type
- Test preparation course
- Math score
- Reading score
- Writing score

## Work Completed

- Data loading and initial inspection
- Data quality assessment and cleaning
- Missing value and duplicate checks
- Univariate analysis
- Bivariate analysis
- Statistical hypothesis testing using Welch's t-test
- Effect size analysis using Cohen's d

## In Progress

- Supervised machine learning to predict mathematics scores
- Categorical feature encoding
- Model training and evaluation

## Planned Work

- Build a preprocessing pipeline
- Train and compare regression models
- Evaluate models using MAE, RMSE, and R²
- Interpret model performance and limitations

## Project Structure

```text
student-performance-analysis/
│
├── assets/
│   └── project-banner.png
│
├── data/
│   └── README.md
│
├── notebooks/
│   └── student_performance_analysis.ipynb
│
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```
## Tools and Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- SciPy
- Scikit-learn
- Google Colab / Jupyter Notebook

## Project Status

**In Progress** — Exploratory data analysis and statistical analysis are completed. Machine learning development is ongoing.
