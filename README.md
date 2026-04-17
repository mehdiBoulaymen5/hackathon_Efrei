# AI-Powered Production Line Monitoring Hackathon

## Overview

Welcome to the **IoT and Industry 4.0 Hackathon Challenge** focused on **AI-powered production line monitoring**.  
This repository provides the structure, documentation, and challenge guidance for building machine learning solutions that predict **Overall Equipment Effectiveness (OEE)** from industrial IoT sensor data.

Participants are invited to explore manufacturing data, engineer features, train predictive models, and propose practical solutions that improve operational performance on production lines.

This challenge is designed to be accessible to beginners while still enabling advanced teams to experiment with sophisticated approaches in machine learning, time-series analysis, anomaly detection, and industrial analytics.

---

## Challenge Title

**Predicting Production Line Performance with IoT Sensor Data**

---

## Business Problem Statement

Modern factories rely on connected sensors and digital systems to maintain reliable, efficient production. Unplanned downtime, process instability, and environmental deviations can reduce throughput and product quality, ultimately lowering profitability.

In this challenge, participants will use industrial sensor data to predict **Overall Equipment Effectiveness (OEE)**, a key performance indicator widely used in manufacturing. The objective is not only to build a strong predictive model, but also to create insights that could support:

- predictive maintenance
- early warning systems
- production optimization
- anomaly detection
- decision support for operations teams

By forecasting OEE and understanding the drivers behind performance loss, organizations can make faster, more informed operational decisions.

---

## Industrial Context

This hackathon is grounded in the principles of **Industry 4.0**, where manufacturing systems combine:

- connected IoT sensors
- real-time data acquisition
- machine learning and analytics
- automation and intelligent monitoring
- continuous process improvement

Production equipment often produces sensor measurements such as temperature, humidity, pressure, and vibration. These indicators can reveal process drift, environmental stress, or machine degradation before visible failures occur.

The challenge simulates this real-world context by providing sensor datasets from production scenarios where participants must transform raw data into business value.

---

## Objectives

The primary objective is to **predict OEE using sensor and operational data**.

Participants are encouraged to:

1. import and understand the datasets
2. perform exploratory data analysis (EDA)
3. identify data quality issues and patterns
4. engineer meaningful features from sensor data
5. train and compare machine learning models
6. evaluate models using appropriate metrics
7. design a lightweight deployment or inference workflow
8. propose monitoring and business recommendations

---

## Repository Structure

```text
.
├── README.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── .gitignore
├── datasets/
├── docs/
│   ├── DATA_DICTIONARY.md
│   ├── FAQ.md
│   └── RESOURCES.md
├── starter_code/
├── examples/
└── submissions/
```

### Directory Purpose

| Directory | Purpose |
|---|---|
| `datasets/` | Recommended location for challenge-ready datasets or dataset references |
| `docs/` | Supporting documentation such as data dictionary, FAQ, and learning resources |
| `starter_code/` | Optional notebooks, scripts, and templates for participants |
| `examples/` | Example workflows, sample submissions, or baseline approaches |
| `submissions/` | Team deliverables and final submission packages |

---

## Datasets

The challenge references three main CSV files.

### 1. `scenario_1.csv`

This dataset contains **43,201 records** and focuses on a production scenario involving environmental and machine condition signals.

#### Expected variables
- humidity-related sensor measurements
- vibration measurements
- warning indicators
- OEE target variable

#### Typical use cases
- understanding relationships between machine vibration and performance
- detecting warning-driven degradation
- modeling OEE from environmental and operational signals

---

### 2. `scenario_4.csv`

This dataset also contains **43,201 records** and represents another production scenario with a different set of sensor signals.

#### Expected variables
- pressure
- temperature
- humidity
- OEE target variable

#### Typical use cases
- evaluating environmental impact on production effectiveness
- comparing scenario-specific feature importance
- testing generalization across multiple industrial conditions

---

### 3. `feedback_data.csv`

This dataset contains **100 labeled examples** with engineered or derived features.

#### Typical purpose
- rapid experimentation with supervised learning
- validating feature engineering ideas
- prototyping classification or regression pipelines
- comparing handcrafted features against raw-sensor approaches

---

## Dataset Summary Table

