Employee Attrition Analysis – Confounding & Simpson’s Paradox

This project explores employee attrition (whether employees leave the company) using the popular HR Employee Attrition dataset.

The focus is not prediction, but rather to demonstrate:

How confounders can bias relationships between variables.
How Simpson’s Paradox can emerge in real-world HR data.
Why adjusted analysis with logistic regression is necessary.

We investigate whether working overtime is associated with a higher risk of attrition, and how this relationship changes once we control for department and other factors.

Objectives

Quantify Risk: Compare attrition rates between employees who do and do not work overtime.
Detect Confounding: Explore whether department effects this relationship.
Simpson’s Paradox: Demonstrate how aggregate and adjusted effects can differ.
Statistical Modeling: Fit logistic regression models (aggregated vs adjusted) to estimate odds ratios.
Communicate Results: Present findings with interpretable statistics and visualizations.


Methods
1. Exploratory Analysis

Examined attrition distribution across key variables (OverTime, Department, Marital Status, Business Travel).
Calculated risk ratios and odds ratios for overtime effect.
Ran chi-square tests for independence.

2. Confounding & Simpson’s Paradox

Aggregated model (OverTime → Attrition) showed OR ≈ 3.77.
Adjusted model (OverTime + Department) gave a similar but slightly different effect (OR ≈ 3.81) and revealed department-specific effects.
Demonstrated how aggregated and adjusted results can diverge, illustrating Simpson’s paradox.

3. Logistic Regression

Fit using both scikit-learn and statsmodels for interpretability.
Reported coefficients, adjusted odds ratios, and confidence intervals.


 Key Results

OverTime strongly increases attrition risk:

Risk ratio = 2.9
Odds ratio = 3.8 (95% CI: 2.8 – 5.0)

Department partially confounds the effect:

Sales and R&D had different attrition baselines compared to HR.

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

