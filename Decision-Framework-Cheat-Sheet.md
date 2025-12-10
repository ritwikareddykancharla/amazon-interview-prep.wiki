# 🧭 **Decision Framework Cheat Sheet**

*A single-page reasoning guide for answering ambiguous, high-pressure Amazon questions.*

---

# 📑 **Table of Contents**

- [📌 The 6-Stage Scientist Decision Framework](#-the-6-stage-scientist-decision-framework)
- [📌 Prioritization Framework](#-prioritization-framework)
- [📌 Debugging Framework](#-debugging-framework)
- [📌 Risk Assessment Framework](#-risk-assessment-framework)
- [📌 Experimentation Decision Framework](#-experimentation-decision-framework)
- [📌 Model vs Heuristic Decision Framework](#-model-vs-heuristic-decision-framework)
- [📌 When to Retrain vs When to Redesign](#-when-to-retrain-vs-when-to-redesign)

---

# 📌 **The 6-Stage Scientist Decision Framework**

This is the framework you use to answer nearly ANY Amazon scenario question clearly.

### **1. Restate the goal precisely**

What objective are we optimizing? Cost? Feasibility? SLA? Customer latency?

### **2. Enumerate the constraints**

Time windows, capacity, latency, compute budget, data availability.

### **3. Identify the uncertainty & missing information**

What must be clarified before acting?

### **4. Generate solution paths**

A good scientist proposes multiple approaches, not just one.

### **5. Evaluate trade-offs & risks**

Latency vs accuracy, stability vs optimality, feasibility vs exploration.

### **6. Recommend an actionable plan**

Tie back decisions to business impact.

This is the “structure behind senior-level thinking.”

---

# 📌 **Prioritization Framework**

When asked: *“You have multiple things to do — what comes first?”*

Use three axes:

### **1. Impact**

Which option most improves customer outcomes, SLA, or system stability?

### **2. Urgency**

Which issue blocks other teams or models? Which one is time-sensitive?

### **3. Risk Reduction**

Which issue poses the biggest systemic risk if ignored?

The optimal priority = **(high impact × high risk reduction) ÷ urgency**.

---

# 📌 **Debugging Framework**

When faced with a model/system failure:

### **1. Reproduce**

Can you replicate offline? If not → serving skew.

### **2. Localize**

Break down error by segment (region, node type, time, feature bucket).

### **3. Validate Inputs**

80% of failures come from bad input data.

### **4. Validate Processing**

Compare training and serving transforms.

### **5. Validate Model Behavior**

Calibration curves, confidence shifts, embeddings.

### **6. Validate Downstream Integration**

Thresholding? Overrides? Business rules?

This tightly matches Amazon’s “Dive Deep” expectation.

---

# 📌 **Risk Assessment Framework**

Useful for routing, logistics, and ML systems:

### **1. Identify high-cost failure modes**

e.g., time-window violations, capacity overflow, high-latency outages.

### **2. Estimate probability**

Historical rates, model confidence, simulation via world model.

### **3. Evaluate severity**

SLA breaches? Driver delays? Customer churn?

### **4. Choose mitigation strategy**

Redundancy, fallback heuristics, robust routes, conservative slack allocation.

---

# 📌 **Experimentation Decision Framework**

When deciding whether to run an A/B test or deploy directly:

### **1. Is the feature low risk?**

If yes → consider partial rollout.

### **2. Is the effect local or systemic?**

Systemic changes require strict A/B discipline.

### **3. Do you have enough data for significance?**

If not → run longer or use Bayesian sequential testing.

### **4. Are second-order effects likely?**

Especially for routing models — congestion ripple effects.

---

# 📌 **Model vs Heuristic Decision Framework**

Use ML when:

* the environment is high-dimensional
* patterns evolve over time
* heuristics fail in certain regimes
* you need amortization across millions of instances

Use heuristics when:

* constraints dominate
* computing feasibility is expensive
* interpretability is required
* latency is extremely tight (<1 sec)

Amazon LOVES when you articulate this distinction.

---

# 📌 **When to Retrain vs When to Redesign**

Retrain when:

* data drift is clear
* distribution changes but structure stays similar
* model capacity is sufficient

Redesign when:

* model saturates (no gains from retraining)
* constraints changed fundamentally
* system moved from deterministic → stochastic regime
* new business requirements invalidate old architecture

This shows *Think Big* + **scientist-level clarity**.

---
