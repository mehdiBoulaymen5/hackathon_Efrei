# Data Dictionary

This document defines the main variables used in the **AI-Powered Production Line Monitoring Hackathon** datasets.

It is intended to help participants understand:
- what each feature represents
- expected value ranges
- how variables may influence production performance
- how to use them responsibly in machine learning workflows

---

## Purpose of This Document

Industrial datasets often contain abbreviated field names, telemetry tags, and warning signals that are not immediately intuitive. This data dictionary provides a practical reference for participants working on:

- exploratory data analysis
- feature engineering
- anomaly detection
- OEE prediction
- predictive maintenance use cases

> Important: exact columns available may vary between datasets such as `scenario_1.csv`, `scenario_4.csv`, and `feedback_data.csv`. This dictionary describes the canonical variables referenced in the challenge.

---

## Feature Summary Table

| Variable | Type | Unit | Typical Range | Role |
|---|---|---:|---|---|
| `v_tag_humidity` | Numeric | % | 30-70% normal | Environmental feature |
| `v_tag_stemperature` | Numeric | °C | 10-30°C normal | Thermal feature |
| `v_tag_ctemperature` | Numeric | °C | 10-30°C normal | Thermal/context feature |
| `v_vibration` | Numeric | mm/s | `< 7` normal | Mechanical condition feature |
| `v_tag_pressure` | Numeric | hPa | contextual thresholds | Environmental/process feature |
| `v_tag_key1` | Boolean | N/A | `True/False` | Warning feature |
| `v_tag_key2` | Boolean | N/A | `True/False` | Warning feature |
| `v_anomaly` | Boolean | N/A | `True/False` | Abnormality indicator |
| `v_var_created_at` | Datetime | timestamp | valid chronological values | Temporal feature |
| `v_oee` | Numeric | ratio | 0-1 | Target variable |

---

## Detailed Variable Definitions

### `v_tag_humidity`

**Description:**  
Relative humidity measured in the production environment or around the monitored equipment.

**Type:**  
Numeric

**Unit:**  
Percent (`%`)

**Normal Operating Range:**  
**30% to 70%**

**Interpretation:**  
Humidity can influence machinery performance, material behavior, storage conditions, and sensor reliability. Values outside the normal range may indicate environmental instability or process control issues.

**Potential modeling relevance:**
- may correlate with reduced OEE under adverse environmental conditions
- could interact with temperature and pressure
- can help explain seasonal or operational changes

**Example use cases:**
- classify operating conditions as dry, normal, or humid
- compute rolling averages for environmental trend detection
- detect extreme humidity events

---

### `v_tag_stemperature`

**Description:**  
A temperature reading associated with a sensor, subsystem, or specific equipment component.

**Type:**  
Numeric

**Unit:**  
Degrees Celsius (`°C`)

**Normal Operating Range:**  
**10°C to 30°C**

**Interpretation:**  
This variable may represent process, sensor, or machine temperature. Sustained deviations can indicate thermal stress, poor ventilation, equipment overload, or process instability.

**Potential modeling relevance:**
- strong candidate predictor for efficiency changes
- useful in interaction terms with humidity or vibration
- may signal impending degradation when trending upward

**Feature engineering ideas:**
- temperature banding
- z-score normalization
- rolling mean, min, max
- delta from nominal value

---

### `v_tag_ctemperature`

**Description:**  
A contextual, control, chamber, or complementary temperature variable used to provide additional thermal information.

**Type:**  
Numeric

**Unit:**  
Degrees Celsius (`°C`)

**Normal Operating Range:**  
**10°C to 30°C**

**Interpretation:**  
This variable may capture a second temperature perspective, such as control environment, container/chamber conditions, or another stage in the production line.

**Potential modeling relevance:**
- may improve performance when combined with `v_tag_stemperature`
- can reveal thermal imbalance between subsystems
- useful for calculating temperature spread features

**Example engineered features:**
- `v_tag_stemperature - v_tag_ctemperature`
- average temperature
- absolute temperature difference
- thermal anomaly flags

---

### `v_vibration`

**Description:**  
Machine vibration level measured from industrial equipment or a monitored production asset.

**Type:**  
Numeric

**Unit:**  
Millimeters per second (`mm/s`)

**Normal Operating Range:**  
**Less than 7 mm/s**

**Interpretation:**  
Vibration is one of the most important predictive maintenance signals. Elevated vibration may indicate imbalance, wear, looseness, misalignment, or mechanical stress.

**Potential modeling relevance:**
- often highly informative for machine health
- spikes may precede drops in OEE
- may be used for anomaly detection or alert generation

**Suggested thresholds:**
- `< 7 mm/s`: generally acceptable
- `>= 7 mm/s`: investigate for possible degradation

**Feature engineering ideas:**
- vibration threshold flag
- rolling standard deviation
- rolling peak values
- cumulative abnormal vibration duration

---

### `v_tag_pressure`

**Description:**  
Pressure measurement related to ambient conditions or production process context.

**Type:**  
Numeric

**Unit:**  
Hectopascals (`hPa`)

**Reference Thresholds:**
- **< 1005 hPa**: may indicate bad weather or unstable external conditions
- **> 1015 hPa**: may indicate good weather or more stable conditions

**Interpretation:**  
Pressure may affect environmental operating conditions and can be useful when the production environment is sensitive to external atmospheric changes.

**Potential modeling relevance:**
- may improve predictions in environment-sensitive scenarios
- useful for creating weather-condition proxy features
- can interact with humidity and temperature

**Feature engineering ideas:**
- low/normal/high pressure category
- pressure deviation from median
- pressure trend over time

---

### `v_tag_key1`

**Description:**  
Boolean warning signal indicating the presence or absence of a particular operational alert.

