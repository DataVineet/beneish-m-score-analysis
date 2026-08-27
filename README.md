# Beneish M-Score and Machine Learning: Earnings Manipulation Detection in the Vietnamese Market

An empirical study evaluating whether machine learning models can replicate or improve upon the Beneish M-Score model for non-financial firms listed on Vietnamese stock exchanges from 2018–2022.

## Overview

This project investigates whether machine learning models can replicate or improve upon the **Beneish M-Score** model when applied to non-financial firms listed on Vietnamese stock exchanges during 2018–2022.

The Beneish M-Score, originally developed by Beneish (1999) using U.S. firms subject to SEC enforcement actions, is a widely adopted formula-based screening tool for identifying companies with characteristics associated with potential earnings manipulation.

Four classification models are evaluated using the eight financial ratios that constitute the Beneish M-Score:

- Logistic Regression
- Random Forest
- XGBoost
- Support Vector Machine (SVM)

The project also incorporates exploratory data analysis, feature engineering, temporal validation, econometric analysis, multicollinearity assessment, and SHAP-based explainability.

> **Important methodological caveat:** The classification labels are derived from the Beneish M-Score, while the M-Score itself is calculated from the same financial ratios supplied to the machine learning models. This creates a circular relationship between features and labels. Therefore, the machine learning models should be interpreted primarily as learning or reproducing the Beneish classification rule rather than independently detecting confirmed accounting fraud.

## Research Question

> **Can machine learning models replicate or improve upon the classification behavior of the Beneish M-Score when applied to Vietnamese non-financial firms?**

The project also investigates:

- Which Beneish ratios contribute most strongly to the classification?
- How do Logistic Regression, Random Forest, XGBoost, and SVM compare?
- Does the linear structure of the Beneish model translate effectively to Logistic Regression?
- How well do the models generalize to a future time period?
- Which financial ratios are most influential according to SHAP?
- How does winsorization affect the relationship between financial ratios and Beneish-derived labels?

## Dataset

The final dataset contains:

- **263 firm-year observations** after deduplication
- **103 non-financial companies**
- Fiscal years **2018–2022**
- Three Vietnamese stock exchanges:
  - **HOSE** — Ho Chi Minh Stock Exchange
  - **HNX** — Hanoi Stock Exchange
  - **UPCOM** — Unlisted Public Company Market

The panel is unbalanced, with approximately 170 observations in 2018–2019 and approximately 30 observations in each of 2020–2022.

### Features

| Feature | Description |
|---|---|
| DSRI | Days' Sales in Receivable Index |
| GMI | Gross Margin Index |
| AQI | Asset Quality Index |
| SGI | Sales Growth Index |
| DEPI | Depreciation Index |
| SGAI | Sales, General & Administrative Expenses Index |
| TATA | Total Accruals to Total Assets |
| LVGI | Leverage Index |

The target classification is derived using the traditional Beneish M-Score threshold of **−2.22**.

## Beneish M-Score

The standard eight-variable Beneish M-Score used in this project is:

$$
M = -4.84 + 0.920(DSRI) + 0.528(GMI) + 0.404(AQI) + 0.892(SGI) + 0.115(DEPI) - 0.172(SGAI) + 4.679(TATA) - 0.327(LVGI)
$$

The traditional screening threshold is:

```text
M-Score > -2.22  →  Likely earnings manipulation
M-Score ≤ -2.22  →  Unlikely earnings manipulation
```

The threshold is used to construct the classification target for the machine learning experiments.

> **Note:** The M-Score is a screening indicator, not definitive evidence that a company has committed accounting fraud or financial misconduct.

## Key Results

### Model Performance

The models were evaluated using both cross-validation and a temporal holdout strategy.

For temporal validation, the models were trained on observations from **2018–2021** and evaluated on the **2022 holdout set containing 30 observations**.

### SVM

SVM achieved the strongest test-set performance:

- **ROC-AUC: 0.917**
- **F1 Score: 0.769**

### Logistic Regression

Logistic Regression achieved competitive temporal test performance:

- **ROC-AUC: 0.889**

It also achieved the strongest 5-fold cross-validation performance:

- **ROC-AUC: 0.938**

This result is consistent with the relatively structured and approximately linear nature of the Beneish scoring framework.

### Feature Importance

