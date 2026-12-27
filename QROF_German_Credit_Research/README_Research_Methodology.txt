
Q-RUNG ORTHOPAIR FUZZY CRITIC-TOPSIS CREDIT RISK RESEARCH

Dataset:
UCI Statlog German Credit Data.

Input:
statlog+german+credit+data.zip

Target:
1 = Bad credit
0 = Good credit

Main method:
Q-rung orthopair fuzzy CRITIC-TOPSIS.

Default parameters:
q = 3
hesitation = 0.20

Sensitivity:
q = 2, 3, 4, 5
hesitation = 0.10, 0.20, 0.30

Validation:
Stratified 5-fold cross-validation.
Normalisation, CRITIC weights, and ideal solutions are estimated
from the training partition in each fold.

Benchmarks:
1. Conventional CRITIC-TOPSIS
2. Logistic Regression
3. Random Forest

Important methodological qualifications:
1. The dataset contains creditworthiness classes, not actual
   historical bank approval decisions.
2. TOPSIS closeness is a relative ranking score, not a calibrated
   probability of default.
3. Ordinal mappings for categorical criteria are transparent
   expert-coded proxies and require justification in the paper.
4. Sex, foreign-worker status, and age are excluded from the
   decision criteria.
5. The full-sample applicant ranking is descriptive. Use the
   out-of-fold results for performance reporting.
6. A 0.50 cut-off is a common illustrative threshold, not an
   optimised lending decision threshold.
7. This public dataset is small and historically dated. Results
   should not be interpreted as evidence of current banking
   performance or regulatory suitability.