| File | Records | Focus | Likely Input Features | Target |
|---|---:|---|---|---|
| `scenario_1.csv` | 43,201 | Environment + machine behavior | humidity, vibration, warnings, timestamp-related fields | `v_oee` |
| `scenario_4.csv` | 43,201 | Environmental production conditions | pressure, temperature, humidity, timestamp-related fields | `v_oee` |
| `feedback_data.csv` | 100 | Labeled engineered examples | derived features, anomaly indicators, warning variables | label or OEE-related outcome |

> Note: exact schemas may vary slightly by file. See `docs/DATA_DICTIONARY.md` for the canonical field descriptions used throughout the challenge.

---

## Sensor Variables Documentation

The challenge may include the following variables.

| Variable | Description | Typical Interpretation |
|---|---|---|
| `v_tag_humidity` | Relative humidity measurement | Environmental operating condition |
| `v_tag_stemperature` | Sensor or system temperature | Equipment/process thermal condition |
| `v_tag_ctemperature` | Control, chamber, or contextual temperature | Additional thermal context |
| `v_vibration` | Vibration level | Indicator of mechanical stress or wear |
| `v_tag_pressure` | Pressure measurement | Ambient or process-related pressure signal |
| `v_tag_key1` | Boolean warning key | Operational warning flag |
| `v_tag_key2` | Boolean warning key | Additional warning or alert flag |
| `v_anomaly` | Boolean anomaly label | Indicates unusual operating behavior |
| `v_var_created_at` | Timestamp | Time ordering and temporal analysis |
| `v_oee` | Overall Equipment Effectiveness | Main target variable for prediction |

---

## What Is OEE?

**Overall Equipment Effectiveness (OEE)** is a standard manufacturing metric used to measure how effectively equipment is utilized.

It is typically influenced by:
- availability
- performance
- quality

In this challenge, OEE is represented on a **0 to 1 scale**:
- **> 0.80**: strong performance
- **0.60 to 0.80**: moderate performance
- **< 0.60**: performance concerns or inefficiencies

A model that predicts OEE accurately can help teams detect deterioration early and prioritize interventions.

---

## Data Quality Considerations

Industrial data is rarely perfect. Participants should carefully assess data quality before modeling.

### Recommended checks
- missing values
- duplicated rows
- outliers and sensor spikes
- timestamp consistency
- invalid sensor ranges
- warning imbalance
- target distribution skew
- scenario drift between datasets

### Example questions
- Are abnormal vibration values associated with lower OEE?
- Are warning flags sparse but high impact?
- Are there periods of unstable temperature or humidity?
- Is the target variable evenly distributed across operating conditions?
- Do scenario-specific models perform better than a unified model?

### Good practice
- document assumptions
- justify preprocessing choices
- avoid data leakage
- validate feature engineering rigorously
- separate training and evaluation correctly

---

## Technical Requirements

Participants are free to choose their preferred tools, but a typical stack may include Python and common data science libraries.

### Recommended environment
- Python 3.10+
- Jupyter Notebook or VS Code
- Git and GitHub

### Recommended libraries
```bash
pandas
numpy
matplotlib
seaborn
scikit-learn
xgboost
lightgbm
plotly
scipy
statsmodels
joblib
fastapi
streamlit
```

### Example installation
```bash
python -m venv .venv
source .venv/bin/activate
pip install pandas numpy matplotlib seaborn scikit-learn xgboost lightgbm plotly scipy statsmodels joblib fastapi streamlit
```

---

## Evaluation Criteria

Submissions should balance technical performance with practical relevance.

| Criterion | Description |
|---|---|
| Model performance | Accuracy of OEE prediction using suitable regression or classification metrics |
| Feature engineering | Quality, originality, and relevance of engineered features |
| Exploratory analysis | Depth of understanding of sensor behavior, anomalies, and operating conditions |
| Code quality | Readability, organization, reproducibility, and documentation |
| Deployment approach | Feasibility of turning the model into a usable monitoring tool |
| Monitoring strategy | Ability to observe drift, degradation, and model health over time |
| Business impact | Clarity of recommendations for manufacturing operations and maintenance |

### Suggested metrics
Depending on formulation, teams may use:

#### Regression
- MAE
- RMSE
- R²

#### Classification or threshold-based framing
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

#### Operational value
- interpretability
- alert usefulness
- deployment simplicity
- actionability for line operators

---

## Submission Guidelines

Each team should prepare a submission package in the `submissions/` directory or according to organizer instructions.

### Recommended submission contents
- project summary
- approach overview
- data preparation steps
- EDA findings
- feature engineering description
- model training and evaluation results
- deployment concept or demo
- monitoring plan
- business recommendations
- source code or notebook
- requirements file
- presentation slides if requested