**TATA (Total Accruals to Total Assets)** was consistently identified as one of the most important variables across:

- Beneish model coefficients
- Logistic Regression coefficients
- SHAP feature importance

### Effect of Winsorization

Winsorization at the **1st and 99th percentiles** alters the deterministic feature-label relationship present in the original data.

The resulting error rates of approximately **10–27%** indicate that extreme observations contribute substantially to the original deterministic relationship and reveal classification ambiguity near the traditional **−2.22 threshold**.

## Methodology

The project follows a structured data science and econometric workflow.

### 1. Exploratory Data Analysis

The dataset is investigated through:

- Distribution analysis
- Class distribution analysis
- Feature-level comparisons
- Correlation analysis
- Temporal patterns
- Exchange-level patterns
- Outlier analysis

### 2. Data Preprocessing

The preprocessing pipeline includes:

#### Winsorization

Extreme values are controlled using winsorization at the:

- 1st percentile
- 99th percentile

#### Feature Engineering

The analysis also investigates interaction terms:

- **DSRI × SGI**
- **TATA × AQI**

#### Standardization

Features are standardized for models that require comparable feature scales. Preprocessing parameters are fitted using training data only to reduce the risk of information leakage.

### 3. Temporal Validation

A temporal validation strategy is used rather than relying solely on a random train-test split.

```text
Training Period: 2018–2021
Testing Period:  2022
```

The 2022 holdout contains **30 observations**.

### 4. Machine Learning Models

Four classification algorithms are evaluated:

- Logistic Regression
- Random Forest
- XGBoost
- Support Vector Machine

Class-weight balancing is used to account for class imbalance.

### 5. Econometric Analysis

The project supplements machine learning with econometric analysis, including:

- Logistic Regression coefficient interpretation
- Direction and magnitude of feature effects
- Variance Inflation Factor (VIF)
- Multicollinearity assessment

### 6. Explainable AI

**SHAP (SHapley Additive exPlanations)** is used to interpret the XGBoost model.

The analysis examines:

- Global feature importance
- Feature contribution magnitude
- Direction of feature effects
- Observation-level explanations

## M-Score Calculator

The repository includes a standalone **Beneish M-Score calculator**:

`Mscore_Calc.ipynb`

The calculator accepts the eight Beneish ratios:

- DSRI
- GMI
- AQI
- SGI
- DEPI
- SGAI
- TATA
- LVGI

It calculates the corresponding eight-variable Beneish M-Score and compares the result against the traditional **−2.22 threshold**.

```text
Enter Beneish Ratios
        ↓
Calculate M-Score
        ↓
Compare with −2.22
        ↓
Display Screening Interpretation
```

The calculator is intended for educational and analytical purposes and should not be treated as a definitive fraud-detection system.

## Repository Structure

```text
beneish-mscore-ml/
│
├── figures/
│   └── Generated visualisations
│
├── notebook.ipynb
│   └── Main analysis notebook without executed outputs
│
├── executed_notebook.ipynb
│   └── Main analysis notebook with outputs
│
├── Mscore_Calc.ipynb
│   └── Standalone Beneish M-Score calculator
│
├── m-score_data.xlsx
│   └── Project dataset
│
├── Evaluating_the_Beneish_M_Score_Model.pdf
│   └── Full project report
│
├── report.tex
│   └── LaTeX source for the project report
│
├── requirements.txt
│   └── Python dependencies
│
├── README.md
│   └── Project documentation
│
└── .gitignore
    └── Files excluded from version control
```

## Technologies and Tools

### Programming Language

- Python

### Data Analysis

- Pandas
- NumPy

### Data Visualization

- Matplotlib
- Seaborn

### Machine Learning

- Scikit-learn
- XGBoost

### Explainable AI

- SHAP

### Development Environment

- Jupyter Notebook
- VS Code
- Python Virtual Environment

## Installation

### 1. Clone the Repository

```bash
git clone <YOUR-GITHUB-REPOSITORY-URL>
cd <YOUR-REPOSITORY-NAME>
```

### 2. Create a Virtual Environment

For Windows:

```powershell
python -m venv .venv
```

Activate the environment:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Install the Jupyter Kernel

```powershell
pip install ipykernel
python -m ipykernel install --user --name beneish-mscore --display-name "Python (Beneish M-Score)"
```

## Running the Project

### Main Analysis Notebook

