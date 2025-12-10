---

# 🧠 **ML System Failure Postmortem Templates**

*A structured set of templates for investigating, documenting, and preventing ML system failures.*
These are exactly the style Amazon S-team & senior engineering orgs expect.

---

# 📑 **Table of Contents**

- [📌 Postmortem Philosophy](#-postmortem-philosophy)
- [📌 Template A — Model Degradation Incident](#-template-a--model-degradation-incident)
- [📌 Template B — Data Corruption or Drift Incident](#-template-b--data-corruption-or-drift-incident)
- [📌 Template C — Latency or SLA Violation Incident](#-template-c--latency-or-sla-violation-incident)
- [📌 Template D — Routing / Optimization Failure](#-template-d--routing--optimization-failure)
- [📌 Template E — Training–Serving Skew Incident](#-template-e--trainingserving-skew-incident)

---

# 📌 **Postmortem Philosophy**

A postmortem is not about blame — it is about **reconstructing the failure precisely**, identifying systemic weaknesses, and ensuring it cannot recur.

Your template should always demonstrate:

* clarity of root cause
* depth of analysis (scientist mindset)
* systemic preventive actions
* operational understanding of ML systems

---

# 📌 **Template A — Model Degradation Incident**

**1. Summary**
What failed, when it was detected, which system was affected, and what the user/business impact was.

**2. Detection Timeline**
How the failure surfaced — alerts, monitoring, stakeholder reports, offline evaluation discrepancies.

**3. Scope of Impact**
Which geographies, customer segments, routes, or model endpoints were affected.

**4. Evidence of Degradation**
Show how metrics drifted: accuracy, calibration, slack violation rate, routing feasibility, etc.

**5. Root Cause Analysis**
Investigate:

* covariate drift
* label drift
* data leakage
* missing features
* skew between offline and online
* newly introduced preprocessing inconsistencies

Clearly explain which specific factor caused the degradation.

**6. Contributing Factors**
Secondary reasons the incident became worse: weak monitoring, partial rollout issues, insufficient guardrails.

**7. Immediate Mitigation**
Rollback model, switch to baseline, disable risky features, tighten thresholds.

**8. Long-Term Remediation**
Retraining plans, better feature pipelines, updated calibration, better drift detection.

**9. Preventive Guardrails**
Add new checks, dashboards, alerts, validation tests, versioning requirements.

---

# 📌 **Template B — Data Corruption or Drift Incident**

**1. Summary**
Describe the corruption (missing data, malformed columns, mislabeled rows, unit mismatch).

**2. First Signs**
Unexpected metric behavior, schema violations, spike in nulls, distribution shifts.

**3. Blast Radius**
List tables, models, downstream consumers, dashboards, and training pipelines impacted.

**4. Source of Corruption**
Was it ingestion, ETL, upstream service, experiment rollout, or schema migration?

**5. Technical Root Cause**
Explain exactly how the corruption occurred, e.g.:

* time-zone misalignment
* index shifting
* aggregator miscounting
* silent unit conversion
* double normalization

**6. Containment Actions**
Stop retraining pipelines, deactivate real-time predictions on affected ranges.

**7. Data Recovery**
Rebuild logs, backfill from backups, re-materialize feature store tables.

**8. Fix Forward**
Implement input validators, schema versioning, data contracts, and anomaly detection alerts.

**9. Lessons Learned**
Process and infra improvements.

---

# 📌 **Template C — Latency or SLA Violation Incident**

**1. Summary**
Which SLA was violated? Latency? Throughput? Downstream dependencies?

**2. System Symptoms**
Time-outs, queue buildup, delayed routes, partial inference failures.

**3. Technical Investigation**
Identify if the bottleneck came from:

* slow feature store
* serialization overhead
* network congestion
* model inference inefficiency
* autoscaling lag
* insufficient capacity

**4. Root Cause**
A precise explanation: e.g., inference pod CPU throttling due to noisy neighbor, or large embeddings ballooning serialization time.

**5. Short-Term Fix**
Scale infra, migrate heavy features offline, enable caching, prune model.

**6. Long-Term Fix**
Rewrite inference path, migrate to ONNX/TensorRT, redesign feature store partitions, predictive autoscaling.

---

# 📌 **Template D — Routing / Optimization Failure**

**1. Summary**
Describe the routing failure: infeasible routes, late deliveries, solver blowups, unstable solutions.

**2. Inputs & Conditions**
Demand patterns, time windows, traffic conditions, depot constraints.

**3. Solver/Model Behavior**
Branching explosion? Oscillating local search? RFM warm-start collapse?

**4. Root Cause**
Examples:

* poor clustering
* inaccurate travel-time estimation
* brittle slack distribution
* inconsistent precedence constraints
* incorrect depot assignments

**5. Mitigation**
Switch to fallback heuristics, enforce feasibility-first routing, prune unstable edges.

**6. Preventive Steps**
Integrate constraint prediction, world-model simulation, robust slack modeling, or ML-guided branching.

---

# 📌 **Template E — Training–Serving Skew Incident**

**1. Summary**
The model behaves differently offline vs online.

**2. Failure Evidence**
Calibration divergence, sharp prediction jumps, erratic confidence.

**3. Investigation**
Compare training transforms vs serving transforms:

* missing normalization
* inconsistent bucket boundaries
* outdated vocab or embedding schema
* unit conversions mismatched

**4. Root Cause**
Pinpoint exactly which transform mismatched.

**5. Mitigation**
Sync pipelines, redeploy preprocessing, validate parity before rollout.

**6. Prevention**
Introduce automated parity tests in CI/CD.

---

