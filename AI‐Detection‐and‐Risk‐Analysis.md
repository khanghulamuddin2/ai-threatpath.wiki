# 🤖 AI Detection & Risk Analysis

AI ThreatPath uses machine learning and security analytics to identify anomalous behavior, calculate event-level risk, and prioritize potential threats.

The current implementation combines:

```text
Feature Engineering
       ↓
Isolation Forest
       ↓
Anomaly Detection
       ↓
Risk Scoring
       ↓
Threat Prioritization
```

---

# 🧬 1. Feature Engineering

Raw security events cannot be directly used effectively by the anomaly detection model.

AI ThreatPath transforms raw events into behavioral and security features.

---

## ⏱️ Temporal Features

The system extracts time-related information:

```text
hour
day_of_week
is_weekend
```

These features help capture unusual activity based on when events occur.

---

## 🌐 Network Features

Network-related indicators include:

```text
is_external_ip
is_sensitive_port
port
```

Sensitive ports currently considered include commonly used administrative and database services such as:

```text
22
3389
445
5432
3306
1433
```

---

## 🔐 Security Features

Security indicators include:

```text
severity_score
is_privileged_event
is_suspicious_event
```

These features provide additional context about the security significance of an event.

---

## 👤 Behavioral Features

The system calculates behavioral statistics such as:

```text
event_frequency
destination_frequency
unique_destinations
user_event_count
```

These features help identify unusual activity patterns involving users and hosts.

---

## 📊 Composite Risk Signal

A combined:

```text
risk_signal
```

feature is generated to represent the presence of multiple security indicators.

---

# 🛡️ 2. Leakage Prevention

The anomaly detection model should not directly learn the synthetic ground-truth labels.

Therefore, the following fields are excluded from the model's feature set:

```text
label
attack_id
mitre_technique
has_attack_id
has_mitre_technique
is_suspicious_event
```

This helps prevent the model from directly using simulated attack labels as predictive features.

---

# 🤖 3. AI Anomaly Detection

AI ThreatPath uses the **Isolation Forest** algorithm for unsupervised anomaly detection.

Isolation Forest is suitable for identifying unusual observations without requiring every observation to have a manually assigned anomaly class during model training.

The basic concept is:

> Unusual observations are easier to isolate than normal observations.

---

## 🔄 Detection Pipeline

```text
Raw Security Events
        ↓
Feature Engineering
        ↓
Categorical Encoding
        ↓
Feature Scaling
        ↓
Isolation Forest
        ↓
Anomaly Prediction
        ↓
Anomaly Score
        ↓
Threat Confidence
```

---

# ⚙️ Model Configuration

The current Isolation Forest configuration is:

```python
IsolationForest(
    n_estimators=200,
    contamination=0.14,
    random_state=42,
    n_jobs=-1
)
```

### Parameters

| Parameter | Value | Purpose |
|---|---:|---|
| `n_estimators` | 200 | Number of isolation trees |
| `contamination` | 0.14 | Expected anomaly proportion |
| `random_state` | 42 | Reproducibility |
| `n_jobs` | -1 | Use available CPU cores |

---

# 📈 4. Current AI Results

The current synthetic development dataset contains:

```text
Total Events: 11,000
Normal Events: 9,500
Threat Events: 1,500
```

The model produced:

```text
Predicted Normal: 9,460
Predicted Anomalies: 1,540
```

Current evaluation:

```text
ROC-AUC: 0.9996
Threat F1-Score: 0.97
```

---

# 🧮 5. Model Evaluation

The current confusion matrix is:

```text
                 Predicted
              Normal  Anomaly

Actual Normal    9438      62
Actual Threat      22    1478
```

---

## Classification Metrics

| Class | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| Normal | 1.00 | 0.99 | 1.00 |
| Threat | 0.96 | 0.99 | 0.97 |

Overall accuracy is approximately:

```text
99%
```

ROC-AUC:

```text
0.9996
```

---

# 🔍 6. Understanding the Results

The model identifies most of the simulated threat events while producing a relatively small number of false positives on the current dataset.

However, these results must be interpreted carefully.

The dataset is synthetically generated and contains controlled patterns.

Therefore:

> **The current 0.9996 ROC-AUC should not be interpreted as production SOC detection performance.**

Real-world cybersecurity data is significantly more complex and can contain:

- Noisy telemetry
- Missing events
- Unknown attack behavior
- Highly imbalanced classes
- Changing user behavior
- Infrastructure differences
- Concept drift
- Adversarial activity

---

# 🚨 7. Risk Scoring Engine

