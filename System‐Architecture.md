# 🏗️ System Architecture

AI ThreatPath is designed as a modular cybersecurity analytics platform that transforms raw security events into actionable threat intelligence.

The architecture separates data processing, machine learning, risk analysis, attack-path reconstruction, MITRE ATT&CK mapping, and visualization into independent components.

---

## 🔄 High-Level Architecture

```text
┌──────────────────────────────────────┐
│        Security Event Sources        │
│                                      │
│     CSV / JSONL / Security Logs      │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│         Data Processing Layer        │
│                                      │
│   Validation • Normalization • EDA   │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│       Feature Engineering Layer      │
│                                      │
│ Temporal • Network • User • Security │
│            Behavioral Features      │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│         AI Detection Engine          │
│                                      │
│          Isolation Forest            │
│        Anomaly Detection             │
└──────────────────┬───────────────────┘
                   │
          ┌────────┴────────┐
          ▼                 ▼
┌─────────────────┐ ┌────────────────────┐
│  Risk Scoring   │ │  Attack Path       │
│     Engine      │ │     Engine         │
│                 │ │                    │
│ Risk 0–100      │ │ Event Correlation  │
│ Threat Levels   │ │ Attack Stages      │
└────────┬────────┘ └──────────┬─────────┘
         │                     │
         └──────────┬──────────┘
                    ▼
┌──────────────────────────────────────┐
│        MITRE ATT&CK Intelligence     │
│                                      │
│ Technique Mapping • Attack Stages    │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│             SOC Dashboard            │
│                                      │
│ Threats • Risk • Attack Paths        │
│ MITRE • Attack Graph • Analytics     │
└──────────────────────────────────────┘
```

---

# 🧩 Architecture Components

## 1. Security Event Sources

The current implementation works with structured security event data.

Supported development formats:

```text
CSV
JSONL
```

Current input files:

```text
data/raw/security_events.csv
data/raw/security_events.jsonl
```

Each event contains information such as:

- Timestamp
- Source IP
- Source host
- User
- Destination host
- Event type
- Protocol
- Port
- Severity
- Attack identifier
- MITRE technique

---

# 2. Data Processing Layer

The data-processing layer prepares raw security events for analysis.

The current pipeline performs:

```text
Raw Events
    ↓
Data Loading
    ↓
Exploratory Analysis
    ↓
Feature Preparation
```

The exploratory analysis module generates visualizations for:

- Event types
- Severity distribution
- Normal vs threat events
- MITRE techniques

---

# 3. Feature Engineering Layer

Raw security events are converted into machine-learning features.

Feature categories include:

### Temporal Features

```text
hour
day_of_week
is_weekend
```

### Network Features

```text
is_external_ip
is_sensitive_port
port
```

### Security Features

```text
severity_score
is_privileged_event
is_suspicious_event
```

### Behavioral Features

```text
event_frequency
destination_frequency
unique_destinations
user_event_count
```

These features provide behavioral context for the AI detection engine.

---

# 4. AI Detection Engine

The AI detection engine uses an **Isolation Forest** model to identify anomalous security events.

```text
Engineered Features
        ↓
Categorical Encoding
        ↓
Feature Scaling
        ↓
Isolation Forest
        ↓
Anomaly Score
        ↓
Threat Confidence
```

The current model is designed for unsupervised anomaly detection.

Ground-truth attack identifiers and labels are excluded from the model's feature set to reduce direct label leakage.

---

# 5. Risk Scoring Engine

The risk engine combines multiple security indicators into a normalized score from:

```text
0 → 100
```

The score considers factors including:

- Event severity
- AI anomaly score
- Suspicious behavior
- Privileged activity
- External network activity
- Sensitive ports
- MITRE technique presence

The final score is converted into threat levels:

```text
┌───────────────┬─────────────┐
│ Score         │ Risk Level  │
├───────────────┼─────────────┤
│ 0 – 29        │ LOW         │
│ 30 – 59       │ MEDIUM      │
│ 60 – 79       │ HIGH        │
│ 80 – 100      │ CRITICAL    │
└───────────────┴─────────────┘
```

---

# 6. Attack Path Engine

The attack path engine correlates suspicious events into attack sequences.

The current graph model represents relationships between:

```text
User
  ↓
Source Host
  ↓
MITRE Technique
  ↓
Target Host
```

Attack behavior is also categorized into stages such as:

```text
Initial Access
      ↓
Execution
      ↓
Credential Access
      ↓
Privilege Escalation
      ↓
Lateral Movement
      ↓
Collection
      ↓
Exfiltration
```

### Current Implementation

The current synthetic dataset contains simulated attack sequences consisting of **three related events**.

For example:

