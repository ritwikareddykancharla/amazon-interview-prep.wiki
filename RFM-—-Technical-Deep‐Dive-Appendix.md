---

# 🧠 **RFM — Technical Deep-Dive Appendix**

*A detailed breakdown of architecture, training, loss design, feasibility reasoning, sampling, and solver integration.*

---

# 📑 **Table of Contents**

- [📌 Problem Formulation & Motivation](#-problem-formulation--motivation)
- [📌 MILP Structure & Why Neural Surrogates Help](#-milp-structure--why-neural-surrogates-help)
- [📌 Architecture Overview](#-architecture-overview)
- [📌 MILP-Aware Encoder (Detailed)](#-milp-aware-encoder-detailed)
- [📌 Transformer Surrogate Solver (Detailed)](#-transformer-surrogate-solver-detailed)
- [📌 Diffusion Prior (Sampling & Warm Starts)](#-diffusion-prior-sampling--warm-starts)
- [📌 World Model (Temporal & Multi-Step Dynamics)](#-world-model-temporal--multi-step-dynamics)
- [📌 Feasibility Supervision & Constraint Modeling](#-feasibility-supervision--constraint-modeling)
- [📌 Loss Functions & Training Pipeline](#-loss-functions--training-pipeline)
- [📌 Evaluation: Metrics, Ablations, and Benchmarks](#-evaluation-metrics-ablations-and-benchmarks)
- [📌 Integration with Classical Solvers](#-integration-with-classical-solvers)
- [📌 Failure Modes & Safeguards](#-failure-modes--safeguards)

---

# 📌 **Problem Formulation & Motivation**

Routing problems such as TSP/VRP/VRPTW are typically modeled as MILPs:

* binary assignment variables
* route ordering constraints
* capacity and time windows
* travel-time–dependent costs

MILPs give exact guarantees but scale poorly. Because Amazon must repeatedly re-optimize millions of routes under live operational constraints, the classical pipeline becomes bottlenecked by **solver time**.

RFM addresses the core scalability gap:
MILPs spend most of their time *searching the space*, not *solving the problem*.
A learned surrogate can amortize repeated structure.

---

# 📌 **MILP Structure & Why Neural Surrogates Help**

Most routing MILPs share structure:

* similar constraint forms,
* similar demand/capacity relationships,
* similar route geometries,
* similar feasibility patterns.

A solver doesn’t know this — it rediscovers structure every time.

Neural surrogates help because they:

* learn typical feasible configurations,
* learn typical bottlenecks in solutions,
* learn low-energy regions of the combinatorial landscape,
* provide warm-starts that massively reduce branching.

The key advantage: **amortization**.
The more problem instances you solve, the more you recover the cost of training the surrogate.

---

# 📌 **Architecture Overview**

RFM consists of four major subsystems:

1. **MILP-aware encoder**
2. **Transformer surrogate solver**
3. **Diffusion-based warm-start generator**
4. **World model for long-horizon reasoning**

These systems interact to convert a raw routing instance into a feasible or near-feasible solution proposal that a classical solver can finalize efficiently.

---

# 📌 **MILP-Aware Encoder (Detailed)**

The encoder's job is to transform a routing instance into a structured representation that respects:

* graph topology
* travel-time/cost matrix
* vehicle capacity
* time windows
* depot structure
* node dependencies (precedence, pickup-dropoff)

### **1. Node embeddings**

Each node gets a multi-channel embedding including:

* static features (location, service time, demand)
* dynamic features (time-window slack, predicted delay risk)
* constraint features (hard bounds, precedence structure)

### **2. Edge embeddings**

Represent travel times, cost, and feasibility masks (e.g., time-window violation probabilities).

### **3. Constraint channels**

Explicit tensors represent:

* capacity constraints
* earliest/latest service times
* legal transitions
* forbidden edges
* depot return requirements

Embedding constraints directly avoids "hallucinating" invalid solutions downstream.

### **4. Graph construction**

RFM typically uses a fully connected graph, but edges may carry masks to block impossible transitions.

### **Why encoding matters**

A constraint-aware encoder forces the surrogate model to internalize **feasibility semantics**, not just spatial patterns.

---

# 📌 **Transformer Surrogate Solver (Detailed)**

The surrogate solver approximates iterative improvement. Each transformer layer simulates something analogous to a local search or primal-dual update.

### **Key architectural insights:**

### **1. Attention ≈ constraint propagation**

Nodes attend to:

* far-away nodes influencing time-window feasibility
* high-demand nodes affecting capacity utilization
* route endpoints influencing depot returns

This resembles how solvers maintain global consistency.

### **2. Multi-head specialization**

Different heads implicitly learn:

* ordering corrections
* adjacency smoothing
* constraint satisfaction
* feasibility predictions

This specialization emerges naturally because routing constraints create structured roles.

### **3. Iterative refinement**

The model outputs:

* updated node orderings
* updated successor assignments
* feasibility logits
* cost estimates

Each forward pass refines the candidate solution.

### **4. Multi-sample inference**

Running multiple refinement passes helps avoid local minima.

---

# 📌 **Diffusion Prior (Sampling & Warm Starts)**

Diffusion models generate diverse warm-starts.

### **Why diffusion works well for routing**

Routing problems have:

* multimodal solution spaces,
* multiple feasible configurations with similar cost,
* disconnected feasible regions.

A deterministic model tends to collapse to a narrow subset.

### **Diffusion pipeline:**

1. Start from random noise representing a scrambled route.
2. Iteratively denoise using the learned score function.
3. Conditioning on the encoded MILP gives structure to the sample.
4. Samples are feasible or near-feasible routes.
5. Transformer solver refines these to high-quality warm-starts.

### **Benefits:**

* diversity
* exploration of space classical heuristics miss
* faster warm-start generation
* robustness under distribution shift

### **Sampling strategy:**

Use temperature-controlled sampling + rejection sampling based on feasibility logits.

---

# 📌 **World Model (Temporal & Multi-Step Dynamics)**

The world model predicts how routing decisions propagate over time.

### **Why this matters:**

Real routing systems are dynamic:

* travel times depend on congestion
* delays accumulate nonlinearly
* last-mile variability increases uncertainty
* re-optimization happens frequently

### **Architecture:**

* latent-state transition function
* input: current route structure, predicted travel durations, load
* output: next-state prediction (ETA profiles, slack, bottlenecks)

### **Use-cases:**

* evaluate candidate solutions based on long-horizon stability
* find solutions that won't require immediate re-optimization
* incorporate uncertainty into cost estimation

This is one of the most powerful differentiators of RFM.

---

# 📌 **Feasibility Supervision & Constraint Modeling**

To reduce hallucination, RFM adds explicit supervision signals:

### **1. Feasibility logits**

For each candidate solution, predict:

* capacity violations
* time-window violations
* ordering violations
* subtour breakage probability

These signals create a "feasibility backbone."

### **2. Masked attention**

Attention masks encode impossible transitions or constraint-violating edges.

### **3. Sequence-level penalties**

Training uses constraint-aware losses that penalize invalid tours.

### **4. Feasibility classifier head**

Predicts probability that a candidate will pass MILP feasibility checks.

This gives downstream solvers high-quality warm-starts.

---

# 📌 **Loss Functions & Training Pipeline**

A typical RFM training loop includes multiple objectives:

### **1. Supervised ordering loss**

Cross-entropy over next-node prediction using optimal or near-optimal solutions.

### **2. Feasibility loss**

Penalize violations explicitly using binary cross-entropy or hinge-based penalties.

### **3. Cost regression loss**

Predict total route cost, enabling the model to internalize cost gradients.

### **4. Diffusion losses**

Standard denoising score matching loss.

### **5. Reinforcement-based fine-tuning (optional)**

Optimize expected cost using policy gradients or differentiable relaxations.

### **Training recipe:**

* large dataset of solved MILP instances
* curriculum learning from simpler → harder instances
* mix exact solutions with heuristic solutions for diversity
* heavy data augmentation

### **Inference pipeline:**

* diffusion → 5–20 candidate warm-starts
* transformer solver → refinement
* feasibility filtering
* MILP solver → finalize solution

---

# 📌 **Evaluation: Metrics, Ablations, and Benchmarks**

### **Key metrics:**

* solver speed-up (time-to-first-feasible / time-to-optimal)
* feasibility rate of warm-starts
* cost gap vs optimal
* robustness under distribution shift
* long-horizon stability (via world model)

### **Ablations:**

* remove diffusion → drops diversity & feasibility
* remove transformer layers → poor refinement
* remove world model → unstable solutions across sequential decision steps
* remove constraint embeddings → high violation rate

### **Benchmarks:**

* compare against LKH, OR-Tools, large neighborhood search
* test VRP, CVRP, VRPTW, multi-depot variants

---

# 📌 **Integration with Classical Solvers**

RFM integrates tightly with MILP or CP solvers.

### **Warm-start integration:**

* pass candidate solution as initial basis
* solver prunes huge parts of search tree
* can focus on repairing small constraint violations

### **Feasibility prediction:**

* reject low-feasibility samples early
* drastically reduces solver effort

### **Surrogate cost modeling:**

* use RFM’s predicted cost to guide branch ordering
* resembles learned heuristics

### **Impact:**

Depending on complexity, solve times reduce by:

* 3×–20× for medium-size VRP,
* 10×–50× for large VRP with time windows.

This is the real-world value proposition.

---

# 📌 **Failure Modes & Safeguards**

### **1. Distribution Shift**

Mitigation: monitoring + periodic retraining + adapt diffusion temperature.

### **2. Feasibility Drift**

Mitigation: constraint-aware losses + MILP polishing.

### **3. Mode Collapse**

Mitigation: entropy regularization + diverse sampling strategies.

### **4. Overconfidence in bad warm-starts**

Mitigation: feasibility classifier filters + solver polishing.

### **5. Latency Spikes**

Mitigation: cap inference passes; precompute embeddings.

---

