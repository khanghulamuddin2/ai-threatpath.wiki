# 🛡️ AI ThreatPath

## Intelligent Cyber Attack Path Detection &amp; Risk Analysis Platform

AI ThreatPath is an AI-powered cybersecurity analytics platform that analyzes security events, detects anomalous behavior, reconstructs potential attack paths, maps suspicious activity to the MITRE ATT&amp;CK framework, and prioritizes threats using risk scoring.

The project combines:

- Machine Learning
- Cybersecurity Analytics
- Graph-based Attack Path Analysis
- MITRE ATT&amp;CK Intelligence
- Risk Scoring
- SOC Visualization

---

## 🎯 Project Objective

Security environments generate large volumes of events every day.

The primary challenge is not simply detecting individual suspicious events, but understanding:

&gt; **"How do multiple suspicious events connect to form a potential attack?"**

AI ThreatPath addresses this problem by transforming individual security events into a connected threat investigation workflow.

```text
Security Events
       ↓
Feature Engineering
       ↓
AI Anomaly Detection
       ↓
Risk Scoring
       ↓
Attack Path Detection
       ↓
MITRE ATT&amp;CK Mapping
       ↓
Threat Intelligence
       ↓
SOC Dashboard</code></pre><hr><h2>🔥 Core Capabilities</h2><h3>🤖 AI Threat Detection</h3><p>Uses an Isolation Forest model to identify anomalous security behavior.</p><h3>🕸️ Attack Path Detection</h3><p>Connects suspicious events into potential attack chains.</p><h3>🎯 MITRE ATT&amp;CK Mapping</h3><p>Maps observed behaviors to relevant MITRE ATT&amp;CK techniques.</p><h3>📊 Risk Scoring</h3><p>Combines multiple security signals into a 0–100 risk score.</p><h3>🚨 Threat Prioritization</h3><p>Classifies threats into:</p><ul><li><p>LOW</p></li><li><p>MEDIUM</p></li><li><p>HIGH</p></li><li><p>CRITICAL</p></li></ul><h3>🖥️ SOC Dashboard</h3><p>Provides an interactive security operations interface for investigating threats and attack paths.</p><hr><h2>🧠 Example Attack Path</h2><pre><code class="language-text">Phishing Login
      ↓
Suspicious Process
      ↓
Credential Access
      ↓
Privilege Escalation
      ↓
Lateral Movement
      ↓
Database Access
      ↓
Data Exfiltration</code></pre><hr><h2>📊 Current Project Results</h2><p>The current development dataset contains:</p>
Metric | Value
-- | --
Total Events | 11,000
Normal Events | 9,500
Threat Events | 1,500
AI Anomalies | 1,540
Detected Attack Paths | 500
Critical Attack Paths | 379
High Attack Paths | 121
ROC-AUC | 0.9996
Threat F1-Score | 0.97

<p>Overall accuracy:</p><pre><code class="language-text">0.99</code></pre><p>ROC-AUC:</p><pre><code class="language-text">0.9996</code></pre><hr><h2>Interpretation</h2><p>The model successfully identifies most simulated threat events while maintaining a relatively low number of false positives on this synthetic dataset.</p><p>However, the results should not be interpreted as evidence of production readiness.</p><p>Synthetic data often contains cleaner patterns than real-world security telemetry.</p><hr><h2>Future Evaluation</h2><p>Future versions should evaluate against:</p><ul><li><p>Real-world security datasets</p></li><li><p>Time-based validation</p></li><li><p>Cross-environment validation</p></li><li><p>Precision@K</p></li><li><p>False-positive rate</p></li><li><p>Detection latency</p></li><li><p>Analyst workload reduction</p></li></ul><pre><code>
---

# 12. Installation and Usage

**Wiki page name:** `Installation-and-Usage`

```markdown
# ⚙️ Installation and Usage

## Requirements

Recommended environment:

- Linux
- Python 3.10+
- pip
- Git

---

## Clone Repository