Anomaly detection alone does not determine how important an event is.

AI ThreatPath therefore combines multiple security indicators into a unified risk score.

The final score ranges from:

```text
0 → 100
```

---

## Risk Components

| Signal | Maximum Contribution |
|---|---:|
| Event Severity | 35 |
| AI Anomaly Score | 35 |
| Suspicious Event | 15 |
| Privileged Event | 10 |
| External IP | 5 |
| Sensitive Port | 5 |
| MITRE Technique | 5 |

The calculated score is capped at:

```text
100
```

---

# 📊 8. Severity Scoring

Security-event severity contributes to the risk calculation.

| Severity | Points |
|---|---:|
| LOW | 5 |
| MEDIUM | 15 |
| HIGH | 25 |
| CRITICAL | 35 |

This ensures that inherently high-severity events receive greater priority.

---

# 🎯 9. Risk Classification

The final risk score is classified as:

```text
┌─────────────┬────────────┐
│ Score       │ Risk Level │
├─────────────┼────────────┤
│ 0 – 29      │ LOW        │
│ 30 – 59     │ MEDIUM     │
│ 60 – 79     │ HIGH       │
│ 80 – 100    │ CRITICAL   │
└─────────────┴────────────┘
```

---

# 🧠 10. Threat Confidence

The anomaly score is normalized into a percentage-based threat confidence indicator.

Conceptually:

```text
Anomaly Score
      ↓
Normalization
      ↓
Threat Confidence %
```

This allows the dashboard to communicate the AI model's anomaly assessment in an easier-to-understand format.

---

# 🔥 11. Example Risk Analysis

Consider an event with:

```text
Critical Severity
+
Strong AI Anomaly
+
Privileged Activity
+
Sensitive Port
+
MITRE Technique
```

Multiple independent security signals contribute to the final risk score.

The event may therefore receive:

```text
HIGH
```

or:

```text
CRITICAL
```

priority depending on the combined score.

This approach prevents the system from relying only on a single detection signal.

---

# 📁 12. Generated Outputs

The AI and risk-analysis pipeline produces:

```text
data/processed/features.csv
data/processed/anomaly_results.csv
data/processed/risk_scored_events.csv
```

Model artifacts:

```text
models/isolation_forest.joblib
models/anomaly_scaler.joblib
```

Generated model files are excluded from Git tracking through `.gitignore`.

---

# 🔄 13. Complete AI-to-Risk Workflow

```text
Security Event
      ↓
Feature Extraction
      ↓
Behavioral Features
      ↓
Isolation Forest
      ↓
Anomaly Prediction
      ↓
Anomaly Score
      ↓
Security Signal Combination
      ↓
Risk Score 0–100
      ↓
┌─────────┬─────────┬────────┬──────────┐
│   LOW   │ MEDIUM  │  HIGH  │ CRITICAL │
└─────────┴─────────┴────────┴──────────┘
      ↓
Threat Prioritization
      ↓
SOC Investigation
```

---

# ⚠️ 14. Current Limitations

The current AI implementation is a development prototype.

Important limitations include:

### Synthetic Dataset

The model is evaluated using generated cybersecurity events rather than real enterprise telemetry.

### Controlled Patterns

Synthetic attack scenarios can be easier to distinguish than real-world attacks.

### Static Processing

The current pipeline processes prepared event data rather than continuously streaming production telemetry.

### Feature Engineering Scope

Current behavioral features are calculated from the available development dataset. Production systems should use time-aware and rolling behavioral features.

### IP Classification

The current external-IP indicator uses a simplified rule and should be replaced with robust private/public IP parsing in production.

---

# 🚀 15. Future AI Improvements

Future versions can improve detection using:

```text
XGBoost
      ↓
Advanced Behavioral Profiling
      ↓
Time-Series Anomaly Detection
      ↓
Explainable AI
      ↓
Threat Correlation
```

Potential improvements include:

- Rolling-window behavioral features
- User behavior baselines
- Host behavior baselines
- Real-time anomaly detection
- Model monitoring
- Concept-drift detection
- Explainable predictions
- Ensemble detection
- Human analyst feedback

---

# 🎯 Objective

The goal of the AI and risk-analysis layer is not simply to identify unusual events.

It is to answer:

```text
Is this behavior unusual?
        ↓
How suspicious is it?
        ↓
How risky is it?
        ↓
How should the SOC prioritize it?
```

This provides the foundation for the next stage of AI ThreatPath:

**Attack Path Detection & MITRE ATT&CK Intelligence.**