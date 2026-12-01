**Language:** English | [Português](README_PT_BR.md)

#  Industrial Dimensional Quality — Sensor-Based Classification

## 1. Project Overview

This project explores the application of Data Science and Machine Learning to industrial dimensional quality analysis.

Using data from 129 industrial sensors, the project investigates patterns associated with dimensional measurements and develops a classification model to support quality analysis and risk assessment.

The solution was developed as an analytical Minimum Viable Product (MVP), connecting machine learning techniques with industrial decision-making and continuous improvement.

## 2. Business Problem

In the manufacturing process, dimensional measurements become available only 80 minutes after production.

This delay limits the ability of quality and production teams to identify potentially unfavorable process conditions at an early stage.

The project investigates whether industrial sensor data can provide useful information before dimensional inspection results become available.

### Target Audience

- **Quality Assurance:** process investigation, inspection prioritization, and continuous improvement.
- **Production Management:** quality indicator analysis, production risk assessment, and data-driven decision-making.

## 3. Project Objectives

- Analyze industrial sensor data and dimensional measurements.
- Address the temporal delay between production and dimensional inspection.
- Develop and compare machine learning classification models.
- Identify the most relevant sensors for model predictions.
- Support the prioritization of technical investigations.
- Establish a foundation for future industrial monitoring solutions.

## 4. Dataset Description

| Attribute | Description |
|---|---|
| Sensor variables | 129 |
| Sensor identifiers | v1 to v129 |
| Data frequency | 10 minutes |
| Dimensional measurement delay | 80 minutes |
| File format | Parquet |
| Modeling task | Binary classification |

The dimensional variable was aligned with the production timeline using an eight-row shift, based on the 10-minute recording interval.

### Target Variable Engineering

The dimensional measurements were segmented using quartiles:

| Class | Definition |
|---|---|
| OK | Lower 25% of dimensional measurements |
| REINSPECT | Intermediate 50% |
| NOT_OK | Upper 25% of dimensional measurements |

Only the OK and NOT_OK groups were included in the classification models.

**Important:** these classes represent statistical groupings within the dataset rather than validated industrial acceptance or rejection specifications.

## 5. Methodology

The analytical workflow consists of the following stages:

1. Data loading and structural inspection.
2. Missing value analysis and data preparation.
3. Timestamp preparation and temporal alignment.
4. Exploratory Data Analysis (EDA).
5. Target variable engineering.
6. Feature selection and dataset preparation.
7. Training and test dataset splitting.
8. Baseline model training.
9. Random Forest model training and evaluation.
10. Feature importance and Pareto analysis.
11. Final model export.

### Machine Learning Models

**Logistic Regression — Baseline Model**

Used as an initial reference to evaluate classification performance.

**Random Forest — Final Model**

Selected for its ability to capture nonlinear patterns and interactions between industrial sensor variables.

Model configuration:

```python
rf = RandomForestClassifier(
    n_estimators=300,
    random_state=42,
    n_jobs=-1
)
```

## 6. Model Performance

The models were evaluated using a test dataset containing 143 observations.

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 61% | 61% |
| Recall — NOT_OK | 49% | **72%** |
| ROC-AUC | 0.667 | **0.721** |
| Macro F1-score | 0.60 | 0.60 |

### Random Forest Classification Report

| Class | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| NOT_OK | 0.59 | 0.72 | 0.65 | 72 |
| OK | 0.64 | 0.49 | 0.56 | 71 |

Although both models achieved similar accuracy, Random Forest demonstrated better discrimination between classes and higher recall for the NOT_OK group.

The model correctly identified approximately 72% of the NOT_OK observations in the test dataset.

These results indicate potential for quality analysis and inspection prioritization. However, further improvements and operational validation are required.

## 7. Feature Importance and Pareto Analysis

Random Forest feature importance was used to investigate the relative contribution of industrial sensors to model predictions.

The Pareto analysis indicated that approximately 45% of the sensors accounted for 80% of the total model feature importance.

This finding provides an analytical starting point for prioritizing technical investigations.

### Business Interpretation

Rather than investigating all 129 sensors with the same level of attention, quality and production teams could initially focus on variables identified as more relevant by the model.

Potential benefits include:

- More focused technical investigations.
- Better prioritization of analytical resources.
- Support for process improvement initiatives.
- Improved collaboration between quality and production teams.

Feature importance does not establish causality or justify removing sensors from the production process without further engineering validation.

