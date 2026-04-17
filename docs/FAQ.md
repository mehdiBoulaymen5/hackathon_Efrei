# Frequently Asked Questions (FAQ)

This FAQ helps participants quickly understand the expectations of the **AI-Powered Production Line Monitoring Hackathon**.

---

## 1. General Challenge Questions

### What is the main goal of this hackathon?
The goal is to build an AI or machine learning solution that uses industrial IoT sensor data to predict **Overall Equipment Effectiveness (OEE)** and generate actionable insights for manufacturing operations.

### Is this challenge beginner-friendly?
Yes. The challenge is designed so that beginners can start with simple exploratory analysis and baseline models, while advanced teams can explore more sophisticated approaches such as time-series feature engineering, anomaly detection, model explainability, and deployment.

### Do I need manufacturing experience to participate?
No. Domain knowledge is helpful, but not required. The repository documentation explains the industrial context, core variables, and business interpretation.

### What does success look like in this challenge?
A strong solution should:
- predict OEE reliably
- explain important drivers of performance
- demonstrate sound data science methodology
- be reproducible and well documented
- show clear operational or business value

---

## 2. Dataset Usage

### Which datasets are included in the challenge?
The challenge refers to:
- `scenario_1.csv`
- `scenario_4.csv`
- `feedback_data.csv`

### What is the difference between `scenario_1.csv` and `scenario_4.csv`?
They represent different production scenarios and sensor combinations.

- `scenario_1.csv` focuses more on humidity, vibration, warnings, and OEE
- `scenario_4.csv` focuses more on pressure, temperature, humidity, and OEE

These variations allow participants to compare behavior across industrial conditions.

### What is `feedback_data.csv` used for?
`feedback_data.csv` contains a smaller labeled dataset with engineered or derived features. It can be useful for:
- quick prototyping
- validating feature ideas
- experimenting with supervised learning pipelines
- comparing raw and engineered feature approaches

### Should I combine all datasets into one model?
That is up to your team. You may:
- train separate models per scenario
- build a unified model across datasets
- compare both strategies and justify your choice

A good submission explains the trade-offs.

### Can I engineer new features from timestamps and raw sensors?
Yes. Feature engineering is strongly encouraged, especially if it improves interpretability and business relevance.

### Can I use external data?
Unless organizers explicitly allow it, assume that the main focus should remain on the provided datasets. If you use external data or external assumptions, document them clearly and justify why they are relevant.

### Are there data quality issues I should expect?
Yes. As with many real-world industrial datasets, you should check for:
- missing values
- outliers
- inconsistent data types
- duplicate rows
- timestamp parsing issues
- imbalanced warning signals
- target skew

---

## 3. Model Requirements

### What kind of model should I build?
There is no single required model. Acceptable approaches include:
- linear regression
- tree-based models
- random forests
- gradient boosting
- XGBoost or LightGBM
- neural networks
- hybrid anomaly + prediction systems

Your model choice should match the data, the evaluation method, and the business objective.

### Is this a regression or classification problem?
Primarily, it is an **OEE prediction** problem, which naturally fits regression. However, teams may also reformulate it as classification if they predict categories such as:
- low OEE
- medium OEE
- high OEE

If you choose classification, explain your thresholds and reasoning.

### Do I need to use time-series models?
Not necessarily. If timestamps are meaningful and sequential behavior matters, time-aware methods can be valuable. But a well-executed tabular baseline with strong feature engineering can also be competitive.

### Do I need explainability?
Strongly recommended. In industrial settings, decision-makers often need to know:
- why a prediction was made
- which variables were most influential
- what corrective action may be required

Techniques such as feature importance, SHAP values, or partial dependence plots can help.

### Should I handle anomalies separately?
Possibly. You may improve performance by:
- using anomaly flags as features
- segmenting normal vs. abnormal cases
- combining anomaly detection with OEE forecasting

Just make sure your approach avoids data leakage.

---

## 4. Submission Format

