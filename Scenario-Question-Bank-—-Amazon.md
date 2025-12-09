---

# 🧠 **Scenario Question Bank — Amazon “What Would You Do?” (Scientist Edition)**

*A collection of realistic, high-signal scenario problems + structured senior-level reasoning.*

---

# 📑 **Table of Contents**

- [📌 How to Answer Scenario Questions](#-how-to-answer-scenario-questions)
- [📌 Model Degradation & Drift Scenarios](#-model-degradation--drift-scenarios)
- [📌 Data Quality & Pipeline Failure Scenarios](#-data-quality--pipeline-failure-scenarios)
- [📌 Latency, Throughput & Real-Time Constraints](#-latency-throughput--real-time-constraints)
- [📌 Optimization & Routing Scenarios](#-optimization--routing-scenarios)
- [📌 Stakeholder, Ambiguity & Prioritization Scenarios](#-stakeholder-ambiguity--prioritization-scenarios)
- [📌 Experimentation, Metrics & A/B Testing Scenarios](#-experimentation-metrics--ab-testing-scenarios)
- [📌 On-Call or Production-Fix Scenarios](#-on-call-or-production-fix-scenarios)

---

# 📌 **How to Answer Scenario Questions**

Scenario questions test thinking **in real time**, not memory.
A strong answer always follows the same pattern:

### **1. Establish clarity**

What is the problem? What is known? What assumptions must be clarified?

### **2. Enumerate hypotheses**

List possible root causes, showing breadth and domain knowledge.

### **3. Prioritize by impact + likelihood**

Senior thinking = deciding what matters first.

### **4. Short-term mitigation**

What keeps the system safe today?

### **5. Deep investigation**

What long-term fix prevents recurrence?

### **6. Communication**

What do you tell stakeholders? When?

This structure **IS** the bar-raiser rubric.

---

# 📌 **Model Degradation & Drift Scenarios**

---

## **Scenario 1 — Model performance drops suddenly in a new region. What do you do?**

### **How a strong scientist answers:**

**1. Clarify the failure.**
Is this a calibration issue? Accuracy drop? Only on certain segments? Regressions in real-time or batch?

**2. Form hypotheses.**

* data drift (distribution shift in features)
* label drift (changed ground truth definitions)
* upstream pipeline changes
* model retraining on corrupted data
* missing or stale features
* region-specific behavior not captured in training

**3. Segment the problem.**
Break down by geography, time window, demand clusters, or node types.
Find where performance collapses.

**4. Investigate inputs before blaming the model.**
Check schema changes, missing logs, new ranges, null spikes, timezone mismatches.

**5. Reproduce offline.**
If not reproducible, examine real-time feature computation—likely drift or stale features.

**6. Short-term mitigation.**
Fallback to baseline model for affected regions.
Adjust thresholds or disable risky features temporarily.

**7. Long-term fix.**
Retrain with region-specific features, adjust sampling, regionalize the model, or incorporate covariates capturing new patterns.

**8. Communication.**
Tell stakeholders root cause, mitigation timeline, and monitoring you will add.

---

## **Scenario 2 — Your model is stable overall, but calibration drifts significantly.**

### **Approach:**

1. Check whether label definitions changed.
2. Inspect shifts in negative/positive rates.
3. Recalibrate via Platt scaling or isotonic regression.
4. Add real-time calibration monitoring.
5. Identify whether calibration is affected only in certain subgroups.
6. Investigate whether partial feature outages skewed predictions.

---

## **Scenario 3 — Your model suddenly outputs extreme values.**

Likely causes:

* schema change (column indexing mismatch)
* division by zero in preprocessing
* unit mismatch (meters vs kilometers)
* missing normalization
* overflow in embeddings

Approach: isolate failing inputs, run end-to-end with debug logs, verify training-serving parity for preprocessing.

---

# 📌 **Data Quality & Pipeline Failure Scenarios**

---

## **Scenario 4 — You discover silent data corruption affecting the last 2 weeks. What do you do?**

### Strong answer:

1. Stop automated retraining to avoid poisoning models.
2. Quantify the blast radius: which pipelines, which tables, which models.
3. Reconstruct historical data from backups if possible.
4. Trigger reprocessing for all downstream consumers.
5. Communicate outages and estimated timelines clearly.
6. Add validation rules + schema checks to prevent recurrence.

This shows ownership + Dive Deep + Deliver Results.

---

## **Scenario 5 — A key upstream feature is missing intermittently in real-time inference.**

Approach:

1. Switch to fallback/default values.
2. Quantify impact on predictions.
3. Add debug logs + counters around missing-feature rate.
4. Coordinate with upstream team to fix their emitter.
5. Add inference-time validation & alarms for future gaps.

---

# 📌 **Latency, Throughput & Real-Time Constraints**

---

## **Scenario 6 — Your inference latency must drop from 80ms to 20ms. What do you do?**

1. Measure: breakdown latency across model, feature fetch, serialization, network.
2. Remove heavy features or precompute them.
3. Quantize or distill the model.
4. Switch from Python to a compiled inference backend if necessary.
5. Introduce caching for frequent queries.
6. Co-locate inference servers with data sources.
7. Add batching if latency budget allows it.
8. Measure again and iterate.

This shows you understand **system-level ML design**.

---

## **Scenario 7 — Traffic spikes 10× unexpectedly. Predictions start timing out.**

Approach:

* autoscale horizontally
* degrade gracefully (lighter model / cached outputs)
* limit compute-heavy features
* introduce request throttling for non-critical paths
* analyze traffic pattern for underlying anomaly
* communicate to incident response channels

---

# 📌 **Optimization & Routing Scenarios**

---

## **Scenario 8 — The MILP solver takes too long when re-optimizing frequently. How do you improve performance?**

Strong answer includes multiple layers:

1. Use ML warm-starts (your RFM).
2. Use heuristics for initial route generation (savings, Clarke-Wright).
3. Precompute lower bounds.
4. Relax constraints temporarily for speed.
5. Cluster nodes to reduce instance size.
6. Cache common substructures.
7. Parallelize branch-and-bound across workers.

Shows system + optimization depth.

---

## **Scenario 9 — Your routing model produces feasible but unstable solutions (small input changes → big route changes).**

Explain stability:

* add regularization terms penalizing route volatility
* use world model to predict downstream ripple effects
* evaluate solutions over multiple perturbations
* use constraint softening to avoid brittle edges
* warm-start from previous solution to maintain continuity

---

# 📌 **Stakeholder, Ambiguity & Prioritization Scenarios**

---

## **Scenario 10 — PM asks you to add a feature you believe is harmful or noisy. How do you respond?**

1. Request clarity on the objective: what problem does the feature solve?
2. Show evidence using correlation / predictive impact / ablation.
3. Propose controlled test instead of rejecting outright.
4. If harmful, explain risks: drift, leakage, instability.
5. Document your reasoning and reach consensus.

This tests **Earn Trust + Dive Deep**.

---

## **Scenario 11 — You have multiple competing priorities and strict deadlines. How do you choose what to work on?**

Approach:

* estimate impact vs effort
* identify dependencies blocking others
* pick tasks with highest risk reduction first
* communicate trade-offs with stakeholders
* set timelines for phased delivery

This demonstrates senior prioritization.

---

# 📌 **Experimentation, Metrics & A/B Testing Scenarios**

---

## **Scenario 12 — Your A/B test shows mixed signals: primary metric up, secondary metric down. What do you do?**

1. Validate experiment setup for leakage or contamination.
2. Segment metrics by geography/order type/time.
3. Evaluate long-term trade-offs.
4. Check for Simpson’s paradox.
5. Investigate model-side explanations: calibration, bias, extreme cases.
6. Decide whether to proceed, rollback, or modify feature gates.

---

## **Scenario 13 — Sample size is too small but stakeholders want results.**

1. Explain statistical risk clearly.
2. Provide confidence intervals, not point estimates.
3. Suggest extending test or using Bayesian methods.
4. Provide “directionally correct” insights but caveat limitations.

---

# 📌 **On-Call or Production-Fix Scenarios**

---

## **Scenario 14 — Your model is causing SLA violations in production. What do you do in the first hour?**

1. Switch system to a safe fallback model.
2. Limit new traffic hitting the failing path.
3. Inspect logs and metrics for anomalies.
4. Determine scope of impact (geos, segments, pipelines).
5. Communicate status every 15–30 minutes to infra + PMs.
6. Begin narrowing root cause.

This tests **calm thinking under pressure**.

---

## **Scenario 15 — Real-time predictions start returning null values.**

1. Validate inputs: missing features? bad schema?
2. Check feature store latency/availability.
3. Check for model binary corruption or deployment misconfiguration.
4. Roll back to previous stable version.
5. Add strict input validation + alarms.

---

