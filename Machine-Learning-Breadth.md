---

# 🧠 **Machine Learning Breadth — Amazon Interview Q&A (Full, Detailed, High-Signal)**

*A complete conceptual bank with answers phrased exactly how an L5/L6 applied scientist should answer them.*

---

# 📑 **Table of Contents**

* [[📌 Bias, Variance, Underfitting, Overfitting](https://chatgpt.com/c/6938ab31-f4a0-8324-b2fb-c8e313238b60#%F0%9F%93%8C-bias-variance-underfitting-overfitting)](#📌-bias-variance-underfitting-overfitting)
* [[📌 Regularization (L1, L2, Dropout)](https://chatgpt.com/c/6938ab31-f4a0-8324-b2fb-c8e313238b60#%F0%9F%93%8C-regularization-l1-l2-dropout)](#📌-regularization-l1-l2-dropout)
* [[📌 Classical Models & Failure Modes](https://chatgpt.com/c/6938ab31-f4a0-8324-b2fb-c8e313238b60#%F0%9F%93%8C-classical-models--failure-modes)](#📌-classical-models--failure-modes)
* [[📌 Evaluation Metrics](https://chatgpt.com/c/6938ab31-f4a0-8324-b2fb-c8e313238b60#%F0%9F%93%8C-evaluation-metrics)](#📌-evaluation-metrics)
* [[📌 Data Leakage](https://chatgpt.com/c/6938ab31-f4a0-8324-b2fb-c8e313238b60#%F0%9F%93%8C-data-leakage)](#📌-data-leakage)
* [[📌 Feature Engineering](https://chatgpt.com/c/6938ab31-f4a0-8324-b2fb-c8e313238b60#%F0%9F%93%8C-feature-engineering)](#📌-feature-engineering)
* [[📌 Handling Imbalanced Data](https://chatgpt.com/c/6938ab31-f4a0-8324-b2fb-c8e313238b60#%F0%9F%93%8C-handling-imbalanced-data)](#📌-handling-imbalanced-data)
* [[📌 Diagnosing Overfitting & Underfitting](https://chatgpt.com/c/6938ab31-f4a0-8324-b2fb-c8e313238b60#%F0%9F%93%8C-diagnosing-overfitting--underfitting)](#📌-diagnosing-overfitting--underfitting)
* [[📌 Debugging ML Models](https://chatgpt.com/c/6938ab31-f4a0-8324-b2fb-c8e313238b60#%F0%9F%93%8C-debugging-ml-models)](#📌-debugging-ml-models)
* [[📌 Train/Val/Test Splits](https://chatgpt.com/c/6938ab31-f4a0-8324-b2fb-c8e313238b60#%F0%9F%93%8C-trainvaltest-splits)](#📌-trainvaltest-splits)
* [[📌 Gradient Issues](https://chatgpt.com/c/6938ab31-f4a0-8324-b2fb-c8e313238b60#%F0%9F%93%8C-gradient-issues)](#📌-gradient-issues)
* [[📌 ML System Failures](https://chatgpt.com/c/6938ab31-f4a0-8324-b2fb-c8e313238b60#%F0%9F%93%8C-ml-system-failures)](#📌-ml-system-failures)

---

# 📌 **Bias, Variance, Underfitting, Overfitting**

### **Q: How do you distinguish underfitting vs overfitting? Explain clearly.**

The most reliable diagnostic is **train vs validation performance**:

* **Underfitting**

  * Train error: high
  * Validation error: high
  * Cause: the model is too simple to capture the relationship, lacks features, or is over-regularized.

  **Fix:**

  * Increase model capacity (trees → deeper, neural net → more layers)
  * Add informative features
  * Reduce regularization
  * Train longer

* **Overfitting**

  * Train error: low
  * Validation error: high
  * Cause: the model memorized training patterns that don’t generalize.

  **Fix:**

  * Add regularization (L1/L2/dropout)
  * Use early stopping
  * Reduce model complexity
  * Data augmentation or collecting more data

**Amazon context:** This question tests whether you can quickly diagnose issues in large-scale production models.

---

### **Q: Explain the bias–variance trade-off in detail.**

* **Bias** = error introduced because a model is too simple to capture the truth.
  High bias → model consistently wrong in the same direction → *underfitting*.

* **Variance** = error introduced because the model is overly sensitive to noise in training data.
  High variance → performance fluctuates across datasets → *overfitting*.

The trade-off:

* Increasing complexity → reduces bias but increases variance.
* Increasing regularization → reduces variance but increases bias.

**Intuition Amazon likes:**
For operational ML (forecasting, routing), *stable predictions* often matter more than minimal error.
Thus slightly higher bias can be preferred over high variance.

---

# 📌 **Regularization (L1, L2, Dropout)**

### **Q: Why does L1 create sparsity while L2 does not? Explain the math intuition.**

* **L1 penalty** has a constant gradient that does not shrink as the weight gets smaller.
  This means even tiny weights feel a strong force pushing them toward **zero**, causing exact zeros → **sparse feature selection**.

* **L2 penalty** shrinks weights proportionally to their size.
  As weights get small, the shrinking force becomes smaller → weights *approach* zero but rarely *reach* zero.

**Practical meaning:**

* L1 performs feature selection.
* L2 stabilizes weights but keeps most features.

---

### **Q: What does dropout actually fix? Give a clear explanation.**

Dropout randomly "removes" a subset of neurons during training.
This forces the network to:

* avoid relying on specific neurons
* distribute learning across multiple paths
* learn more robust, generalized representations

**Why it works:**
It acts like training many different subnetworks and averaging them → reduces overfitting.

**Amazon angle:** They want to see you understand *co-adaptation* and *generalization*, not just “it prevents overfitting.”

---

# 📌 **Classical Models & Failure Modes**

### **Q: When would logistic regression fail? Provide reasoning.**

Logistic regression struggles when:

* Data has **nonlinear boundaries** (cannot be captured without feature transformations)
* Strong **feature interactions** exist but aren’t explicitly engineered
* Features are **highly correlated**, causing unstable coefficients
* The dataset contains **rare events**, leading to poor calibration

Amazon expects articulation of *limitations*, not definitions.

---

### **Q: Why do decision trees have high variance?**

Decision trees repeatedly split on small subsets of data.
Small fluctuations in the training sample can lead to **completely different split structures**, causing:

* unstable predictions
* strong overfitting
* poor generalization

**How ensembles fix this:**

* Random Forest averages many decorrelated trees → variance reduction
* Boosting corrects mistakes sequentially → bias reduction

---

### **Q: Why does kNN fail in high dimensions? Give intuition.**

In high dimensions:

* All distances become similar (“distance concentration”).
* The nearest neighbor is not meaningfully closer than any other point.
* kNN cannot discriminate between classes because distance loses meaning.

This is the **curse of dimensionality**.

---

# 📌 **Evaluation Metrics**

### **Q: Why is accuracy a bad metric for imbalanced data?**

If 99% of samples belong to one class, predicting everything as the majority class yields 99% accuracy—even though the model is useless.

Accuracy hides the actual error distribution.
Amazon wants you to propose alternatives:

* Precision/Recall
* F1
* AUC
* Balanced accuracy
* Cost-sensitive evaluation

---

### **Q: Precision vs recall — when is each more important?**

* **Precision-focused** problems: false positives are expensive.
  Examples: fraud alerts, high-cost routing decisions.

* **Recall-focused** problems: missing positive cases is expensive.
  Examples: identifying late deliveries, detecting failures.

Amazon LOVES when candidates tie metric choice to **business cost trade-offs**.

---

### **Q: Explain AUC clearly (not formula-level).**

AUC measures the probability that:

> A randomly chosen positive example ranks higher than a randomly chosen negative example.

This evaluates **ranking ability**, not calibration or thresholding.
AUC is stable under class imbalance, which is why Amazon uses it frequently.

---

### **Q: What metrics are appropriate for ranking tasks?**

* **NDCG (Normalized Discounted Cumulative Gain)** — measures quality of ranked lists where position matters.
* **MRR (Mean Reciprocal Rank)** — focuses on how early the first relevant result appears.

Used widely in search, retrieval, and recommendation.

---

# 📌 **Data Leakage**

### **Q: What is data leakage? Explain with examples.**

Leakage occurs when information from outside the training window or unavailable at inference is accidentally included in training.

Common examples Amazon expects:

* Using **future information** to predict the past (timestamp leaks)
* Applying **scaling** using global statistics, not train-only
* Features derived from the **target variable**
* Performing random splits on temporal data

Leakage leads to unrealistically high offline accuracy but catastrophic production failure.

---

### **Q: How do you prevent leakage?**

* Enforce temporal splits
* Fit preprocessing transformations only on training data
* Check feature lineage to ensure no target dependency
* Validate that feature distributions match operational conditions

---

# 📌 **Feature Engineering**

### **Q: When to use one-hot vs embeddings?**

* **One-hot encoding**

  * Small number of categories
  * No inherent similarity structure
  * Models like trees tolerate wide sparse vectors

* **Embeddings**

  * High-cardinality features (e.g., locations, products, users)
  * Capture similarity in dense space
  * Essential for deep learning models

---

### **Q: When is feature scaling required?**

Scaling matters for any model where:

* distance is used (kNN, clustering)
* gradient magnitude matters (logistic regression)
* hyperplanes depend on proportional weights (SVM)
* variance interpretation matters (PCA)

Tree-based models do **not** require scaling.

---

# 📌 **Handling Imbalanced Data**

### **Q: How do you handle highly imbalanced datasets? Explain fully.**

Several strategies:

1. **Change the loss function**

   * Class-weighted cross entropy
   * Focal loss (reduces loss contribution from easy negatives)

2. **Resampling**

   * Oversampling minority class
   * Undersampling majority class
   * Synthetic sampling (SMOTE)

3. **Adjust decision thresholds**

   * Move threshold to increase recall or precision based on business need

4. **Use metrics suitable for imbalance**

   * Precision/Recall
   * F1
   * AUC
   * PR curves (more informative than ROC in imbalance)

Amazon LOVES when candidates tie imbalance handling to **operational impact**.

---

# 📌 **Diagnosing Overfitting & Underfitting**

### **Q: How do you systematically diagnose overfitting?**

**Checklist Amazon expects:**

* Compare train vs validation curves
* Try increasing dataset size (if performance improves → overfitting)
* Train on random labels (should underfit; if not → data issue)
* Check feature distribution mismatch
* Plot learning curves (convergence reveals stability issues)

---

# 📌 **Debugging ML Models**

### **Q: What steps do you take to debug a failing ML model?**

A structured approach:

1. **Data sanity checks**

   * Validate schema
   * Validate value ranges
   * Check for outliers and missing data

2. **Train a simple baseline model**
   If the simple baseline outperforms the complex one → modeling issue.

3. **Ablation tests**
   Remove subsets of features to identify noisy or leaking ones.

4. **Check for distribution shift**
   Compare train vs val vs production distributions.

5. **Calibration analysis**
   If probabilities are unreliable, downstream systems break.

Amazon evaluates your ability to reason about **production ML**, not just algorithms.

---

# 📌 **Train/Val/Test Splits**

### **Q: What’s the correct validation strategy for time-dependent data?**

For temporal data (forecasts, routing demand), splits must respect time order:

* Train: past
* Validation: immediate future
* Test: future after validation

Random splits break causal structure → leakage.

---

# 📌 **Gradient Issues**

### **Q: What causes vanishing and exploding gradients?**

* **Vanishing gradients**

  * Saturating activation functions (sigmoid, tanh)
  * Deep networks multiplying many small derivatives
  * Leads to early layers not training

* **Exploding gradients**

  * Many derivatives > 1 multiply
  * Causes unstable training
  * Needs gradient clipping, careful initialization

---

# 📌 **ML System Failures**

### **Q: Why do ML systems fail even if the model is “good”?**

Amazon LOVES this question.

Common failure points:

* **Data drift** → model trained on past patterns no longer matches current reality
* **Concept drift** → true relationship changes
* **Feature staleness**
* **Cascading system failures** (bad upstream signals)
* **Miscalibrated predictions** hurting downstream optimization
* **Inconsistent online vs offline pipelines**

Great candidates show awareness that **ML = system-level problem**, not just models.