**Type:**  
Boolean

**Expected Values:**  
`True` / `False` or equivalent encoded values such as `1` / `0`

**Interpretation:**  
This variable likely represents a machine, process, or quality warning. When active, it may indicate degraded operation, a limit breach, or a pre-failure state.

**Potential modeling relevance:**
- warning flags may be sparse but important
- useful as direct binary predictors
- may become more informative when combined with sensor excursions

**Practical notes:**
- verify whether values are stored as text, integer, or boolean
- inspect frequency imbalance before modeling

---

### `v_tag_key2`

**Description:**  
A second boolean warning signal representing another alert or event condition.

**Type:**  
Boolean

**Expected Values:**  
`True` / `False` or equivalent encoded values such as `1` / `0`

**Interpretation:**  
This variable may correspond to a different warning category than `v_tag_key1`, such as process deviation, machine alert, or environmental exception.

**Potential modeling relevance:**
- can support event-based prediction
- may be useful in interaction with anomaly or vibration variables
- useful for constructing risk scores

**Feature engineering ideas:**
- warning count across keys
- combined warning severity flags
- time since last warning activation

---

### `v_anomaly`

**Description:**  
Boolean indicator specifying whether a row or observation is considered anomalous.

**Type:**  
Boolean

**Expected Values:**  
`True` / `False`

**Interpretation:**  
This feature marks unusual behavior relative to expected operating conditions. It may be derived from rules, thresholds, or prior system logic.

**Potential modeling relevance:**
- useful as a strong predictor of reduced OEE
- helpful for filtering, segmentation, or monitoring workflows
- can support hybrid strategies combining anomaly detection and prediction

**Usage caution:**
- confirm whether this field is an input feature or a label derived from future information
- avoid leakage if anomaly labeling depends on target-related outcomes

---

### `v_var_created_at`

**Description:**  
Timestamp indicating when the observation was recorded.

**Type:**  
Datetime / timestamp

**Expected Format:**  
A parseable timestamp string or datetime-compatible value

**Interpretation:**  
This variable enables chronological ordering, trend analysis, temporal validation, and time-aware feature engineering.

**Potential modeling relevance:**
- derive hour, day, weekday, month, or elapsed time features
- build rolling window statistics
- evaluate concept drift and operating cycles

**Recommended checks:**
- parseability
- missing timestamps
- duplicate timestamps
- irregular sampling intervals
- ordering consistency

**Feature engineering ideas:**
- hour of day
- day of week
- lag features
- rolling means and variances
- time since last warning/anomaly

---

### `v_oee`

**Description:**  
Overall Equipment Effectiveness, the main business target used to measure how efficiently production equipment is operating.

**Type:**  
Numeric

**Scale:**  
**0 to 1**

**Interpretation Guide:**
- **> 0.80**: good performance
- **0.60 to 0.80**: moderate performance
- **< 0.60**: underperformance or possible operational issues

**Role in the challenge:**  
This is the primary **target variable** for predictive modeling.

**Potential modeling approaches:**
- regression on the continuous value
- classification into performance bands
- threshold-based alerting for low OEE

**Important considerations:**
- inspect distribution for skewness
- identify outliers or impossible values
- verify no target leakage through engineered features

---

## Variable Interactions to Explore

Participants are encouraged to investigate interactions between variables, such as:

- humidity × temperature
- pressure × humidity
- vibration × warning flags
- anomaly × warning flags
- thermal difference between `v_tag_stemperature` and `v_tag_ctemperature`

These combinations may reveal hidden drivers of OEE loss.

---

## Dataset-Level Notes

### `scenario_1.csv`
Likely emphasizes:
- humidity
- vibration
- warning variables
- OEE

### `scenario_4.csv`
Likely emphasizes:
- pressure
- temperature
- humidity
- OEE

### `feedback_data.csv`
Likely contains:
- engineered features
- labels or outcomes
- compact supervised learning examples

---

## Data Validation Recommendations

Before modeling, verify the following:

| Check | Why It Matters |
|---|---|
| Missing values | Prevent unstable preprocessing and biased models |
| Type consistency | Ensure numeric and boolean features are correctly parsed |
| Unit interpretation | Avoid mixing incompatible scales |
| Range validation | Detect sensor malfunctions or impossible values |
| Timestamp order | Required for time-aware analysis |
| Leakage risk | Protect model evaluation integrity |
| Class or target balance | Important for fair and robust evaluation |

---

## Example Preprocessing Checklist

```python
import pandas as pd

df = pd.read_csv("Dataset/scenario_1.csv")

# Parse timestamps if present
if "v_var_created_at" in df.columns:
    df["v_var_created_at"] = pd.to_datetime(df["v_var_created_at"], errors="coerce")

# Convert warning columns to numeric if needed
for col in ["v_tag_key1", "v_tag_key2", "v_anomaly"]:
    if col in df.columns:
        df[col] = df[col].astype(str).str.lower().map({
            "true": 1, "false": 0, "1": 1, "0": 0
        }).fillna(df[col])

# Check ranges
if "v_vibration" in df.columns:
    print("High vibration rows:", (df["v_vibration"] >= 7).sum())
```

---

## Business Interpretation Guidance

The ultimate goal is not only to predict `v_oee`, but also to explain how sensor behavior translates into operational decisions.

Participants should aim to answer:
- which variables most strongly affect OEE?
- what thresholds indicate operational risk?
- which alerts should trigger maintenance review?
- how can the model support production managers in real time?

---

## Final Recommendation

Use this dictionary as a starting point, then validate assumptions directly from the data through:
- schema inspection
- descriptive statistics
- domain reasoning
- model interpretation tools

Sound industrial analytics requires both **technical rigor** and **context-aware interpretation**.