Open:

`notebook.ipynb`

Select the **Python (Beneish M-Score)** kernel and execute the notebook.

The notebook contains:

- Data loading
- Exploratory data analysis
- Data preprocessing
- Feature engineering
- Model training
- Model evaluation
- Econometric analysis
- SHAP analysis
- Visualizations

### Executed Notebook

An executed version of the main notebook is also provided:

`executed_notebook.ipynb`

This version contains the generated outputs and visualizations, allowing the analysis and results to be inspected without executing the notebook from scratch.

### M-Score Calculator

Open:

`Mscore_Calc.ipynb`

Enter the eight Beneish ratios and execute the notebook to calculate and interpret the M-Score.

## Reproducibility

The repository contains:

- Source analysis notebook
- Executed analysis notebook
- Project dataset
- Python dependency list
- Generated visualizations
- Standalone M-Score calculator
- Full project report
- LaTeX report source

A dedicated Python virtual environment can be created using the installation instructions above.

## Limitations

### 1. Feature–Label Circularity

The target labels are derived directly from the Beneish M-Score, while the M-Score itself is calculated from the same eight financial ratios supplied as machine learning features.

Therefore, strong predictive performance does **not** demonstrate independent detection of accounting fraud. The results primarily demonstrate how effectively different machine learning models can reproduce the classification behavior encoded by the Beneish framework.

### 2. Small Sample Size

The final dataset contains:

- **263 firm-year observations**
- **103 companies**
- **30 observations in the 2022 test set**

The relatively small temporal test set means that performance estimates should be interpreted cautiously.

### 3. No Independent Fraud or Restatement Labels

The dataset does not contain independent ground-truth labels based on:

- Confirmed accounting fraud
- Financial restatements
- Regulatory enforcement actions
- Court findings

Consequently, a company classified as a potential manipulator cannot be assumed to have committed accounting fraud.

### 4. Original Model Context

The Beneish model was originally developed using historical U.S. companies and a different economic and regulatory environment.

Applying the model to Vietnamese firms during 2018–2022 introduces differences in accounting practices, regulation, market structure, economic conditions, and corporate reporting behavior.

### 5. Temporal Data Imbalance

The dataset contains substantially more observations in 2018–2019 than in later years, which may affect model training and the stability of performance estimates.

## Future Work

Potential extensions include:

- Incorporating independently verified fraud labels
- Incorporating financial restatement data
- Expanding the dataset across more years
- Increasing the number of companies and observations
- Comparing Vietnamese results with other emerging markets
- Evaluating alternative classification thresholds
- Incorporating additional financial and non-financial indicators
- Testing advanced ensemble learning approaches
- Investigating concept drift across different economic periods
- Evaluating model calibration and probability estimates
- Developing an interactive financial-statement screening application
- Integrating an explainable AI reporting layer

## Conclusion

This project evaluates the ability of machine learning models to reproduce the classification behavior of the Beneish M-Score using Vietnamese non-financial firms.

The results demonstrate that multiple machine learning approaches can achieve strong predictive performance against the Beneish-derived classification target.

SVM achieved a **test ROC-AUC of 0.917** and **F1 Score of 0.769**, while Logistic Regression achieved a **5-fold cross-validation ROC-AUC of 0.938** and a **temporal test ROC-AUC of 0.889**.

However, these results must be interpreted within the project's central methodological limitation: the target labels are derived from the same financial ratios supplied to the models.

Therefore, the findings should be viewed primarily as an investigation of **machine learning approximation and interpretation of the Beneish framework**, rather than evidence that the models independently detect accounting fraud.

## Authors

### Vineet Yadav

M.Sc. Computer Science (Big Data Analytics)  
Central University of Rajasthan

### Yash Verma

M.Sc. Computer Science (Big Data Analytics)  
Central University of Rajasthan

### Academic Context

**Course:** Econometrics and Finance (6.0MBD09)  
**Instructor:** Dr. Bhavna Saini

## Disclaimer

This project is intended for **academic, educational, and research purposes**.

The Beneish M-Score and the machine learning models implemented in this repository should not be interpreted as definitive evidence of accounting fraud, financial misconduct, or financial advice.

A company receiving an M-Score above the traditional −2.22 threshold represents a **screening signal that may warrant further investigation**. It does not establish that earnings manipulation or fraud has occurred.