```text
PHISHING_LOGIN
      ↓
SUSPICIOUS_PROCESS
      ↓
CREDENTIAL_ACCESS
```

Longer chains shown elsewhere in the documentation are **illustrative attack-chain examples**, not claims about a single seven-stage path currently generated by the implementation.

---

# 7. MITRE ATT&CK Intelligence

The MITRE ATT&CK mapping layer associates observed event behaviors with standardized ATT&CK techniques.

Example:

```text
PHISHING_LOGIN
      ↓
T1566
      ↓
Phishing
      ↓
Initial Access
```

The current implementation includes mappings for techniques such as:

```text
T1566
T1059
T1003
T1078
T1068
T1021
T1213
T1041
```

This allows suspicious activity to be interpreted using a common cybersecurity framework.

---

# 8. Attack Graph Visualization

The attack graph engine uses:

- NetworkX
- PyVis
- Vis.js

The graph represents relationships between security entities and attack techniques.

Conceptually:

```text
USER
 │
 ▼
HOST
 │
 ▼
TECHNIQUE
 │
 ▼
TARGET
```

The generated interactive graph is stored as:

```text
data/processed/attack_graph.html
```

The graph is embedded into the SOC dashboard for investigation.

---

# 9. SOC Dashboard

The final layer is an interactive Streamlit SOC interface.

The dashboard provides:

### SOC Overview

High-level security metrics.

### Threat Explorer

Detailed investigation of individual events.

### Attack Paths

Investigation of detected attack sequences.

### MITRE Intelligence

Technique-level security analysis.

### Attack Graph

Interactive visualization of suspicious relationships.

---

# 🔄 End-to-End Data Flow

The complete workflow can be summarized as:

```text
Security Events
      │
      ▼
Data Processing
      │
      ▼
Feature Engineering
      │
      ▼
AI Anomaly Detection
      │
      ▼
Risk Scoring
      │
      ├───────────────┐
      ▼               ▼
Attack Path      Threat Risk
Detection         Analysis
      │               │
      └───────┬───────┘
              ▼
      MITRE ATT&CK Mapping
              │
              ▼
        SOC Dashboard
```

---

# 🧠 Design Philosophy

AI ThreatPath follows five core principles:

### 1. Detect

Identify unusual security behavior.

### 2. Correlate

Connect related security events.

### 3. Understand

Map behavior to attack stages and MITRE ATT&CK.

### 4. Prioritize

Calculate risk and identify critical threats.

### 5. Investigate

Present the results through an analyst-focused SOC interface.

---

# 🚀 Future Architecture

The current implementation is a Python + Streamlit prototype.

Future versions are planned to evolve toward:

```text
                ┌──────────────────┐
                │ Security Sources │
                └────────┬─────────┘
                         ▼
                ┌──────────────────┐
                │ Ingestion Layer  │
                │ Syslog / EDR /   │
                │ Windows Events   │
                └────────┬─────────┘
                         ▼
                ┌──────────────────┐
                │ FastAPI Backend  │
                └────────┬─────────┘
                         ▼
              ┌──────────┴──────────┐
              ▼                     ▼
       ┌──────────────┐      ┌──────────────┐
       │ PostgreSQL   │      │    Redis     │
       │ Event Store  │      │ Processing   │
       └──────────────┘      └──────┬───────┘
                                    ▼
                           ┌────────────────┐
                           │ AI Detection   │
                           └───────┬────────┘
                                   ▼
                           ┌────────────────┐
                           │ Graph Engine   │
                           │ Neo4j / Graph  │
                           └───────┬────────┘
                                   ▼
                           ┌────────────────┐
                           │ React SOC UI   │
                           └────────────────┘
```

> The FastAPI, PostgreSQL, Redis, Neo4j, and React components shown above represent the **planned future architecture**, not the current implementation.

---

# 📌 Current vs Planned

| Component | Current | Planned |
|---|---|---|
| Data Input | CSV / JSONL | Real-time security telemetry |
| Processing | Python | Distributed processing |
| AI | Isolation Forest | Advanced ML / XGBoost |
| Graph | NetworkX / PyVis | Neo4j |
| Dashboard | Streamlit | React |
| Backend | Python scripts | FastAPI |
| Database | File-based datasets | PostgreSQL |
| Queue / Cache | — | Redis |
| Deployment | Local Linux | Docker / Cloud |
| Authentication | — | RBAC / Authentication |

---

## 🎯 Architecture Goal

The long-term goal is to transform AI ThreatPath into a scalable security analytics platform capable of correlating large volumes of security telemetry and presenting analysts with:

```text
What happened?
      ↓
How did it happen?
      ↓
How did the attacker move?
      ↓
Which assets are affected?
      ↓
Which MITRE techniques were involved?
      ↓
What should the analyst investigate first?
```