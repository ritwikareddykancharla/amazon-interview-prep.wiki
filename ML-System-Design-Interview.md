# 📌 ML System Design Interview — Question Types & How to Answer (L6 Guide)

This page explains the **five categories** of ML System Design questions Amazon asks in Senior Applied Scientist (L6) interviews and exactly **how to answer each class** with deep, structured reasoning.

---

## Table of Contents

- [📌 Category 1 — Prediction System Design](#-category-1--prediction-system-design)
- [📌 Category 2 — Real-Time ML + Feature Pipelines](#-category-2--real-time-ml--feature-pipelines)
- [📌 Category 3 — ML + Decision System Integration (Routing/Optimization)](#-category-3--ml--decision-system-integration-routingoptimization)
- [📌 Category 4 — Monitoring, Drift & Feedback Loops](#-category-4--monitoring-drift--feedback-loops)
- [📌 Category 5 — Scalability, Latency & Cost Trade-Offs](#-category-5--scalability-latency--cost-trade-offs)
- [📌 Recap — The 5 System Design Question Types](#-recap--the-5-system-design-question-types)

---

# 📌 Category 1 — Prediction System Design

**Examples:**
- “Design an ETA prediction system.”  
- “Design a demand forecasting system.”  
- “Design a ranking or scoring system.”  

## How to Answer (L6 Template)

### 1. Define the objective & metrics  
Clarify the operational goal: SLA reduction, calibration, cost impact, decision quality.

### 2. Describe the training pipeline  
Include:
- feature engineering strategy  
- point-in-time correctness  
- label construction issues (GPS noise, timestamp drift)  

### 3. Describe the online inference pipeline  
Include:
- latency budget (p95 / p99)  
- caching strategies  
- fallback rules  
- batch vs single-query inference  

### 4. Monitoring & drift  
Discuss:
- input drift  
- output drift  
- calibration drift  
- SLA violation alerts  

### 5. Safety & failure modes  
Mention:
- circuit breakers  
- backup heuristics  
- shadow deployments  

This template answers 90% of Amazon’s prediction-system questions.

---

# 📌 Category 2 — Real-Time ML + Feature Pipelines

**Examples:**
- “How do you build a real-time feature pipeline?”  
- “Design a low-latency model serving system.”  
- “Ensure training–serving consistency.”  

## How to Answer

### 1. Split offline vs online features  
Explain:
- offline features cached in memory  
- real-time features streamed via Kinesis/Kafka  

### 2. Feature store architecture  
Cover:
- versioning  
- freshness guarantees  
- point-in-time correctness  
- TTL and backfills  

### 3. Latency handling  
Discuss:
- microbatching  
- GPU warm pools  
- quantization  
- model distillation  
- caching  

### 4. Fault tolerance  
Include:
- fallback model  
- degraded mode  
- canarying  

### 5. Stability  
Describe:
- SLA budgets  
- proactive load shedding  
- safe failure paths  

---

# 📌 Category 3 — ML + Decision System Integration (Routing/Optimization)

**Examples:**
- “Design a hybrid ML + routing solver system.”  
- “How does ML interact with optimization decisions?”  
- “Use ML to accelerate a MILP solver.”  

## How to Answer

### 1. Separate prediction from decision  
State clearly:
“ML predicts, solver decides.”

### 2. Describe the hybrid architecture  
Include:
- prediction modules (ETA, demand, feasibility)  
- surrogate solver (transformers, diffusion)  
- classical solver (MILP, heuristics)  

### 3. Failure-mode awareness  
Discuss:
- infeasible warm starts  
- solver trapped in poor basins  
- ML overconfidence  
- distribution shift at scale  

### 4. Evaluation  
Cover:
- solver time reduction  
- cost gap  
- feasibility rate  
- robustness under perturbation  

### 5. Scalability  
Mention:
- parallel sampling  
- LP relaxation shortcuts  
- beam search or LNS hybrids  

This category is especially important for routing/optimization teams.

---

# 📌 Category 4 — Monitoring, Drift & Feedback Loops

**Examples:**
- “How would you detect drift in an ETA model?”  
- “How do you prevent feedback loops?”  
- “How do you design reliable monitoring for a surrogate solver?”  

## How to Answer

### 1. Define drift types  
- input drift  
- label drift  
- prediction drift  
- calibration drift  
- decision-distribution drift (critical for routing systems)  

### 2. Monitoring signals  
Include:
- PSI / KS tests  
- calibration curves  
- SLA violations  
- constraint violation frequency  

### 3. Feedback loops  
Explain:
- predictions → decisions → new data → biased learning  

Mitigations:
- shadow evaluation  
- delayed labels  
- exploration noise  
- periodic model recalibration  

### 4. Retraining triggers  
Use:
- metric-based triggers  
- schedule-based retraining  
- emergency rollback  

---

# 📌 Category 5 — Scalability, Latency & Cost Trade-Offs

**Examples:**
- “Your model is too slow; how do you optimize inference?”  
- “How do you scale to 10x traffic?”  
- “What if GPU cost becomes prohibitive?”  

## How to Answer

### 1. Identify the bottleneck  
Could be:
- model size  
- feature fetching  
- GPU cold starts  
- network latency  
- serialization cost  

### 2. Optimization strategies  
Include:
- distillation  
- quantization  
- pruning  
- batching  
- caching  
- approximate retrieval  
- distributed serving  

### 3. Cost–quality trade-offs  
Explain when:
- approximate inference is acceptable  
- you need a tiered model  
- you fall back to heuristics  

### 4. Failure mode reasoning  
Amazon loves:
“If inference quality drops, downstream decisions degrade.”

Show awareness of end-to-end system implications.

---

# 📌 Recap — The 5 System Design Question Types

| Category | What They Test | How You Win |
|---------|----------------|--------------|
| Prediction Systems | Can you design end-to-end ML pipelines? | Clear pipeline + monitoring + safety |
| Real-Time Systems | Can you operate under latency & consistency constraints? | Feature store + inference optimization |
| ML + Decision Systems | Can you integrate ML into OR/optimization? | Hybrid architecture + failure awareness |
| Monitoring & Drift | Are you a responsible senior scientist? | Drift taxonomy + mitigation |
| Scalability & Cost | Do you think like an engineer? | Bottlenecks + trade-offs |

---

If you want, I can generate:

- A full **mock ML System Design interview** (Q + perfect L6 answers)  
- A version of this in your **wiki sidebar format**  
- A **10-system-design-question practice set**  

Just tell me what you want next.
