Employee Attrition Analysis – Testing for Confounding & Simpson’s Paradox

This project explores employee attrition (whether employees leave the company) using the popular HR Employee Attrition dataset.

The focus is not prediction, but rather to check:

Whether department confounds the link between overtime and attrition.
Whether Simpson’s Paradox appears in this HR data.
What adjusting with logistic regression changes.

We investigate whether working overtime is associated with a higher risk of attrition, and how this relationship changes once we control for department and other factors.

Objectives

Quantify Risk: Compare attrition rates between employees who do and do not work overtime.
Detect Confounding: Explore whether department effects this relationship.
Simpson’s Paradox: Test whether aggregate and department-level effects differ.
Statistical Modeling: Fit logistic regression models (aggregated vs adjusted) to estimate odds ratios.
Communicate Results: Present findings with interpretable statistics and visualizations.


Methods
1. Exploratory Analysis

Examined attrition distribution across key variables (OverTime, Department, Marital Status, Business Travel).
Calculated risk ratios and odds ratios for overtime effect.
Ran chi-square tests for independence.

2. Confounding & Simpson’s Paradox

Aggregated model (OverTime → Attrition) showed OR ≈ 3.77.
Adjusted model (OverTime + Department) gave a similar but slightly different effect (OR ≈ 3.81) showing that department barely changes it.
Stratified odds ratios (Sales 3.74, R&D 4.02, HR 2.32, not significant) all point the same way, so Simpson’s paradox does not occur here.

3. Logistic Regression

Fit using both scikit-learn and statsmodels for interpretability.
Reported coefficients, adjusted odds ratios, and confidence intervals.


 Key Results

OverTime strongly increases attrition risk:

Risk ratio = 2.9
Odds ratio = 3.8 (95% CI: 2.8 – 5.0)

Department does not meaningfully confound the effect (OR 3.77 before adjusting, 3.81 after), although baseline attrition differs between departments.

Chi-square test confirmed strong association:

χ² = 87.56, p < 0.001

Improvements / Next Steps

Add Marital Status and Business Travel as additional confounders (important drivers of attrition).
Explore interaction effects (e.g., does overtime impact singles vs married differently?).
Train predictive models (Random Forest, Gradient Boosted Trees) to benchmark feature importance.
Evaluate using ROC–AUC to measure discrimination ability in imbalanced data.
Translate findings into HR interventions (reducing overtime burden, targeted retention strategies).

libraries

Python 3.11+

pandas, numpy – data manipulation

statsmodels, scikit-learn – statistical modeling & machine learning

matplotlib, seaborn – visualization

References

IBM HR Analytics Employee Attrition Dataset (Kaggle)

Pearl, J. (2009). Causality: Models, Reasoning and Inference.

Simpson, E. H. (1951). The Interpretation of Interaction in Contingency Tables.

