# MLB Home Run Prediction using Statcast Data

This project explores whether a batted ball will result in a home run using MLB Statcast data and supervised machine learning.

The goal is to understand how batted ball characteristics such as **exit velocity**, **launch angle**, and **spray angle** influence home run outcomes, and to evaluate predictive performance on a highly imbalanced real-world dataset.

---

## Dataset

- Source: MLB Statcast
- Season: 2023
- Rows (after cleaning): ~125,000 batted balls
- Target variable:
  - `HR` (home run)
  - `Non-HR`

**Class imbalance:**  
Home runs represent ~4.7% of all batted balls (≈ 1:20 imbalance), making this a challenging classification problem.

---

## Features

The model uses batted ball and contextual features including:

- Exit velocity
- Launch angle
- Spray angle
- Additional engineered or filtered features derived from Statcast data

Outliers and missing values were removed as part of the data cleaning process.

---

## Modeling Approach

- Binary classification (HR vs Non-HR)
- Train/test split
- Multiple models evaluated
- Class imbalance handled using appropriate techniques (e.g. class weighting)

Performance was evaluated using metrics suitable for imbalanced datasets rather than accuracy alone.

---

## Evaluation Metrics

- Precision
- Recall
- F1-score
- Confusion matrix

Visualizations are included to illustrate class distribution and feature behavior.

---

## Technologies Used

- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib / Seaborn
- Jupyter Notebook

---

## Project Structure

- `statcast_hr_prediction.ipynb` — full data loading, cleaning, modeling, evaluation, and visualization pipeline

---

## Notes

This project was completed as part of a data science course and reflects an end-to-end machine learning workflow using a real-world sports analytics dataset.

Future improvements could include:
- Additional seasons of data
- Park-factor adjustments
- Advanced models and hyperparameter tuning
