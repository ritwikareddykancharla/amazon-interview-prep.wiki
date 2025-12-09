# **AMAZON APPLIED SCIENTIST — INTERVIEW CHEAT SHEET**

*(Routing, Optimization, ML, RFM-aligned)*

Structured to match L5–L6 Applied Scientist evaluation: ML breadth, ML depth, OR, coding, system intuition, and model explanation.

---

# ⭐️ **PART 1 — MACHINE LEARNING BREADTH**

### **1. Supervised Learning & Bias/Variance**

* Bias–variance decomposition
* Underfitting vs overfitting
* Regularization (L1/L2), early stopping
* Cross-validation logic
* Why L1 → sparsity, why L2 → stability
* When to use logistic vs linear vs tree models

### **2. Common Models & Failure Modes**

* Linear models / GLMs
* Trees, random forest, gradient boosting
* SVM (kernels, margins)
* kNN (curse of dimensionality)
* Clustering: k-means, GMM
* Dimensionality reduction: PCA, t-SNE, UMAP (intuition)

### **3. Evaluation Metrics**

* RMSE / MAE
* Precision / Recall / F1
* AUC
* Brier score (calibration)
* Ranking metrics (NDCG, MRR)

Important reasoning points:

* Accuracy is weak for imbalance
* Metric selection should reflect business cost structure

### **4. Feature Engineering**

* Categorical handling (one-hot vs embeddings)
* Scaling requirements (SVM, KNN, LR)
* Missing data strategies
* Data leakage patterns

---

# ⭐️ **PART 2 — MACHINE LEARNING DEPTH**

### **1. Deep Learning Fundamentals**

* Backpropagation and chain rule
* Initialization (Xavier/He)
* Normalization (BatchNorm, LayerNorm)
* Optimizers: SGD, Adam, AdamW, momentum
* Why AdamW improves generalization
* Loss landscape intuition

### **2. Transformers**

* Self-attention
* Multi-head attention
* Positional encodings
* Scaling behavior and O(n²) cost
* MoE and scaling effects
* Constraint-learning intuitions relevant to routing

### **3. Diffusion Models**

* Forward noising
* Reverse denoising
* Score estimation
* How diffusion improves MILP warm-starts
* Diverse feasible sample generation

### **4. World Models (Mamba/SSMs)**

* Latent state transitions
* Representation learning
* Multi-step rollouts
* Comparison vs transformers for long horizons

---

# ⭐️ **PART 3 — OPTIMIZATION & OPERATIONS RESEARCH**

### **1. MILPs**

* Objective, constraints, integrality
* LP relaxation
* Branch & Bound intuition
* Cutting planes
* Duality (high level)

### **2. Scalability Issues**

* Combinatorial explosion
* Time-window constraints
* Capacity + precedence
* Distributional shift in logistics

### **3. Routing Problems**

* TSP
* VRP / VRPTW
* Facility location
* Multi-commodity flow
* Matching
* Shortest paths (Dijkstra, Bellman–Ford)

### **4. Approximation & Heuristics**

* Greedy
* Local search
* Simulated annealing
* Tabu search
* Lagrangian relaxation

Heuristics expected in “solve this quickly” discussions.

---

# ⭐️ **PART 4 — RFM INTERVIEW NARRATIVE**

### **High-Level Pitch (30 seconds)**

“RFM functions as a neural surrogate solver for routing MILPs. It combines a MILP-aware encoder, a transformer-based surrogate optimizer, a diffusion prior for feasible samples, an NROM initializer, and a world model for multi-step dynamics. The system approximates feasibility, generates warm-starts, and models downstream effects for large-scale routing.”

### **Technical Depth (90 seconds)**

* MILP encoder → structure retention
* MILP-Transformer → primal–dual-inspired refinement
* Diffusion prior → feasible sample distribution
* NROM → initialization
* World model → long-horizon effects
* Core benefit → latency-friendly surrogate for repeated solve patterns

### **Key Line**

“I’m not replacing MILPs — I’m amortizing them.”

---

# ⭐️ **PART 5 — CODING (PYTHON / ALGORITHMS)**

Expected difficulty: medium-level correctness-focused coding.

### **Topics**

* Hashmaps
* Sorting patterns
* Two-pointers
* Sliding window
* DFS / BFS
* Graph shortest paths
* Union-Find
* Topological sort

### **Practice Problems**

* Course schedule
* Knapsack / coin change
* Clone graph
* K closest points
* Merge intervals

Communication and clarity matter more than speed.

---

# ⭐️ **PART 6 — AMAZON BEHAVIORAL (LP FRAMEWORK)**

Use STAR with explicit business impact.

### **Key Leadership Principles**

* Dive Deep
* Think Big
* Invent & Simplify
* Deliver Results
* Earn Trust
* Bias for Action

Prepare multiple stories per LP.

---

# ⭐️ **2-WEEK STUDY PLAN**

### **Week 1**

* ML breadth
* OR fundamentals
* Transformer depth review
* Coding (30 min/day)

### **Week 2**

* RFM pitch refinement
* Diffusion + world models review
* Behavioral stories
* Mock interviews

---

# **Optional Add-Ons**

* 1-page cheat sheet
* Flashcards
* Mock interview scripts
* RFM Q&A bank
* Custom timeline

---


