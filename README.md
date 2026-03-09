**Liver Data Analysis**
This project explores the BUPA liver dataset to analyze how liver enzymes, especially gamma‑glutamyl transpeptidase (gammagt), are influenced by alcohol consumption and other liver-related variables.
Dataset

The dataset bupa.data includes:
| Variable | Description |
|----------|-------------|
| mcv      | Mean corpuscular volume |
| alkphos  | Alkaline phosphatase |
| sgpt     | Alanine aminotransferase |
| sgot     | Aspartate aminotransferase |
| gammagt  | Gamma‑glutamyl transpeptidase (dependent variable) |
| drinks   | Number of half‑pint equivalents of alcoholic beverages consumed per day |

Shape: 341 rows × 6 columns

**Analysis Overview**

1. Exploratory Data Analysis (EDA)
- Checked for missing values (none found).
- Correlation analysis and scatter plots highlighted relationships and nonlinear effects.
  
2. Linear Regression
- Standard OLS regression achieved R² ≈ 0.77.
- Nonlinear terms were added to improve fit.
  
3. Advanced Modeling
- PCA + Linear Regression
- Robust regression (RANSAC)
- Regularized models: RidgeCV, Lasso, ElasticNet
- Slight improvements observed in test R² (≈ 0.80–0.81).
  
4. Polynomial Regression
- Quadratic features and PCA improved performance slightly.
  
**Key Insights**
- Alcohol consumption affects gammagt.
- Extreme values indicate nonlinear effects.
- Regularization and nonlinear features improve predictions slightly but do not drastically outperform linear regression.