### What should a submission contain?
A recommended submission includes:
- a project README
- notebook or source code
- explanation of preprocessing
- exploratory analysis
- feature engineering description
- model evaluation
- deployment concept or prototype
- monitoring plan
- business recommendations

### Do I need to submit a presentation?
If requested by organizers, yes. A short slide deck is often useful for communicating:
- problem framing
- methodology
- results
- business value
- next steps

### Should code be runnable?
Yes. Reproducibility is important. At minimum, your submission should include:
- clear setup instructions
- library dependencies
- execution steps
- file paths or assumptions

### Can I submit a notebook only?
You can, but a stronger submission typically includes:
- a clear notebook
- supporting documentation
- a structured repository layout
- dependency instructions

### Should I include a deployed application?
It is optional unless required by organizers, but highly encouraged. Even a lightweight prototype can significantly strengthen your submission.

Examples:
- Streamlit dashboard
- FastAPI endpoint
- command-line scoring script
- scheduled batch inference workflow

---

## 5. Evaluation Process

### How will submissions be evaluated?
Typical evaluation criteria include:
- model performance
- feature engineering quality
- clarity of analysis
- code quality and reproducibility
- deployment feasibility
- monitoring strategy
- business impact

### Which metrics should I use?
That depends on your problem framing.

For regression:
- MAE
- RMSE
- R²

For classification:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

You should justify the chosen metric in relation to business needs.

### Is the best score enough to win?
Not necessarily. A winning submission usually balances:
- technical quality
- practical relevance
- interpretability
- communication clarity
- implementation feasibility

### Will business value matter?
Yes. This is not only a modeling exercise. Judges typically value solutions that help manufacturing teams make better decisions in practice.

### Will deployment and monitoring matter?
Yes. Even if your deployment is conceptual, you should explain how the model could be:
- integrated into operations
- monitored for drift
- retrained over time
- connected to alerts or dashboards

---

## 6. Technical Support

### What tools should I use?
You may use any suitable tools, but a common stack includes:
- Python
- pandas
- scikit-learn
- matplotlib / seaborn / plotly
- XGBoost / LightGBM
- Jupyter Notebook
- Streamlit or FastAPI for demos

### What if I cannot parse a column properly?
Document the issue, inspect raw values, and apply careful preprocessing. Common fixes include:
- converting booleans from strings to integers
- parsing timestamps explicitly
- coercing invalid values to missing
- checking locale or decimal formatting

### What if there are missing values?
You should:
1. analyze the extent of missingness
2. decide whether to impute, remove, or flag missing values
3. justify your choice

### What if my model performance is low?
That is normal in real-world problems. Try:
- improved feature engineering
- better train/test validation
- scenario-specific modeling
- handling warnings and anomalies more carefully
- checking for target leakage
- trying multiple model families

### Where should I ask for help?
First, check:
- `README.md`
- `docs/DATA_DICTIONARY.md`
- `docs/RESOURCES.md`

If organizer support channels exist, provide:
- a short description of the issue
- the dataset or file involved
- the exact error message
- the steps needed to reproduce the problem

---

## 7. Good Practices

### What are judges likely to appreciate?
Judges often respond positively to submissions that:
- are well organized
- are easy to run
- include visual insights
- connect predictions to operational decisions
- clearly explain assumptions and limitations

### What should I avoid?
Avoid:
- undocumented preprocessing
- data leakage
- overcomplicated pipelines with no explanation
- unverified assumptions about variables
- hardcoded paths that break reproducibility
- ignoring business interpretation

### Should I compare multiple models?
Yes. Even a simple comparison between:
- baseline linear model
- tree-based model
- boosted model

can help demonstrate thoughtful experimentation.

---

## 8. Final Advice

Start simple, validate your assumptions, and iterate systematically.

A strong path is:
1. understand the data
2. create a robust baseline
3. engineer useful features
4. compare models
5. explain results clearly
6. connect the work to manufacturing value

Good luck building an impactful solution.