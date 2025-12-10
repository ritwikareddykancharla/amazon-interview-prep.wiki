---

# **MOCK INTERVIEW ROUND 1 — ML + Routing Depth (45 mins)**

---

## **Q1.**

You’re training an ETA prediction model for a last-mile delivery system. After deployment, you observe that average MSE is low, but customers are complaining about lateness.

**Why can this happen, and how do you diagnose it?**
(Answer in 4–6 sentences. Then I will follow up.)

---

## **Q2.**

Imagine your RFM surrogate solver produces feasible solutions on 90% of small problem instances, but only 40% on large ones.

Walk me through a **scientific debugging process** to identify whether the issue is:

1. capacity of the architecture,
2. data distribution mismatch,
3. or lack of constraint-awareness.

---

## **Q3.**

Explain **why Transformers work well for routing**, but also their weaknesses.
Convince me that you *understand* the constraints.

---

## **Q4.**

Suppose your diffusion warm-start model outputs highly diverse tours, but most violate time windows.
What modifications would you make?

---

## **Q5.**

Your world model rollouts diverge after ~8 steps.
How do you stabilize them?

---

Stop after each answer. I will critique and then pressure you with follow-ups.

---

# 🔧 **MOCK INTERVIEW ROUND 2 — OR + Optimization (30 mins)**

## **Q6.**

Explain branch-and-bound to a junior engineer in a way that highlights why routing MILPs explode in complexity.

---

## **Q7.**

Why does adding *time windows* make a VRP orders of magnitude harder?
What structure breaks?

---

## **Q8.**

You’re given a CVRPTW instance. Solver runs 25 minutes. Business requirement is 30 seconds.
List at least **three distinct solution approaches** and tell me which you choose.

---

## **Q9.**

When does LP relaxation *fail* to give meaningful bounds?
How do you fix it?

---

# 🖥️ **MOCK INTERVIEW ROUND 3 — ML System Design (45 mins)**

## **Q10.**

Design a real-time routing ETA model + solver interaction pipeline.
Explain:

* where features come from
* how you ensure latency
* monitoring
* how to prevent cascading failures

---

## **Q11.**

Your model causes ETA inflation during peak hours.
You suspect feedback loops.
What’s your framework for diagnosing ML-system drift in logistics?

---

## **Q12.**

You must ship a surrogate solver with strict latency budget (100ms).
What are the engineering failure modes?

---

# 🧠 **MOCK INTERVIEW ROUND 4 — Behavioral (LP-heavy)**

STAR format, but concise.

## **Q13. Ownership**

Tell me about a time you disagreed with a modeling direction and took ownership to fix it.

---

## **Q14. Dive Deep**

Tell me about a technically complex failure you investigated.

---

## **Q15. Deliver Results**

Tell me a time when timelines were impossible but you shipped anyway.

---
