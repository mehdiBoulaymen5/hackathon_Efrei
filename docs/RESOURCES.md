# Resources

This document provides curated learning resources for participants in the **AI-Powered Production Line Monitoring Hackathon**.

The goal is to help teams strengthen both the **technical** and **industrial** sides of their solution.

---

## How to Use This Page

You do not need to read everything before starting. A practical approach is:

1. review the Industry 4.0 and IoT sections for context
2. study predictive maintenance concepts
3. learn or review time-series and feature engineering techniques
4. use machine learning resources to improve modeling and evaluation
5. revisit deployment and monitoring topics when building your prototype

---

## 1. Industry 4.0 Concepts

Industry 4.0 refers to the digital transformation of manufacturing through connected devices, automation, analytics, and intelligent decision-making.

### Recommended resources
- World Economic Forum – Advanced manufacturing and Industry 4.0 topic pages  
  https://www.weforum.org/topics/advanced-manufacturing-and-production/

- McKinsey – Manufacturing and Industry 4.0 insights  
  https://www.mckinsey.com/capabilities/operations/our-insights

- Deloitte Insights – Smart factory and Industry 4.0 articles  
  https://www2.deloitte.com/us/en/insights/focus/industry-4-0.html

- European Commission – Digital transformation and industrial innovation resources  
  https://digital-strategy.ec.europa.eu/

### Key ideas to understand
- cyber-physical systems
- connected assets
- digital twins
- real-time monitoring
- data-driven optimization
- operational resilience

---

## 2. IoT in Manufacturing

Industrial IoT (IIoT) connects sensors, machines, and software systems to produce real-time insights about operations.

### Recommended resources
- Microsoft Learn – Introduction to IoT concepts  
  https://learn.microsoft.com/training/modules/introduction-to-iot/

- AWS – What is Industrial IoT?  
  https://aws.amazon.com/what-is/iot/industrial-iot/

- Intel – Industrial IoT overview and manufacturing use cases  
  https://www.intel.com/content/www/us/en/internet-of-things/overview.html

- Siemens insights – Industrial IoT and smart manufacturing content  
  https://www.siemens.com/global/en/products/automation/topic-areas/industrial-iot.html

### Topics worth exploring
- sensor telemetry
- machine data acquisition
- edge vs. cloud processing
- industrial protocols
- event-driven monitoring
- alert management

---

## 3. Predictive Maintenance

Predictive maintenance uses operational data to anticipate failures or performance loss before severe disruption occurs.

### Recommended resources
- IBM Research / industry-neutral concepts can be supplemented by broader predictive maintenance reading, but remain focused on general principles
- Wikipedia – Predictive maintenance overview  
  https://en.wikipedia.org/wiki/Predictive_maintenance

- U.S. Department of Energy – Operations and maintenance best-practice references  
  https://www.energy.gov/eere/femp/operations-maintenance-best-practices-guide-releasing-jump

- SAS – Predictive maintenance overview  
  https://www.sas.com/en_us/insights/analytics/predictive-maintenance.html

- MathWorks – Predictive maintenance examples and workflows  
  https://www.mathworks.com/solutions/predictive-maintenance.html

### Concepts to study
- failure precursors
- condition-based monitoring
- anomaly detection
- degradation patterns
- maintenance prioritization
- cost of false positives vs. false negatives

---

## 4. Time-Series Analysis

Many industrial datasets are recorded over time, making time-series thinking essential even when the final model is tabular.

### Recommended resources
- Hyndman & Athanasopoulos – Forecasting: Principles and Practice  
  https://otexts.com/fpp3/

- Google Machine Learning Education – Data preparation and feature engineering concepts  
  https://developers.google.com/machine-learning

- scikit-learn user guide  
  https://scikit-learn.org/stable/user_guide.html

- pandas documentation – time series / date functionality  
  https://pandas.pydata.org/docs/user_guide/timeseries.html

- statsmodels documentation  
  https://www.statsmodels.org/stable/index.html

### Topics to study
- lags and leads
- rolling statistics
- trend and seasonality
- change-point detection
- time-aware train/test splitting
- temporal leakage prevention

---

## 5. Machine Learning Resources

These resources support model development, tuning, and evaluation.

### Core learning resources
- scikit-learn tutorials and user guide  
  https://scikit-learn.org/stable/tutorial/index.html

