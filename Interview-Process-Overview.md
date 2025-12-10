# 📌 Sr. Applied Scientist (L6) — Interview Process Overview

This page explains the actual interview loop for Amazon Senior Applied Scientist (L6) roles in Routing, Optimization, Forecasting, and Applied ML teams.

---

## Table of Contents

- [📌 Overview of the L6 Loop](#-overview-of-the-l6-loop)
- [📌 ML Technical Interview (Breadth + Depth)](#-ml-technical-interview-breadth--depth)
- [📌 ML System Design Interview](#-ml-system-design-interview)
- [📌 Optimization / OR Interview](#-optimization--or-interview)
- [📌 Coding Interview](#-coding-interview)
- [📌 Behavioral / Leadership Principles Interview (Bar Raiser)](#-behavioral--leadership-principles-interview-bar-raiser)
- [📌 Optional Research Deep Dive](#-optional-research-deep-dive)
- [📌 Summary Table](#-summary-table)

---

# 📌 Overview of the L6 Loop

A Senior Applied Scientist (L6) loop typically consists of five interviews:

- ML Technical (Breadth + Depth)  
- ML System Design  
- Optimization / OR  
- Coding (Python + Algorithms)  
- Behavioral (Bar Raiser)

Some science-heavy teams add a Research Deep Dive.

L6 expectations are substantially higher than L5: Amazon expects technical leadership, mature trade-off reasoning, and ability to design scalable systems.

---

# 📌 ML Technical Interview (Breadth + Depth)

This interview evaluates whether you have:

1. Broad ML fundamentals (generalization, regularization, metrics, optimization)  
2. Deep expertise in at least one area (Transformers, Diffusion, Optimization-aware ML, etc.)

You will explain models you’ve built and diagnose ML issues in depth.

Topics commonly covered:

- Bias/variance, overfitting, regularization  
- Loss functions and evaluation metrics  
- Calibration and distribution shift  
- Optimization algorithms (SGD, Adam, AdamW)  
- Data leakage and feature issues  
- Debugging offline–online mismatch  
- Deep dive into your strongest project

L6 expectations emphasize theory + operations — why your model works, how it fails, and how it behaves in production.

---

# 📌 ML System Design Interview

This is the make-or-break round for L6.

You must show you can architect robust, scalable ML systems that survive real-world constraints.

Topics include:

- Data pipelines and feature stores  
- Real-time inference and latency budgets  
- Monitoring drift, latency, anomalies  
- Shadow deployments, canary releases, rollback  
- Prediction → decision-making interactions (e.g., ETA + routing)  
- Preventing feedback loops and cascading failures

Strong candidates demonstrate:

- Engineering intuition  
- Clear trade-off reasoning  
- Awareness of second-order effects  
- Ability to design production-grade, observable systems

---

# 📌 Optimization / OR Interview

Evaluates your ability to model and solve real routing/optimization problems.

You will discuss:

- MILPs and LP relaxation  
- Branch-and-bound and cutting planes  
- Heuristics (LNS, Tabu, SA)  
- VRP, CVRP, VRPTW, Pickup & Delivery  
- Solver warm-starting  
- Hybrid ML+OR solutions  
- Latency vs quality trade-offs

L6 candidates must show:

- Constraint intuition  
- Understanding solver bottlenecks  
- Awareness of scalability issues  
- Ability to propose production-ready OR strategies

---

# 📌 Coding Interview

Amazon expects clean, correct, communicative code — not LC-Hard.

Common topics:

- BFS / DFS  
- Dijkstra’s algorithm  
- Union–find  
- Graph traversal and connectivity  
- Sorting + heaps  
- Sliding window  
- Simple DP (coin change, knapsack)

Interviewers evaluate:

- Reasoning clarity  
- Edge-case handling  
- Time/space trade-offs  
- Python fluency

---

# 📌 Behavioral / Leadership Principles Interview (Bar Raiser)

The Bar Raiser tests whether you operate at true L6 level.

LPs heavily evaluated:

- Dive Deep  
- Ownership  
- Invent & Simplify  
- Deliver Results  
- Earn Trust  
- Are Right, A Lot  
- Bias for Action  

They expect:

- Clear STAR responses  
- High technical judgment  
- Examples involving ambiguity and risk  
- Ability to influence across teams  
- Ownership of failures

This round has the highest weight.

---

# 📌 Optional Research Deep Dive

Common in teams like AGI, Last Mile, SCOT, Robotics.

They evaluate:

- Novelty of your research  
- Understanding of model internals (Transformers, Diffusion, SSMs)  
- Ability to defend architectural choices  
- Recognition of failure modes  
- Ability to propose extensions  
- Clear technical communication

---

# 📌 Summary Table

| Interview Type | Duration | Difficulty | Weight |
|----------------|----------|------------|--------|
| ML Technical | 60 min | High | High |
| ML System Design | 60 min | Very High | Very High |
| Optimization / OR | 60 min | High | High |
| Coding | 60 min | Medium | Medium |
| Behavioral (Bar Raiser) | 60 min | Very High | Very High |
| Optional Research | 60 min | Medium | Medium |
