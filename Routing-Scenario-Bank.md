---

# 🧠 **Routing Scenario Bank — Amazon “What Would You Do?” (Routing, MILP, Optimization Edition)**

*20 deeply realistic scenario prompts + full reasoning.*

---

# 📑 **Table of Contents**

- [📌 Route Feasibility, Failures, and Constraint Violations](#-route-feasibility-failures-and-constraint-violations)
- [📌 Scaling, Latency, and Re-optimization Scenarios](#-scaling-latency-and-re-optimization-scenarios)
- [📌 Time Windows, Capacity, and Multi-Constraint Interaction](#-time-windows-capacity-and-multi-constraint-interaction)
- [📌 Routing Under Uncertainty & Stochastic Conditions](#-routing-under-uncertainty--stochastic-conditions)
- [📌 Surrogate Models, Learning-Augmented Routing, & RFM Integration](#-surrogate-models-learning-augmented-routing--rfm-integration)
- [📌 Operational Edge Cases & Real-World Failure Modes](#-operational-edge-cases--real-world-failure-modes)

---

# 📌 **Route Feasibility, Failures, and Constraint Violations**

---

## **Scenario 1 — The solver keeps producing routes that violate time windows for a small subset of nodes. What do you do?**

The first step is understanding *where* and *why* violations occur. Often, time-window issues cluster around:

* nodes with tight windows,
* high-congestion edges,
* late deliveries whose slack deteriorates as earlier delays accumulate.

I’d examine whether the travel-time estimates fed to the solver are outdated — even a small underestimation can propagate large violations. If travel times aren't the issue, I’d inspect the constraint definition: are late penalties too soft? Is the solver optimizing cost over feasibility?

In practice, the fix is usually **tightening feasibility penalties** or incorporating slack-aware features. Another effective approach is to warm-start with solutions that prioritize sequence stability around tight nodes.

Finally, I’d add a validation layer: highlight nodes at risk of violation so the solver can branch earlier on them.

---

## **Scenario 2 — Some routes look feasible but become infeasible when executed due to accumulated delays.**

This indicates the planning pipeline isn’t modeling **dynamic travel-time inflation** or **route execution uncertainty**.

I’d introduce a delay propagation model — essentially what your world model does — to estimate how early delays ripple across later stops. Solutions with fragile slack would be down-ranked.

In the short term, add robustness penalties: routes that use more than X% of available slack should be deprioritized. Long term, integrate a world model to simulate execution.

---

## **Scenario 3 — Only a few routes consistently violate vehicle capacity.**

Capacity violations often hint at:

* inaccurate demand estimation,
* missing pickups/dropoffs logic,
* rebalancing under multi-depot constraints,
* or poor clustering.

I’d verify demand aggregation logic first. If correct, I’d check cluster formation: maybe the solver groups dense areas but underestimates route length or vehicle constraints.

Fix: adjust clustering heuristics or add a constraint that balances load earlier in the solution pipeline.

---

# 📌 **Scaling, Latency, and Re-optimization Scenarios**

---

## **Scenario 4 — Re-optimization is required every 5 minutes, but the MILP solver takes 2 minutes.**

This is a classic Amazon problem.

First, you accept that exact optimization isn’t feasible under such frequency. You need amortization:

* warm-starting from previous solutions,
* using RFM to propose candidate routes quickly,
* reducing the MILP to only unstable subregions.

I’d split the problem: freeze stable regions of the network and re-solve only areas affected by new disruptions. This “local re-optimization” cuts complexity dramatically.

Long term, move to a hybrid pipeline: RFM predicts warm-starts, MILP repairs feasibility.

---

## **Scenario 5 — The number of stops per route is increasing and solver time grows superlinearly.**

Routing problems scale badly: solve times often blow up exponentially.

I’d begin by clustering: break the problem into geographically coherent subproblems. Then solve subproblems and merge them using heuristics.

You can also reduce MILP variable count by:

* aggregating nodes temporarily,
* approximating distances with low-rank embeddings,
* pruning infeasible edges beforehand.

Another technique: run a fast heuristic to get a decent baseline, then polish with MILP.

---

## **Scenario 6 — The system must recompute routes under strict latency (<1 second). Is exact optimization realistic?**

No. Under 1 second, you should not attempt a full MILP.

You need:

* precomputed neighborhood structures,
* RFM-generated warm-starts,
* a fast heuristic or local search engine,
* incremental update strategies rather than full solves.

Then ideally use solver only for feasibility repair.

This is how real routing engines at scale behave.

---

# 📌 **Time Windows, Capacity, and Multi-Constraint Interaction**

---

## **Scenario 7 — Tight time windows cause solver instability. Small input changes produce large route changes.**

This is instability due to **knife-edge feasibility**: small perturbations push solutions across constraint boundaries.

I’d:

* soften time windows if business allows (soft constraints with penalties),
* add stability penalties to discourage drastic changes,
* warm-start from previous solutions,
* add slack-embedding features so the model learns which stops require stable ordering.

Ultimately, you want to avoid “brittle” solutions.

---

## **Scenario 8 — Time windows and capacity constraints interact in complex ways, causing infeasible branching.**

Here, the solver is overwhelmed exploring infeasible combinations because constraints interact non-linearly.

Solution:

* add feasibility predictors (RFM head predicting violation probabilities),
* guide branching using feasibility likelihoods,
* prune early via learned constraint masks,
* cluster stops by time-window structure.

This reduces wasted solver effort.

---

## **Scenario 9 — Partial routes are feasible, but assembling them into a full solution violates constraints.**

This is a classical compositional failure: feasible subroutes don’t guarantee global feasibility.

Fix:

* impose global consistency checks earlier,
* use surrogate models to predict whether partial assemblies can extend into feasible full routes,
* penalize fragmentation in the objective,
* restrict partial solutions to respect a consistent ordering structure.

---

# 📌 **Routing Under Uncertainty & Stochastic Conditions**

---

## **Scenario 10 — Predictions depend heavily on ETA estimates, but ETA uncertainty increases during peak hours.**

Uncertainty must be explicitly modeled.

I’d incorporate:

* stochastic travel-time distributions,
* slack-based robustness penalties,
* scenario sampling for worst-case estimation,
* or ensemble models for ETA prediction variance.

Solutions should be resilient under variance — not tightly optimized for mean ETAs.

This is exactly where world-model–based reasoning shines.

---

## **Scenario 11 — Real-time delays invalidate planned routes. How do you adapt?**

Re-optimization is necessary, but should be **localized**.
Instead of recomputing everything, identify:

* which edges/stops are impacted,
* propagate delays forward,
* re-solve only subroutes that fall below slack threshold.

Local re-optimization reduces disruptions and latency.

---

## **Scenario 12 — You must choose between a route that is shorter on average and one that is more reliable under uncertainty.**

The correct choice depends on business priorities.

If SLA breaches are expensive, reliability > raw cost.
I would compute expected cost under uncertainty and add a reliability penalty.

A world model helps by simulating worst-case sequences.

---

# 📌 **Surrogate Models, Learning-Augmented Routing, & RFM Integration**

---

## **Scenario 13 — RFM generates diverse warm-starts, but some are consistently low-quality.**

I’d introduce a **feasibility and cost-ranking head**. Before passing samples to MILP, rank them using:

* predicted cost,
* predicted violation probabilities,
* stability score (via world model).

Only the top-K pass through.
This dramatically reduces solver noise.

---

## **Scenario 14 — Diffusion generates warm-starts that are feasible but not cost-effective.**

The diffusion prior may not be cost-sensitive enough.

Fix:

* incorporate cost-guided sampling,
* fine-tune the diffusion using weighted denoising loss aligned to cost,
* add reinforcement or preference-based optimization to steer toward lower-cost modes.

---

## **Scenario 15 — Transformer surrogate solver refines well, but gets stuck in local minima.**

Local minima are common in non-convex problems.

I’d create **multiple refinement trajectories**, each starting with a different noise level or permutation. The solver then picks the best refined candidate.

This parallels multi-start local search in classical heuristics.

---

## **Scenario 16 — RFM improves solve time but occasionally generates unstable, flip-floppy route orders.**

Instability typically means the model is optimizing cost but ignoring re-optimization continuity.

I’d:

* add stability regularization,
* include previous-step routes as conditioning,
* enforce hysteresis thresholds: only consider changes with meaningful improvements.

---

# 📌 **Operational Edge Cases & Real-World Failure Modes**

---

## **Scenario 17 — The model suggests a route that’s technically feasible but unrealistic for drivers.**

Feasibility ≠ practicality.

Drivers prefer:

* smoother routes,
* fewer backtracks,
* natural spatial progression.

I’d incorporate a driver-comfort heuristic or constraint, or train RFM on routes that reflect operational realities rather than purely optimal tours.

---

## **Scenario 18 — Weather or road closure events disrupt many edges at once.**

Re-optimization must incorporate temporary edge removals, but doing this brute-force causes solver explosion.

I’d collapse impacted zones, treat them as a macro-node, and re-route around them. Use local heuristics + surrogate models to identify feasible detours rapidly.

---

## **Scenario 19 — Overlapping delivery windows produce a funnel bottleneck.**

When many stops share the same narrow time window, routes become brittle.

I’d pre-allocate these stops to certain vehicles based on slack and distance, reducing solver branching. Or, increase flexibility by allowing controlled lateness penalties.

---

## **Scenario 20 — Real-time dispatch system must merge dynamically incoming stops with ongoing routes.**

A static solution approach collapses here.

I’d use an incremental routing strategy:

* maintain active route states,
* simulate insertion cost for new stops in real time,
* update local segments only,
* evaluate feasibility using RFM’s feasibility head.

This mimics insertion heuristics but augmented with learned structure.

---