```bash
git clone https://github.com/khanghulamuddin2/ai-threatpath.git
cd ai-threatpath</code></pre><hr><h2>Create Virtual Environment</h2><pre><code class="language-bash">python3 -m venv .venv
source .venv/bin/activate</code></pre><hr><h2>Install Dependencies</h2><pre><code class="language-bash">pip install -r requirements.txt</code></pre><hr><h2>Run Pipeline</h2><h3>1. Generate Dataset</h3><pre><code class="language-bash">python scripts/generate_logs.py</code></pre><h3>2. Analyze Events</h3><pre><code class="language-bash">python scripts/analyze_logs.py</code></pre><h3>3. Feature Engineering</h3><pre><code class="language-bash">python scripts/feature_engineering.py</code></pre><h3>4. Train Anomaly Model</h3><pre><code class="language-bash">python scripts/train_anomaly_model.py</code></pre><h3>5. Calculate Risk Scores</h3><pre><code class="language-bash">python scripts/risk_scoring.py</code></pre><h3>6. Detect Attack Paths</h3><pre><code class="language-bash">python scripts/attack_path_engine.py</code></pre><h3>7. Map MITRE ATT&amp;CK</h3><pre><code class="language-bash">python scripts/mitre_attack_mapper.py</code></pre><h3>8. Generate Attack Graph</h3><pre><code class="language-bash">python scripts/attack_graph.py</code></pre><h3>9. Start SOC Dashboard</h3><pre><code class="language-bash">streamlit run dashboard.py</code></pre><hr><h2>Local Dashboard</h2><p>Open:</p><pre><code class="language-text">http://localhost:8501</code></pre><pre><code>
---

# 13. Project Structure

**Wiki page name:** `Project-Structure`

```markdown
# 📂 Project Structure

```text
ai-threatpath/
│
├── dashboard.py
│
├── data/
│   └── raw/
│       ├── security_events.csv
│       └── security_events.jsonl
│
├── models/
│
├── scripts/
│   ├── generate_logs.py
│   ├── analyze_logs.py
│   ├── feature_engineering.py
│   ├── train_anomaly_model.py
│   ├── risk_scoring.py
│   ├── attack_path_engine.py
│   ├── mitre_attack_mapper.py
│   └── attack_graph.py
│
├── lib/
│   ├── bindings/
│   ├── tom-select/
│   └── vis-9.1.2/
│
├── requirements.txt
├── .gitignore
└── README.md</code></pre><hr><h2>File Responsibilities</h2><h3><code inline="">dashboard.py</code></h3><p>Main Streamlit SOC interface.</p><h3><code inline="">generate_logs.py</code></h3><p>Generates synthetic cybersecurity events.</p><h3><code inline="">analyze_logs.py</code></h3><p>Performs exploratory data analysis.</p><h3><code inline="">feature_engineering.py</code></h3><p>Transforms raw events into ML-ready features.</p><h3><code inline="">train_anomaly_model.py</code></h3><p>Trains the Isolation Forest anomaly detection model.</p><h3><code inline="">risk_scoring.py</code></h3><p>Calculates event-level risk scores.</p><h3><code inline="">attack_path_engine.py</code></h3><p>Constructs and scores suspicious attack paths.</p><h3><code inline="">mitre_attack_mapper.py</code></h3><p>Maps attack behavior to MITRE ATT&amp;CK techniques.</p><h3><code inline="">attack_graph.py</code></h3><p>Generates the interactive PyVis attack graph.</p><pre><code>
---

# 14. Security Considerations

**Wiki page name:** `Security-Considerations`

```markdown
# 🔐 Security Considerations

AI ThreatPath is designed as a defensive cybersecurity analytics project.

---

## Current Security Scope

The project focuses on:

- Threat detection
- Security event analysis
- Attack path visualization
- Risk prioritization
- MITRE ATT&amp;CK intelligence

---

## Data Safety

The current dataset is synthetic.

No real enterprise credentials, production logs, or sensitive organizational data are required.

---

## Secrets

Sensitive configuration files should not be committed.

The repository `.gitignore` excludes:

```text
.env
.env.*</code></pre><hr><h2>Model Security</h2><p>Machine-learning systems can be affected by:</p><ul><li><p>Data poisoning</p></li><li><p>Adversarial behavior</p></li><li><p>Distribution drift</p></li><li><p>Feature manipulation</p></li><li><p>False positives</p></li><li><p>False negatives</p></li></ul><p>Production deployments should include model monitoring and periodic validation.</p><hr><h2>Production Security Requirements</h2><p>A production deployment should add:</p><ul><li><p>Authentication</p></li><li><p>Role-based access control</p></li><li><p>TLS</p></li><li><p>Secure secrets management</p></li><li><p>Audit logging</p></li><li><p>Input validation</p></li><li><p>Rate limiting</p></li><li><p>Database encryption</p></li><li><p>Monitoring</p></li><li><p>Alert integrity controls</p></li></ul><hr><h2>Defensive Purpose</h2><p>AI ThreatPath is intended for:</p><ul><li><p>Security research</p></li><li><p>Defensive monitoring</p></li><li><p>Cybersecurity education</p></li><li><p>SOC analytics</p></li><li><p>Threat investigation</p></li></ul><p>It should not be used to conduct unauthorized activity against systems or networks.</p><pre><code>
---

# 15. Roadmap

**Wiki page name:** `Roadmap`

```markdown
# 🚀 Roadmap

AI ThreatPath is being developed toward a more production-oriented cybersecurity analytics platform.

---

# Phase 1 — Core Platform

- [x] Synthetic security event generator
- [x] Exploratory data analysis
- [x] Feature engineering
- [x] Isolation Forest anomaly detection
- [x] Risk scoring
- [x] Attack path detection
- [x] MITRE ATT&amp;CK mapping
- [x] Interactive attack graph
- [x] SOC dashboard
- [x] GitHub documentation

---

# Phase 2 — Backend

- [ ] FastAPI backend
- [ ] PostgreSQL event storage
- [ ] Redis event processing
- [ ] REST API
- [ ] Authentication
- [ ] Role-based access control
- [ ] Alert management

---

# Phase 3 — Real-Time Security

- [ ] Windows Event Log ingestion
- [ ] Linux Syslog ingestion
- [ ] Network-flow ingestion
- [ ] Real-time anomaly detection
- [ ] Streaming attack-path updates
- [ ] Real-time SOC alerts

---

# Phase 4 — Advanced AI

- [ ] XGBoost threat classification
- [ ] Advanced behavioral profiling
- [ ] Time-series anomaly detection
- [ ] Explainable AI
- [ ] Threat correlation
- [ ] Detection-rule recommendation

---

# Phase 5 — Graph Intelligence

- [ ] Neo4j integration
- [ ] Large-scale attack graphs
- [ ] Graph-based threat scoring
- [ ] Automated attack-chain correlation
- [ ] Asset criticality modeling

---

# Phase 6 — Production Deployment

- [ ] React frontend
- [ ] Docker
- [ ] CI/CD
- [ ] Cloud deployment
- [ ] Observability
- [ ] Secure secrets management
- [ ] Production monitoring

---

## Long-Term Vision

The long-term goal is to evolve AI ThreatPath from a research/portfolio platform into a production-oriented threat investigation system capable of helping SOC analysts answer:

&gt; **What happened?**

&gt; **How did the attacker move?**

&gt; **What assets are at risk?**

&gt; **Which MITRE techniques were used?**

&gt; **What should the analyst investigate first?**</code></pre><hr><h2>🔥 One important GitHub Wiki tip</h2><p>Don't make the Wiki just look like a collection of text pages.</p><p>For the <strong>final professional version</strong>, add these visuals:</p><pre><code class="language-text">Home
 ├── Dashboard screenshot
 ├── Architecture diagram
 └── Example attack path

SOC Dashboard
 ├── Overview screenshot
 ├── Threat Explorer screenshot
 └── Attack Graph screenshot

Attack Path Detection
 └── Attack graph image

Model Evaluation
 └── Confusion matrix / ROC curve

MITRE ATT&amp;CK
 └── Technique visualization</code></pre><p>That will make the repository look much more like a <strong>real cybersecurity engineering project</strong> rather than a college project.</p><p>And one correction to keep in mind: your current attack-path demo has <strong>3-event simulated chains</strong>, so don't present the longer 7-step chain in the Wiki as a result your current engine actually detected. Label it as an <strong>illustrative example</strong> if you include it. This keeps the documentation technically honest.</p></body></html>