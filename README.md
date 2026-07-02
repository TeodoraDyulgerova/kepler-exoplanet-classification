# Predicting Exoplanet Candidates — NASA Kepler Data

<p>
  <img src="https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white"/>
</p>

A machine learning project that classifies observations from NASA's **Kepler Space Telescope** as either a **confirmed exoplanet** or a **false positive**. Automating this distinction helps astronomers focus their attention on the signals most likely to be real planets.

## Overview

Kepler measures the brightness of thousands of stars to detect possible planets outside our Solar System. Each candidate signal must be verified, which is time-consuming. This project builds and compares two classification models to predict whether a detected signal is a genuine exoplanet.

## Dataset

- **Source:** NASA Exoplanet Archive — Kepler cumulative KOI table
- **Size:** 9,564 objects of interest across 50 columns
- **Target:** `koi_disposition` (CONFIRMED vs FALSE POSITIVE)
- **Features used:** orbital period, transit duration and depth, planetary radius, equilibrium temperature, insolation, signal-to-noise ratio, and stellar properties

## Workflow

1. Data loading and initial exploration
2. Data cleaning and handling of missing values
3. Feature selection based on physical relevance
4. Exploratory data visualization
5. Model training — Logistic Regression and Random Forest
6. Evaluation with accuracy, precision, recall, F1, confusion matrix, and ROC / AUC
7. Model comparison and feature importance analysis

## Results

| Model | Accuracy |
| :--- | :---: |
| Logistic Regression (baseline) | 73% |
| **Random Forest** | **92%** |

Logistic Regression provides a clear, interpretable baseline, while Random Forest captures more complex patterns and delivers noticeably stronger performance across all classes.

## Tech Stack

`Python` · `Pandas` · `NumPy` · `scikit-learn` · `Matplotlib` · `Seaborn` · `Jupyter`

## How to Run

```bash
# 1. Install the dependencies
pip install pandas numpy scikit-learn matplotlib seaborn jupyter

# 2. Launch the notebook
jupyter notebook Kepler_Exoplanet.ipynb
```

Make sure `cumulative.csv` is in the same folder as the notebook.

## Repository Structure