## 8. Business Value

The proposed MVP aims to connect industrial data with business decision-making.

Potential applications include:

- Early assessment of unfavorable process conditions.
- Prioritization of dimensional inspections.
- Investigation of process deviations.
- Support for continuous improvement.
- Data-driven quality management.

These benefits represent potential applications rather than measured operational improvements.

No financial savings or reductions in industrial defects have been quantified at this stage.

## 9. Project Limitations

The current solution is an analytical prototype and has not been validated in a live industrial environment.

Key limitations include:

- Moderate classification performance.
- Approximately 28% of NOT_OK observations were not identified by the model.
- Target classes are based on statistical quartiles rather than engineering specifications.
- REINSPECT observations were excluded from model training and evaluation.
- Feature importance does not imply causality.
- The Logistic Regression baseline presented a convergence warning.
- Additional temporal validation and preprocessing audits are required to assess generalization and potential data leakage.

The model should not be used for automated product rejection or production interruption without further validation.

## 10. Repository Structure

```text
xyz_quality_case/
│
├── data/
│   └── case.parquet
│
├── notebook_case_industry.ipynb
├── model_classifier.pkl
├── requirements.txt
├── README.md
└── .gitignore
```

The dataset and trained model may be excluded from the public repository due to confidentiality or distribution restrictions.

The trained model can be regenerated by executing the notebook with the authorized dataset.

## 11. Installation and Usage

### Prerequisites

- Python 3.12
- Jupyter Notebook or Visual Studio Code
- Access to the authorized industrial dataset

### Step 1 — Create a Virtual Environment

```bash
python -m venv .venv
```

Windows — PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Windows — Command Prompt:

```bash
.venv\Scripts\activate.bat
```

Linux / macOS:

```bash
source .venv/bin/activate
```

### Step 2 — Install Dependencies

```bash
python -m pip install -r requirements.txt
```

Alternatively, install the required packages manually:

```bash
python -m pip install pandas numpy matplotlib seaborn scikit-learn joblib pyarrow jupyter
```

### Step 3 — Prepare the Dataset

Place the authorized dataset in the following directory:

```text
data/case.parquet
```

The notebook expects this relative file path.

### Step 4 — Run the Notebook

From the project root directory, execute:

```bash
jupyter notebook
```

Open:

```text
notebook_case_industry.ipynb
```

Execute all cells sequentially.

Alternatively, open the notebook in Visual Studio Code and select the appropriate Python environment.

## 12. Model Export

The final Random Forest classifier is exported as:

```text
model_classifier.pkl
```

After executing the notebook, the model can be loaded using:

```python
import joblib

# Load the trained classifier
model = joblib.load("model_classifier.pkl")

# Generate class probabilities
predictions = model.predict_proba(X_test.head(5))

print(predictions)
```

This example assumes that `X_test` has already been created by the notebook.

New prediction data must follow the same feature structure, column order, and preprocessing requirements used during training.

Only load serialized model files from trusted sources.

## 13. Future Improvements

The following developments are proposed for future versions:

- Improve preprocessing and model performance.
- Implement machine learning pipelines.
- Evaluate hyperparameter optimization.
- Perform temporal validation using new production data.
- Evaluate classification thresholds based on industrial risk.
- Develop a Streamlit interface for batch predictions.
- Implement a SQLite database for historical prediction records.
- Compare predictions with actual dimensional measurements.
- Develop monitoring dashboards and risk alerts.
- Validate the solution with quality and production specialists.

### Proposed Evolution

```text
Industrial Sensor Data
          |
          v
Data Validation and Preprocessing
          |
          v
Machine Learning Model
          |
          v
Prediction History and Database
          |
          v
Monitoring Dashboard
          |
          v
Risk Alerts and Decision Support
```

This architecture represents a proposed future implementation.

## 14. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- PyArrow
- Jupyter Notebook
- Visual Studio Code

## 15. Academic Context

This project was developed as an industrial Data Science case study and presented as part of the MBA in Big Data and Competitive Intelligence at Faculdade Descomplica.

## 16. Conclusion

This project demonstrates how Machine Learning and industrial sensor analysis can contribute to dimensional quality assessment and technical investigation.

Although the current model requires further improvements, the analytical workflow establishes a foundation for future industrial monitoring and decision-support applications.

**The ultimate objective is to transform industrial data into actionable information for more informed quality decisions.**