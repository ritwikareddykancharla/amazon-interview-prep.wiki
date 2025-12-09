---

# 🧠 **Optimization & Operations Research — Amazon Interview Q&A (Complete + Detailed)**

This page focuses on the way Amazon expects Applied Scientists to talk about optimization: intuition-first, constraint-aware, algorithmic reasoning without textbook jargon.

---

# 📑 **Table of Contents**

- [📌 What is a MILP?](#-what-is-a-milp)
- [📌 LP Relaxation](#-lp-relaxation)
- [📌 Branch and Bound (Intuition)](#-branch-and-bound-intuition)
- [📌 Why MILPs Explode at Scale](#-why-milps-explode-at-scale)
- [📌 Feasibility vs Optimality](#-feasibility-vs-optimality)
- [📌 Classical Routing Problems](#-classical-routing-problems)
- [📌 Heuristics & Metaheuristics](#-heuristics--metaheuristics)
- [📌 Column Generation (High-Level)](#-column-generation-high-level)
- [📌 Warm-Starting Solvers](#-warm-starting-solvers)
- [📌 How Optimization Integrates With ML](#-how-optimization-integrates-with-ml)

---

# 📌 **What is a MILP?**

A Mixed Integer Linear Program is an optimization problem where some variables are continuous and others must take discrete values. Despite looking simple—linear objective, linear constraints—the presence of integer variables makes the solution space **combinatorial**.

MILPs encode real-world decision problems extremely well because constraints are explicit and interpretable. In logistics and routing, MILPs capture feasibility rules like capacity, time windows, precedence, and assignment.

Amazon wants candidates who understand that MILPs aren't hard because they’re “mathy,” but because their search space grows exponentially as constraints and integer variables increase.

---

# 📌 **LP Relaxation**

LP relaxation means temporarily allowing integer variables to take continuous values. This converts the MILP into a standard linear program, which is much easier to solve.

Why it matters:

* The LP solution provides a **lower bound** for minimization problems.
* It guides Branch & Bound by telling the solver which branches are promising.
* Relaxations reveal structural issues: if relaxation is too loose, solving the MILP becomes harder because fractional solutions give weak guidance.

Amazon expects you to articulate LP relaxation as a **tool for bounding and guiding search**, not as an academic detail.

---

# 📌 **Branch and Bound (Intuition)**

Branch and Bound is how most modern MILP solvers operate.

Intuition:

1. Solve the LP relaxation.
2. If the LP is infeasible → prune the branch.
3. If the LP solution is integral → it's a candidate solution.
4. If it’s fractional, **branch** on a variable (e.g., x = 0 or x = 1).
5. Use bounds to prune any branch that can’t beat the current best solution.

The power comes not from brute-force search, but from **pruning massive regions of the search tree** using mathematical bounds.

Amazon likes when candidates show this mental model: *“The solver explores possibilities only when needed and eliminates the rest using bounds.”*

---

# 📌 **Why MILPs Explode at Scale**

MILPs become difficult when:

* the number of integer variables grows
* constraints interact combinatorially
* time windows or sequencing constraints induce ordering relationships
* graph structures become large (common in routing)

Even when constraints are linear, the underlying search space grows exponentially.

Routing problems (like VRP or TSP variants) are particularly brutal because:

* each additional node multiplies the number of potential routes
* time windows force ordering
* capacities create additional combinatorial links

This is why Amazon invests in heuristics, approximations, and ML-based warm-starting.

---

# 📌 **Feasibility vs Optimality**

Amazon interviewers often ask:
**“In large-scale optimization, what matters more: feasibility or optimality?”**

The correct intuition:

* **Feasibility** is mandatory. A route that violates capacity or time windows is operationally unusable.
* **Optimality** is often flexible. Amazon prefers “feasible and good enough” over “optimal but too slow.”

The job of an applied scientist is often to:

* guarantee feasibility
* reduce solution latency
* produce consistently good solutions, even if not perfectly optimal

This is why surrogate models (like RFM), heuristics, and warm-starts matter so much.

---

# 📌 **Classical Routing Problems**

Understanding these is essential:

### Traveling Salesman Problem (TSP)

Find the shortest tour visiting all nodes once. Canonical NP-hard problem, core of routing.

### Vehicle Routing Problem (VRP)

Generalization of TSP with multiple vehicles, capacities, and depots.

### VRPTW (Time Windows)

Adds time windows → orders must be served within intervals. Makes branching dramatically more complex.

### Multi-Commodity Flow

Models how multiple types of demand move through a network; relevant for supply chain.

### Facility Location

Choose facility placement to minimize supply + operating costs. Amazon asks this often for network design interviews.

Amazon doesn't need proofs — they want intuition:
**“These problems look simple, but grow explosively because adding one node unlocks exponentially more valid configurations.”**

---

# 📌 **Heuristics & Metaheuristics**

When Amazon asks: *“How would you solve this quickly at scale?”*
They expect **heuristics**, not exact solving.

### Heuristics

* greedy construction
* nearest neighbor
* Clarke–Wright savings
* local search

These are cheap, produce feasible solutions fast, and provide warm-starts.

### Metaheuristics

* simulated annealing
* tabu search
* genetic algorithms

These explore a larger portion of the space without brute force.

**Amazon expects candidates to acknowledge:**
Heuristics trade optimality for speed, but in logistics, speed often **is** the objective.

---

# 📌 **Column Generation (High-Level)**

Amazon sometimes probes if you can explain this without formulas.

Column generation solves massive LPs by:

* starting with a small subset of variables (“columns”)
* solving a restricted problem
* asking a subproblem to generate new promising variables
* iterating until no improving columns exist

Used heavily in routing with time windows.
The key idea: **don’t consider every possible route at once — generate only useful ones.**

---

# 📌 **Warm-Starting Solvers**

One of the most Amazon-relevant topics.

Warm-starting means providing the solver with:

* a feasible solution,
* partial variable assignments, or
* good heuristic routes

so it can start from a strong baseline instead of exploring from scratch.

Warm-starts massively reduce latency, which is critical for real-time systems in transportation and fulfillment.

ML-based warm-starts (like RFM’s diffusion prior or NROM) are a major innovation because they:

* prune useless branches early
* guide the solver toward promising regions
* ensure feasibility quickly
* reduce total branch count

If you mention this insight, Amazon interviewers will love you.

---

# 📌 **How Optimization Integrates With ML**

Amazon deeply values candidates who understand how ML and OR work together.

Key perspectives:

* ML models can estimate costs, travel times, delays → input parameters to MILPs.
* ML can generate initial feasible solutions → warm-start.
* ML can approximate feasibility or prune branches.
* ML models can replace parts of the optimization loop entirely via surrogate modeling (like your RFM).

This is the **future of applied science at Amazon** — ML makes OR tractable at scale.

---
