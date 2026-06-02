# Insurance EDA Project

## Overview

This project performs a comprehensive Exploratory Data Analysis (EDA) on a medical insurance dataset to uncover patterns, relationships, and factors affecting insurance charges.

The analysis focuses on data quality assessment, univariate analysis, bivariate analysis, multivariate analysis, and outlier detection to derive meaningful business insights.

---

## Dataset Features

The dataset contains the following attributes:

- Age
- Sex
- BMI (Body Mass Index)
- Children
- Smoker Status
- Region
- Insurance Charges

---

## Project Objectives

- Assess overall data quality.
- Identify missing values and duplicates.
- Understand feature distributions.
- Analyze relationships between variables.
- Detect and interpret outliers.
- Generate actionable business insights.

---

## Tools & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Jupyter Notebook

---

## Data Quality Findings

✔ No missing values or encoded missing values found.

✔ One duplicate row identified.

✔ No constant or quasi-constant columns.

✔ No ID-like columns.

✔ Data types are correctly assigned.

---

## Univariate Analysis Insights

### Age
- Follows an approximately normal distribution.

### BMI
- Shows a fairly normal distribution pattern.

### Children
- Displays a mild right-skewed distribution.

### Charges
- Highly right-skewed with numerous extreme values.

### Categorical Variables
- Smoker category is imbalanced.
- Regional distribution is relatively even.

---

## Bivariate Analysis Insights

### Age vs Charges
- Insurance charges increase slightly with age.

### BMI vs Charges
- Higher BMI tends to be associated with higher charges.

### Smoker vs Charges
- Smokers incur significantly higher insurance costs compared to non-smokers.

### Region vs Charges
- Region has only a minor impact on insurance charges.

---

## Multivariate Analysis Insights

- Pairplots reveal clear clustering patterns among smokers.
- Smokers generally exhibit higher charges, especially at higher age and BMI levels.
- No strong multicollinearity observed among predictor variables.
- Interaction plots highlight strong smoker-related effects on insurance costs.

---

## Outlier Analysis

### Charges
- Contains a large number of outliers.
- Exhibits substantial variability and extreme observations.

### BMI
- Contains a small number of outliers.

### Key Observation
Most extreme charge values are associated with smokers, suggesting smoking status is a major driver of insurance expenses.

---

## Key Business Insights

1. Smoking status is the strongest factor influencing insurance charges.
2. Age has a positive relationship with healthcare costs.
3. Higher BMI contributes to increased insurance expenses.
4. Regional differences have minimal influence on charges.
5. Extreme insurance costs are concentrated among smokers.
6. Data quality is high and suitable for predictive modeling.

---

## Visualizations Included

- Histograms
- KDE Plots
- Count Plots
- Box Plots
- Scatter Plots
- Pair Plots
- Correlation Heatmap
- Outlier Detection Visualizations

---

## Future Work

- Feature Engineering
- Statistical Hypothesis Testing
- Predictive Modeling
- Insurance Cost Prediction
- Machine Learning Pipeline Development

---

## Repository Structure

```text
Insurance-EDA-project/
│
├── EDA.ipynb
├── insurance.csv
├── README.md
└── images/
```

---

## Author

**Arpita Sharma**

GitHub: https://github.com/Arpita7007

---

## Conclusion

The analysis demonstrates that smoking status, age, and BMI are the primary factors affecting medical insurance charges. The dataset is clean, well-structured, and suitable for building predictive models for insurance cost estimation.