### Recommended file structure for teams
```text
submissions/team_name/
├── README.md
├── notebook.ipynb
├── src/
├── models/
├── requirements.txt
└── presentation.pdf
```

### Best practices
- keep results reproducible
- explain assumptions clearly
- include instructions to run your work
- highlight trade-offs between accuracy and usability
- focus on industrial value, not only model complexity

---

## Timeline Structure

The challenge is organized around **6 compulsory tasks**.

| Task | Description | Expected Output |
|---|---|---|
| 1. Data Import | Load and validate all datasets | Clean import pipeline and schema checks |
| 2. Exploratory Data Analysis | Understand distributions, relationships, and anomalies | Charts, summaries, and insights |
| 3. Feature Engineering | Create useful predictors from raw measurements | New features with rationale |
| 4. Model Training | Train, tune, and compare candidate models | Baseline and optimized model results |
| 5. Deployment | Propose a lightweight inference interface or API | Demo app, endpoint, or batch scoring workflow |
| 6. Monitoring | Define how model and data quality will be tracked over time | Monitoring plan, alerts, and retraining triggers |

---

## Getting Started

### 1. Clone the repository
```bash
git clone <repository-url>
cd <repository-folder>
```

### 2. Review the documentation
Start with:
- `README.md`
- `docs/DATA_DICTIONARY.md`
- `docs/FAQ.md`
- `docs/RESOURCES.md`

### 3. Prepare your environment
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

> If a `requirements.txt` file is not provided yet, install the libraries listed in the Technical Requirements section.

### 4. Explore the data
Suggested first steps:
```python
import pandas as pd

df1 = pd.read_csv("Dataset/scenario_1.csv")
df4 = pd.read_csv("Dataset/scenario_4.csv")
feedback = pd.read_csv("Dataset/feedback_data.csv")

print(df1.head())
print(df4.head())
print(feedback.head())
```

### 5. Build a baseline
A strong beginner workflow is:
1. inspect columns
2. handle missing values
3. split train/test
4. fit a baseline model
5. evaluate performance
6. iterate with feature engineering

---

## Example Challenge Questions

Participants may explore questions such as:

- Which sensor variables are most predictive of OEE?
- Does vibration provide an early signal of performance degradation?
- How do warning flags affect production outcomes?
- Are scenario-specific models better than one global model?
- Can anomalies be used to improve predictive maintenance strategies?
- Which features are most actionable for factory operators?

---

## Innovation Opportunities

Participants are encouraged to go beyond standard regression pipelines and explore:

- anomaly-aware models
- time-window feature engineering
- rolling statistics
- explainable AI
- digital dashboard prototypes
- maintenance recommendation engines
- threshold-based alert systems
- simulation of operational interventions

The challenge rewards both technical quality and industrial relevance.

---

## Suggested Baseline Workflow

```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestRegressor
from sklearn.metrics import mean_absolute_error

df = pd.read_csv("Dataset/scenario_1.csv")

target = "v_oee"
features = [c for c in df.columns if c != target]

X = df[features]
y = df[target]

X = pd.get_dummies(X, drop_first=True)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

model = RandomForestRegressor(random_state=42)
model.fit(X_train, y_train)

preds = model.predict(X_test)
print("MAE:", mean_absolute_error(y_test, preds))
```

---

## Recommended Team Deliverables

| Deliverable | Description |
|---|---|
| Technical notebook | Reproducible EDA, modeling, and evaluation |
| Executive summary | Clear explanation of business value |
| Model artifact | Serialized model or reproducible training pipeline |
| Deployment prototype | Optional dashboard, API, or scoring script |
| Monitoring plan | How the solution would be maintained over time |

---

## Resources

Useful references are collected in:
- `docs/RESOURCES.md`

Suggested topics include:
- Industry 4.0 fundamentals
- predictive maintenance
- IoT analytics
- time-series feature engineering
- machine learning evaluation
- model deployment and monitoring

---

## Support and Questions

Before reaching out for support:
1. review `docs/FAQ.md`
2. verify data assumptions in `docs/DATA_DICTIONARY.md`
3. document your issue clearly and reproducibly

---

## Final Note

This hackathon is an opportunity to combine **data science**, **industrial engineering insight**, and **AI innovation** to solve a realistic manufacturing challenge.

Build solutions that are:
- technically sound
- easy to explain
- operationally useful
- scalable in a real factory environment

Good luck, and innovate boldly.