- Kaggle Learn – Intro to machine learning, feature engineering, and model validation  
  https://www.kaggle.com/learn

- XGBoost documentation  
  https://xgboost.readthedocs.io/

- LightGBM documentation  
  https://lightgbm.readthedocs.io/

- PyTorch tutorials  
  https://pytorch.org/tutorials/

### Topics to review
- regression metrics
- classification metrics
- cross-validation
- feature importance
- hyperparameter tuning
- ensemble methods

---

## 6. Exploratory Data Analysis and Visualization

Strong visual analysis often reveals quality issues and modeling opportunities early.

### Recommended resources
- seaborn documentation  
  https://seaborn.pydata.org/

- matplotlib documentation  
  https://matplotlib.org/stable/users/index.html

- Plotly Python documentation  
  https://plotly.com/python/

- pandas visualization guide  
  https://pandas.pydata.org/docs/user_guide/visualization.html

### Suggested visualizations
- OEE distribution plots
- sensor histograms
- correlation heatmaps
- boxplots for anomaly comparison
- time-based line charts
- warning-event frequency plots

---

## 7. Feature Engineering Ideas

Feature engineering often drives major improvements in industrial ML solutions.

### Learn more
- Kaggle Learn – Feature Engineering  
  https://www.kaggle.com/learn/feature-engineering

- Feature-engine library documentation  
  https://feature-engine.trainindata.com/

- Interpretable Machine Learning Book  
  https://christophm.github.io/interpretable-ml-book/

### Useful feature ideas for this challenge
- rolling mean of vibration
- pressure category bins
- temperature difference features
- warning count features
- anomaly interaction features
- time-since-last-warning
- hour/day-based cycle indicators

---

## 8. Model Explainability

Manufacturing teams often require interpretable outputs so that predictions can drive action.

### Recommended resources
- SHAP documentation  
  https://shap.readthedocs.io/

- Interpretable Machine Learning Book  
  https://christophm.github.io/interpretable-ml-book/

- scikit-learn inspection module  
  https://scikit-learn.org/stable/inspection.html

### Why it matters
Explainability helps teams answer:
- what caused the predicted OEE drop?
- which sensor was most influential?
- what operational action should follow?
- how confident is the system?

---

## 9. Deployment and Monitoring

A practical hackathon solution should show how the model could be used after training.

### Recommended resources
- FastAPI documentation  
  https://fastapi.tiangolo.com/

- Streamlit documentation  
  https://docs.streamlit.io/

- Docker documentation  
  https://docs.docker.com/

- Evidently AI documentation  
  https://docs.evidentlyai.com/

- MLflow documentation  
  https://mlflow.org/docs/latest/index.html

### Monitoring topics
- data drift
- prediction drift
- input validation
- alert thresholds
- retraining triggers
- model versioning

---

## 10. Public Datasets and Inspiration

If organizers allow external inspiration, these sources can help you learn from similar problems without replacing the challenge data.

### Useful references
- UCI Machine Learning Repository  
  https://archive.ics.uci.edu/

- NASA prognostics data repository  
  https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/

- PHM Society resources  
  https://www.phmsociety.org/

- Kaggle industrial and manufacturing datasets  
  https://www.kaggle.com/datasets

> If you use outside inspiration, document your references clearly and keep your solution centered on the official challenge data.

---

## 11. Suggested Learning Path by Experience Level

### Beginner
Focus on:
- pandas basics
- descriptive statistics
- simple plots
- train/test split
- baseline regression model
- MAE / RMSE interpretation

### Intermediate
Add:
- feature engineering
- tree-based models
- cross-validation
- model comparison
- error analysis
- explainability methods

### Advanced
Explore:
- time-aware validation
- anomaly-aware pipelines
- model monitoring
- lightweight deployment
- drift detection
- operational recommendation systems

---

## 12. Recommended Reading Strategy for This Hackathon

If your time is limited, prioritize the following:

1. `README.md`
2. `docs/DATA_DICTIONARY.md`
3. pandas time-series documentation
4. scikit-learn model evaluation guides
5. one resource on predictive maintenance
6. one resource on deployment or monitoring

---

## Final Reminder

Resources are useful, but the most important work is:
- understanding the provided data
- validating assumptions experimentally
- keeping the solution reproducible
- connecting technical results to real manufacturing value

Use these references to accelerate your thinking, not to overcomplicate your approach.