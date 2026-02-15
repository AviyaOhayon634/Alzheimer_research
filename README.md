# Methodological Overview and Study Summary

This project investigates whether functional decline (ADL) is independently associated with Alzheimer’s disease diagnosis after adjusting for demographic and clinical factors.

## Research Objective

The primary research question guiding this analysis was:

Is ADL an independent predictor of Alzheimer’s diagnosis, even after controlling for age, education level, and additional covariates?

The goal was not only to identify statistical associations, but also to evaluate model robustness, assumption validity, and generalization performance.

---

## Analytical Framework

The study followed a structured statistical pipeline:

### 1. Data Preparation
The dataset was cleaned and validated, including:
- Handling missing values  
- Verifying variable types  
- Removing inconsistencies  
- Creating a clean analytical dataset  

This ensured reliability prior to any inferential analysis.

---

### 2. Exploratory Data Analysis (EDA)

Exploratory analysis was conducted to:
- Examine distributions of key variables  
- Identify group differences visually  
- Detect potential confounders  
- Explore relationships between demographic, cognitive, and functional measures  

Initial findings suggested meaningful differences in ADL across diagnosis groups and highlighted age and education as potential confounding variables.

---

### 3. Assumption Testing and Group Comparison

Before comparing ADL between diagnosis groups, statistical assumptions were formally tested:

- **Shapiro–Wilk test** indicated non-normal distribution of ADL.
- **Levene’s test** demonstrated unequal variances between groups.
- Based on these violations, the **Mann–Whitney U test** was selected.

Results showed a statistically significant difference in ADL between diagnosed and non-diagnosed individuals, supporting the presence of functional decline in Alzheimer’s patients.

---

### 4. Multivariable Logistic Regression

To evaluate whether ADL independently predicts diagnosis, logistic regression models were constructed:

- A reduced model (ADL only)
- An adjusted model including demographic variables
- Extended models incorporating additional predictors

Model comparison using AIC and Likelihood Ratio Testing confirmed that demographic variables contribute significantly beyond ADL alone.

Multicollinearity diagnostics (VIF < 2) indicated stable coefficient estimation.

Across all models, ADL remained a statistically significant independent predictor.

---

### 5. Model Validation and Generalization

To assess predictive robustness and reduce overfitting risk, a 70/30 train–test split was implemented.

Out-of-sample performance demonstrated strong discriminative ability (Test AUC ≈ 0.80), indicating that the model generalizes well beyond the training data.

---

## Key Conclusions

- Functional decline (ADL) is significantly associated with Alzheimer’s diagnosis.
- This association remains robust after adjusting for demographic variables.
- Demographic factors contribute meaningfully but do not eliminate the independent role of ADL.
- Predictive performance demonstrates good generalization, reducing concerns of overfitting.
- The findings reinforce the multifactorial nature of Alzheimer’s diagnosis and the clinical importance of functional assessment.


