# Q-Rung Orthopair Fuzzy CRITIC-TOPSIS Framework for Credit Risk Assessment

## Overview

This repository contains the research materials, experimental outputs, and computational resources for the study:

**A Q-Rung Orthopair Fuzzy CRITIC-TOPSIS Framework for Explainable Credit Risk Assessment: Evidence from the German Credit Dataset**

The study investigates the application of a Q-Rung Orthopair Fuzzy (Q-ROF) decision-making framework integrated with CRITIC-based objective weighting and TOPSIS ranking for credit risk assessment. The proposed approach is evaluated using the Statlog German Credit dataset and compared with conventional CRITIC-TOPSIS and supervised machine-learning classifiers.

## Research Objectives

The study aims to:

1. Develop an integrated Q-ROF CRITIC-TOPSIS framework for credit risk assessment.
2. Determine objective criterion weights using the CRITIC method.
3. Generate applicant risk rankings through the TOPSIS procedure.
4. Evaluate predictive discrimination using ROC-AUC and PR-AUC.
5. Compare the proposed framework with conventional CRITIC-TOPSIS, Logistic Regression, and Random Forest.
6. Examine the sensitivity of the framework to different Q-rung and hesitation parameter configurations.

## Dataset

The study uses the **Statlog (German Credit Data)** dataset obtained from the UCI Machine Learning Repository.

- Dataset observations: 1,000 applicants
- Good-credit observations: 700
- Bad-credit observations: 300
- Dataset source: [UCI Machine Learning Repository – German Credit Data](https://archive.ics.uci.edu/dataset/144/statlog+german+credit+data)
- Dataset DOI: [https://doi.org/10.24432/C5NC77](https://doi.org/10.24432/C5NC77)

The dataset contains applicant characteristics relating to credit history, checking-account status, savings, employment, loan duration, credit amount, installment commitment, residence, existing credits, and dependents.

## Methodological Framework

The proposed framework integrates the following procedures:

1. **Data preparation:** Processing and transformation of the German Credit dataset.
2. **Criterion specification:** Identification of assessment criteria, their directions, and operational definitions.
3. **CRITIC weighting:** Calculation of objective criterion weights based on variability and inter-criterion correlation.
4. **Q-ROF modelling:** Representation of decision information using membership and non-membership degrees subject to the Q-rung orthopair constraint.
5. **TOPSIS ranking:** Evaluation of alternatives relative to positive and negative ideal solutions.
6. **Predictive evaluation:** Assessment using out-of-fold predictions and ROC-AUC and PR-AUC metrics.
7. **Comparative analysis:** Comparison with conventional CRITIC-TOPSIS, Logistic Regression, and Random Forest.
8. **Sensitivity analysis:** Examination of alternative Q-rung and hesitation parameter settings.

## Repository Contents

The repository includes the following research resources:

| Resource | Description |
|---|---|
| `loan_approval.ipynb` | Python notebook containing the computational workflow |
| `QROF_German_Credit_Research/` | Research output and supplementary materials |
| `QROF_German_Credit_Research.zip` | Compressed research archive |
| CSV files | Experimental results, evaluation outputs, and applicant-level records |
| Excel workbook | Consolidated experimental results |
| JSON file | Saved experimental parameters |
| Joblib object | Persisted Python model object |
| PNG figures | Visual representations of the experimental findings |

## Experimental Evaluation

The framework is evaluated using stratified five-fold cross-validation. Out-of-fold risk scores are used for predictive performance assessment to ensure that each evaluated observation receives a prediction from a model that was not trained on that observation.

The principal evaluation measures include:

- Receiver Operating Characteristic – Area Under the Curve (ROC-AUC)
- Precision-Recall Area Under the Curve (PR-AUC)
- Accuracy
- F1-score

The full-sample applicant ranking is intended for descriptive interpretation and is not used as a substitute for out-of-fold predictive evaluation.

## Reproducibility and Data Integrity

The raw dataset is publicly available through the UCI Machine Learning Repository. The research archive provides the saved experimental outputs, model object, parameter information, and figures.

The integrity of the raw dataset can be independently checked using its SHA-256 checksum:

**File:** `german.data`

**SHA-256:**
```text
b21f3d81db8071257d5ff1deaeba1fd4303b62712e6fcc9715c7a86202cb5871
```

Additional archive checksums:

| File | SHA-256 |
|---|---|
| `statlog+german+credit+data.zip` | `e12d9d5def6845c0622634a1cd2ab87fa470668c4298f1ec52a4e403376a435b` |
| `QROF_German_Credit_Research.zip` | `83343adaea0ba6562a0c7433b6b6d6388507b4b98a0604792c0e8c43066ace49` |

These checksums can be used to verify the integrity of the corresponding files.

## Software and Libraries

The computational workflow uses Python. The research materials are consistent with the use of the following libraries:

- pandas
- NumPy
- scikit-learn
- SciPy
- Matplotlib
- Joblib

Exact package versions and dependency specifications should be taken from the executable research environment when available.

## Citation

If you use this repository or its research materials, please cite the associated research work:

Bhattacharjee, S. (Year). *A Q-Rung Orthopair Fuzzy CRITIC-TOPSIS Framework for Explainable Credit Risk Assessment: Evidence from the German Credit Dataset*. [Publication details to be added].

## Data Availability

The Statlog German Credit dataset is publicly available through the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/144/statlog+german+credit+data). The Python notebook, experimental outputs, supplementary files, and figures are available in this repository:

**https://github.com/sandeepbitmba/Qrungloan**

## License

The original German Credit dataset remains subject to its original source and distribution terms. The research code and supplementary materials are provided for academic research, verification, and reproducibility.

## Author

**Sandeep Bhattacharjee**  


GitHub: https://github.com/sandeepbitmba

ORCID: https://orcid.org/0000-0002-6686-3947
