# Titanic - Machine Learning from Disaster

[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/g5Rk6CRe)
[![Run Notebook](https://github.com/eisenhauerIO/project-business-decisions-JiansheWei666/actions/workflows/run-notebook.yml/badge.svg)](https://github.com/eisenhauerIO/project-business-decisions-JiansheWei666/actions/workflows/run-notebook.yml)

## Project Overview

This project is a submission for the ECON 481 course. It participates in the [Kaggle Titanic: Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic) competition.
The goal is to predict which passengers survived the Titanic shipwreck based on features such as age, gender, ticket class, and fare — using a **Logistic Regression** model.

## Main Notebook

The full analysis is contained in:

📓 **[project.ipynb](project.ipynb)**

The notebook covers the following steps:
1. **Import Libraries** — tools used for data processing, visualization, and modeling
2. **Load the Data** — load `train.csv` and `test.csv` from the `data/` folder
3. **Exploratory Data Analysis (EDA)** — visualize survival rates by gender, passenger class, and age
4. **Data Preprocessing** — handle missing values, feature engineering, and encoding
5. **Feature Selection** — select 7 features with justification for each choice
6. **Model Training** — train a Logistic Regression classifier with standardized features
7. **Model Evaluation** — confusion matrix, accuracy, precision, recall, and F1-score
8. **Generate Predictions** — produce `submission.csv` for Kaggle submission
9. **Conclusion** — summary of findings and potential improvements

## Key Findings

- **Gender** is the strongest predictor of survival (~74% female survival rate vs. ~19% male)
- **Passenger class** strongly influences survival — 1st class passengers had ~63% survival vs. ~24% for 3rd class
- The Logistic Regression model achieves **~80% validation accuracy**
- Model coefficients confirm that `Sex` and `Pclass` are the most important features, consistent with EDA findings

## Repository Structure

```
├── econ 481 final.ipynb          # Main analysis notebook
├── data/
│   ├── train.csv          # Training data (891 passengers with labels)
│   ├── test.csv           # Test data (418 passengers, no labels)
│   └── gender_submission.csv  # Kaggle baseline submission
├── README.md              # This file
├── environment.yml        # Conda environment specification
└── .github/workflows/     # GitHub Actions for reproducibility
```

## Reproducibility

To reproduce the results locally:

```bash
# 1. Clone the repository
git clone https://github.com/eisenhauerIO/project-business-decisions-JiansheWei666.git
cd project-business-decisions-JiansheWei666

# 2. Create and activate the conda environment
conda env create -f environment.yml
conda activate business-decisions

# 3. Launch Jupyter and run the notebook
jupyter notebook project.ipynb
```

Or open directly in Google Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/eisenhauerIO/project-business-decisions-JiansheWei666/blob/main/project.ipynb)

## Data Source

Data is from the official [Kaggle Titanic Competition](https://www.kaggle.com/competitions/titanic/data).

| File | Description |
|------|-------------|
| `train.csv` | 891 passengers with survival labels — used for training and validation |
| `test.csv` | 418 passengers without labels — used for final prediction |
| `gender_submission.csv` | Kaggle's example baseline submission |

## Model Summary

| Component | Details |
|-----------|---------|
| Algorithm | Logistic Regression |
| Features | Pclass, Sex, Age, Fare, Embarked, FamilySize, IsAlone |
| Train/Val Split | 80% / 20% (stratified) |
| Standardization | StandardScaler |
| Training Accuracy | ~80.5% |
| Validation Accuracy | ~79.9% |

## Author

Jianshe Wei