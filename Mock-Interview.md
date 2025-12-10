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

## Q1 — ETA model: low offline MSE but customers report lateness. Why, and how to diagnose?

**Answer (L6, deep):**
Low offline MSE with live lateness complaints almost always means *training–serving mismatch* or *evaluation mismatch*. MSE averages error across the distribution and is insensitive to calibration, tails, and asymmetric loss. Real operational cost is not symmetric: underestimation (predicting earlier than reality) causes lateness; overestimation is annoying but not SLA-breaking. So you can have low MSE while systematically under-predicting in critical buckets.

Diagnosis plan (ordered, pragmatic):

1. **Measure error asymmetry & calibration online vs offline.** Compute separate metrics: mean error (bias), median error, 90/95th percentile error, and fraction of *under*-predictions (predicted <= actual). Plot calibration: for predicted ETA quantiles, measure actual percentiles. If under-predictions cluster, that’s the immediate problem.

2. **Segment analysis.** Break down by region, time-of-day (rush hours), route length, driver, traffic class, courier type, and device types. Look for slices where the error distribution shifts. Often lateness occurs in long trips, last-mile clusters, or specific geos.

3. **Check label generation and definition parity.** Are offline labels computed the same as production? Example mismatch: offline ETA uses GPS-snap-to-road + cleaned arrival time, while production uses heartbeat-based arrival with delays. Also check timezone, DST, or event-time vs ingestion-time mismatches.

4. **Validate features in production (point-in-time correctness).** Dump production feature snapshots for a short window and compare distributions vs training data. Look for missing features, different scalers, unknown categorical buckets, or feature staleness. Features often degrade (e.g., real-time traffic feed delayed).

5. **Inspect model confidence & uncertainty.** Is the model overconfident? Compute ECE / Brier for probabilistic outputs. If model is well-calibrated offline but underconfident online, it's a sign of distribution shift.

6. **Check upstream system and feedback loops.** Did deployment change routing policy, causing model to see different distributions (covariate shift)? Are drivers adapting behavior (e.g., skipping stops) that invalidates past stats?

7. **Simulate downstream cost.** Convert ETA predictions into operational metrics (expected slack left, probability of violating time windows). Evaluate whether small bias triggers SLA violations.

8. **Quick mitigations:** If underprediction is concentrated, deploy a calibration layer (temperature scaling / isotonic regression) or add asymmetric loss penalizing underpredictions more heavily. Put safety buffer/hysteresis in dispatch until root cause fixed.

**What interviewers want to hear:** asymmetry of loss, training-serving parity checks, targeted segmentation, concrete diagnostics (percentile errors, calibration, feature parity), and immediate mitigations balanced with long-term fixes.

---

## Q2 — RFM feasible 90% on small, 40% on large. Debugging process to distinguish architecture capacity vs data mismatch vs constraint-awareness?

**Answer (L6, deep):**
This is a classic scalability/feasibility degradation. The scientific approach is to run *controlled, incremental experiments* that isolate variables while collecting diagnostic signals that indicate which failure mode dominates.

Stepwise plan:

1. **Define success/failure signals** precisely. What counts as "feasible"? (All hard constraints satisfied?) Log feasibility types: capacity, time-window, precedence, subtours, etc. For each failed instance, record which constraints violated and how (extent).

2. **Scale sweep experiments.** Create a synthetic dataset where you scale problem size (N nodes) while keeping distributional properties constant. Run RFM and classical heuristics/MILP on this sweep and compare feasibility rate vs N. If RFM's feasibility collapses consistently with N while heuristics/MILP maintain feasibility, suspect *architecture capacity or decoding procedure*.

3. **Constraint violation pattern analysis.** If violations are predominantly one type (e.g., time-window breaches) across large instances, it suggests *lack of constraint-awareness* rather than capacity. If violations are heterogeneous and random, suspect capacity or overfitting.

4. **Ablation with constraint masking / explicit features.** For a set of large instances, augment the encoder with richer constraint channels (e.g., explicit slack features, cumulative demand, feasible-edge masks). If feasibility improves significantly, the issue was *insufficient constraint representation*.

5. **Stress test for distribution mismatch.** Train a model on small-instance distribution, then evaluate on large instances *with identical per-node statistics but larger graph topology* (same demand distribution). If performance drops despite per-node stats matching, it's a capacity/topology issue: the model didn't learn long-range interactions.

6. **Check model depth/attention capacity & decoding strategy.** Transformers have quadratic attention; scaling to larger N may require increased depth, windowed attention, or hierarchical encoders (cluster->node). Test by increasing model size (heads/layers) on a subset of large cases. If feasibility improves with larger models, it's capacity.

7. **Decoder/Inference-time behavior.** Are you doing greedy decoding or iterative refinement? On larger graphs, greedy decoders fail; iterative or beam-based decoders help. Try beam search / multiple warm-starts + rerank to see if feasibility improves.

8. **Compare to simple heuristics.** Run a strong heuristic (LNS) and check feasibility. If heuristics succeed where RFM fails, it's a sign model architecture/decoding is the limiter (not data distribution).

9. **Collect gradient/attention diagnostics.** Visualize attention maps on large instances: do attention heads focus on local neighborhoods only, missing global interactions? That indicates insufficient receptive field.

10. **Train on mixed-size instances (curriculum).** If model improves when trained with curriculum from small→large, distribution mismatch was the issue.

**Concrete checks mapping to causes:**

* *Architecture capacity* → scaled model or hierarchical design improves results; attention maps show limited receptive field.
* *Data distribution mismatch* → statistics (degree, cluster size) differ; training-on-large or data augmentation fixes it.
* *Lack of constraint-awareness* → adding constraint channels / feasibility head reduces violation types dramatically.

**What interviewers want:** a principled experimental pipeline isolating variables, concrete metrics (violation types), and practical remedies (hierarchical models, curriculum training, explicit constraint features, better decoding).

---

## Q3 — Why Transformers work well for routing and their weaknesses?

**Answer (L6, deep):**

**Why they work:**
Transformers model *pairwise interactions* via attention: each node can condition on every other node’s representation in a single layer. Routing is about relational reasoning between stops (who should follow whom) and global consistency (capacity/time budgets across the entire route). Attention naturally functions like *soft constraint propagation* — high attention values pass information about constraints (tight time windows, heavy demand) across the graph. Multi-head attention enables specialization: different heads can learn to focus on temporal feasibility, spatial proximity, capacity balancing, or depot constraints.

Transformers are also permutation invariant (with careful input encoding), which is conceptually aligned with routing where absolute node indexing is arbitrary; positional encodings allow the model to reason about sequences without hard-coding order.

**Weaknesses / limits:**

1. **Scalability (quadratic complexity):** Attention is O(N²) in nodes; for large routing instances this becomes expensive. Transformers might need sparse/linearized attention or hierarchical clustering to scale.

2. **Locality vs global trade-offs:** Vanilla attention tends to emphasize local structure if the data distribution enforces locality; but some routing problems require long-range coordination (e.g., multi-depot balancing), which vanilla shallow transformers may not learn without sufficient depth or architectural inductive biases.

3. **Constraint enforcement:** Transformers are function approximators and do not inherently enforce hard constraints. They can learn to avoid violations but can still produce infeasible solutions unless constraints are encoded as masks or through explicit feasibility heads and losses. This is critical for operational systems where feasibility is mandatory.

4. **Mode-collapse / lack of diversity:** Deterministic decoders (argmax) often produce similar solutions; in combinatorial spaces with many modes, transformers must be combined with stochastic samplers (diffusion, MCMC) or beam-search to explore diverse, near-optimal solutions.

5. **Training signal complexity:** The optimization target in routing is often combinatorial (min cost subject to constraints), and naive supervised learning on optimal tours suffers from multimodality and weak supervision. Transformers require careful loss engineering: multi-sample targets, feasibility-aware losses, or RL/fine-tuning.

**What to say in interview:** mention all four: representational power for relational reasoning; practical limitations in scale, hard-constraint satisfaction, diversity, and training signal. Then propose mitigations: hierarchical attention, masked attention for constraints, diffusion or beam for sampling, feasibility heads, curriculum training.

---

## Q4 — Diffusion warm-starts produce diverse tours but most violate time windows. What modifications?

**Answer (L6, deep):**
Key issue: the diffusion prior captures global structure but not hard temporal feasibility. We must bias sampling toward feasible regions while preserving diversity.

Actions (immediate → long-term):

1. **Constraint-aware conditioning:** Condition the diffusion model explicitly on time-window slack tensors and feasibility masks. At each denoising step, include a feature channel that encodes earliest/latest service times and cumulative slack for candidate edges. Conditioning reduces the probability mass assigned to obviously infeasible permutations.

2. **Feasibility classifier / rejection sampling:** Train a lightweight feasibility classifier (binary) that scores samples. Use it to filter diffusion outputs quickly. To preserve variety, perform soft-reweighting: sample many candidates, score, then select top-K diverse feasible ones.

3. **Cost-augmented denoising loss:** Add an auxiliary loss during diffusion training that penalizes infeasible samples (e.g., hinge loss on time-window violation magnitude). This nudges the learned score function away from infeasible modes.

4. **Constrained decoding / projection:** After sampling, apply a fast projection/repair heuristic that attempts to fix time-window violations: local reorderings, slack reallocation, or insertion heuristics focused on violating nodes. Combine with a small solver pass to repair.

5. **Temperature & diversity control:** If feasibility failures are due to high-temperature sampling exploring unrealistic modes, reduce sampling temperature or anneal temperature over denoising steps.

6. **Sampler-in-the-loop feedback:** During training, expose the diffusion model to the repair step: train diffusion to generate samples that repair easily. This is akin to *learned denoisers that are solver-aware*.

7. **Curriculum on instance hardness:** Train diffusion on easier instances (where feasibility is common) then progressively on harder time-window-constrained datasets.

**Trade-offs:** Conditioning and auxiliary losses can reduce mode diversity; use multi-objective balance to maintain exploration. Rejection sampling increases compute; mitigate by improving classifier precision so fewer wasted samples are generated.

**What interviewers want:** concrete steps: explicit conditioning, classifier/rejection, repair heuristics, loss augmentation, and a sense of compute/precision trade-offs.

---

## Q5 — World model rollouts diverge after ~8 steps. How to stabilize?

**Answer (L6, deep):**
Rollout divergence is a classic compounding-error problem: small model errors accumulate, causing latent state drift. Fixes address model capacity, representation, training objective, and usage.

Stabilization plan:

1. **One-step prediction accuracy & residuals.** First quantify one-step error and error growth rate. If one-step error is large, fix the model; if small but accumulative, use model-usage fixes.

2. **Latent-space regularization & bottleneck tuning.** Use a latent that captures only the necessary statistics. If latent explodes, add L2 regularization, KL constraints (if VAE-like), or spectral normalization to stabilize dynamics.

3. **Teacher forcing → scheduled sampling.** During training, progressively replace teacher-forced inputs with model predictions (scheduled sampling) so the model sees its own errors and learns to recover.

4. **Model ensembles / trajectory resampling.** Use ensemble world models to represent uncertainty; at rollout time, sample multiple trajectories and aggregate (e.g., expected constraint violation). Ensembles mitigate single-model drift.

5. **Short rollouts + receding horizon control.** Instead of relying on long single rollouts, re-plan every k steps using actual observations. Use the world model for k-step lookahead only (MPC), not for open-loop long-horizon simulation.

6. **Multi-step consistency losses / reconstruction.** Add losses that force consistency of multi-step predictions (e.g., predict state at t+4 directly and penalize mismatch) to improve stability.

7. **Data augmentation for rare events.** If divergence happens on rare tails, augment training with sampled perturbations and adversarial sequences so the world model learns recovery dynamics.

8. **Hybrid physics-informed modeling.** Combine data-driven latent dynamics with known conservation laws (e.g., capacity conservation, time-additive travel times) to reduce degrees of freedom the model must learn.

**Operational approach:** Use receding horizon with short, frequent corrections; ensembles when you need robust forecasts; scheduled sampling + multi-step losses during training to improve each horizon.

**What they’re listening for:** understanding of compounding error, scheduled sampling, receding-horizon control, ensembles, and hybrid modeling.

---

## Q6 — Explain branch-and-bound to a junior engineer emphasizing why routing MILPs explode.

**Answer (L6, deep but pedagogical):**
Branch-and-bound is a search algorithm that systematically explores the space of possible integer assignments while using bounds to prune subtrees that cannot contain a better solution.

Explain like this:

1. **Relax & bound:** Start by solving the LP relaxation (ignore integrality). The LP gives a lower bound on objective (for minimization). If LP is integer, you’re done.

2. **Branch:** If LP solution has fractional variables, pick a fractional variable and create two subproblems (branches) forcing it to 0 or 1. Solve LP relaxations on each branch.

3. **Prune by bound:** If any branch’s LP lower bound ≥ best known integer solution, you can prune that branch — no need to explore it. Also, if a branch yields an integer feasible solution better than the incumbent, update incumbent.

4. **Repeat:** Continue branching on fractional variables until all branches are pruned or integer.

Why does it explode for routing?

* **Combinatorial options:** A single binary decision (edge present/absent) multiplies choices. For N nodes, possible tours ≈ (N-1)!/2 — astronomic.
* **Weak LP relaxations in routing:** The LP relaxation often yields fractional solutions that are far from any integer solution, giving weak bounds. That means pruning is ineffective; many branches must be explored.
* **Constraint tight coupling:** Time windows, capacities, and precedence couple variables globally. Branching on one variable can have cascading effects, making bound improvements slow.
* **Symmetry & many equivalent solutions:** Symmetries (e.g., vehicle labels or route order) create many equivalent candidate solutions that the tree still considers unless symmetry-breaking constraints added.
* **Large variable count:** Each pair (i,j) could have a binary variable, so variables scale as O(N²), making LPs large and each branch costly.

Conclusion to junior: MILPs are powerful but scaling depends on the strength of relaxations, branching heuristics, and problem structure. In routing, we combine LP/MILP with heuristics, cuts, and warm starts to avoid full tree exploration.

---

## Q7 — Why do time windows make VRP much harder? What structure breaks?

**Answer (L6, deep):**

Time windows introduce *temporal coupling* between spatial decisions. Without time windows, routing focuses on minimizing distance/time subject to capacity — the problem is largely spatial and decomposable. Time windows force the planner to consider *order and arrival times* jointly with travel times; the feasibility of serving a node depends on the entire prefix of the route.

Concrete ways complexity increases:

1. **Loss of locality:** With time windows, you can't greedily serve nearest neighbors if their windows are incompatible; the problem requires global ordering reasoning.

2. **Tighter constraints & reduced feasibility:** Time windows create “knife-edge” feasibility — small delays earlier make downstream nodes infeasible, causing fragile solutions.

3. **Non-monotone objective-landscape:** Adding an extra stop can require reordering many visits to maintain feasibility, so local improvements are less effective.

4. **Branching becomes deeper:** Time variables are continuous and interact with binary edge choices; LP relaxations often become weaker because fractional arrival times permit infeasible mixtures that mislead bounds.

5. **Dynamic slack propagation:** You must track cumulative slack along the route; this state dependence increases effective state space from O(N) to O(N * possible slack values), exploding complexity.

In short: time windows break decomposability and increase coupling between nodes, making local heuristics less reliable and solver pruning less effective.

---

## Q8 — CVRPTW instance: solver 25 minutes, requirement 30 seconds. Three approaches; which choose?

**Answer (L6, deep):**
We need pragmatic, multi-tiered strategies: immediate, near-term, and long-term.

**Approach A — Heuristic baseline + repair (fast):**
Run a fast greedy heuristic (Clarke-Wright or savings + local search) to get feasible initial routes under 30s. Optionally run a constrained local search (LNS limited to time budget). This yields usable routes immediately.

**Approach B — Learning-augmented warm-start + short solver polish:**
Use RFM/diffusion to generate high-quality warm-starts quickly. Pass warm-start to a truncated MILP solver configured for short polish (time-limited branch-and-bound with focus on feasibility). This often reduces solver time dramatically vs cold start.

**Approach C — Problem decomposition / clustering:**
Partition the instance spatially or by time-window clusters, solve subproblems in parallel, then stitch solutions with a lightweight merge heuristic. This reduces problem size per sub-solve drastically.

**Which to choose (practical):** Start with **A** for immediate requirement: guaranteed feasible and simple. For production, implement **B** because warm-starts can asymptotically reduce solve time while retaining quality. Combine with **C** optionally when geographic partitions are well-defined to balance load. So operational strategy: deploy heuristic fallback (A) with a background RFM warm-start + limited solver polish (B), transition to polished result if it completes before dispatch deadline. Document failure modes (instability at cluster boundaries) and monitor metrics.

**What interviewers want:** tiered plan (safe baseline first), hybrid ML+OR as fast-then-quality plan, and awareness of decomposition and stitching trade-offs.

---

## Q9 — When does LP relaxation fail to give meaningful bounds? How to fix it?

**Answer (L6, deep):**

**When it fails:** LP relaxation fails when the relaxation is *loose*, i.e., fractional LP solutions have objective values far below the best integer solution. This happens when constraints that enforce integrality (subtour elimination, capacity aggregation) are not tight enough in linear form, or when the problem has strong combinatorial structure (many near-integer fractional LP optima). In routing, classic example: TSP without subtour elimination has LP optimum that’s trivial (fractional cycles), so LP bound is weak.

**Fixes:**

1. **Add cutting planes (cuts):** Introduce valid inequalities like subtour elimination constraints, capacity cuts, comb inequalities, etc., that remove fractional solutions without excluding any integer feasible solutions.

2. **Strengthen formulation:** Use stronger formulations (e.g., time-indexed formulations, or Miller–Tucker–Zemlin for TSP) or extended formulations that include extra variables and constraints that tighten the relaxation.

3. **Use branch-and-cut:** Interleave cut generation with branch-and-bound: solve LP, find violated cuts, add them, re-solve.

4. **Change variable representation:** Sometimes switching from arc variables to flow-based variables or adding flow conservation constraints improves bounds.

5. **Warm-start / primal heuristics:** Provide strong incumbents early so pruning uses actual integer solutions even if LP bounds are weak.

6. **Preprocessing & symmetry-breaking:** Eliminate symmetric solutions and tighten bounds with preprocessing (reduce variable domain, fix variables).

**What they want:** recognition that LP quality matters, and concrete methods: cuts, stronger formulations, branch-and-cut, variable changes, and heuristics to give good incumbents.

---

## Q10 — Design real-time ETA model + solver interaction pipeline: features, latency, monitoring, prevention of cascading failures.

**Answer (L6, systems-level):**

**High-level architecture:**

1. **Data sources & feature pipeline:**

   * Real-time telemetry: GPS pings, trip states, current speed, heading.
   * Static features: road network graph, typical travel-time matrices.
   * External signals: weather, events, traffic APIs.
   * Historical models: route-level historical estimates, per-driver bias.

   Use a feature store that supports point-in-time correct lookups and low-latency serving (hot cache).

2. **Model design & serving:**

   * Two-layer predictor: (a) a fast, low-latency core model (e.g., small transformer or gradient-boosted trees) for per-stop ETA; (b) an uncertainty model that outputs variance/confidence.
   * Model inference runs in-line inside the routing service for tight latency; heavier recalculations run asynchronously for batch improvements.

3. **Solver interaction:**

   * The solver receives predicted ETAs + uncertainties and uses slack allocation rules based on predicted variance (add k * sigma to ETA for safety).
   * RFM provides warm-starts and a feasibility score for candidate routes. Solver uses feasibility score to concentrate search.

4. **Latency considerations:**

   * Keep core model tiny (quantized, served via TensorRT/ONNX).
   * Precompute heavy features (node embeddings, static routing distances).
   * Use hierarchical decision: quick local reroutes for small changes, full reoptimization only when necessary.
   * Microservice colocations to remove network hops; avoid synchronous calls across many services.

5. **Monitoring & observability:**

   * Run a live drift detector comparing production feature distributions to training.
   * Track operational KPIs: fraction of on-time deliveries, P95 ETA error, fraction of time-window violations.
   * Track model metrics: calibration (ECE), underprediction rate, uncertainty coverage.
   * Create alerting policies: e.g., if underpredictions increase > X% or if P95 error exceeds SLA, route fallback triggers.

6. **Prevent cascading failures:**

   * **Fallbacks:** If drift/latency triggers, fallback to conservative heuristic (add fixed slack) or previous stable model.
   * **Graceful degradation:** Reduce frequency of full reoptimization, use incremental updates.
   * **Rate limiting:** Throttle route changes to reduce flapping (hysteresis).
   * **Canary / shadow mode:** New models run shadowed before full rollout; maintain quick rollback capabilities.

7. **Operational playbooks:**

   * On alert, switch to baseline, gather diagnostics, roll back, and schedule retrain/patch pipeline.

**What interviewers want:** full-stack view: data, model, inference engineering, solver coupling, concrete latency mitigations, monitoring, and operational safety.

---

## Q11 — ETA inflation during peak hours, suspect feedback loops. Framework to diagnose ML-system drift in logistics?

**Answer (L6, methodical):**

**Root-cause hypothesis space:** feedback loops where model-influenced routing changes the distribution of features (e.g., routes move to less congested roads, causing traffic redistribution), delayed labels, or non-stationary external factors (events).

Diagnosis framework:

1. **Immediate telemetry:** Plot feature distributions and model outputs across time-of-day. Look for covariate shifts during peak hours (e.g., average speed, stop density). Compare distribution to training windows.

2. **Counterfactual shadowing:** Run model in shadow mode (no effect on routing) during a short window to compare outcomes when predictions influence routing vs when they don’t. If predictions in production cause different dynamics than shadow, you have a feedback loop.

3. **Feedback identification via causality proxies:** Instrument decisions that the model influences (e.g., route assigned, departure times) and downstream metrics (congestion metric, realized travel time), then measure correlation/lagged effects. Use quasi-experimental designs (instrumental variables, A/B) when possible.

4. **Label availability and lag:** Ensure labels used for retraining remain valid; during peaks labeling may be delayed, causing model to train on stale/partial data, inducing drift.

5. **Adaptive behavior of actors:** Drivers or customers may adapt to routing (e.g., different departure times). Monitor behavioral signals.

6. **Simulation / world model replay:** Use a world-model or simulator to test whether applying model decisions alters the environment in ways that worsen predictions (e.g., model sees success → routes concentrate → increases congestion).

7. **Mitigation:**

   * Introduce conservative policies (cap influence of model during peak).
   * Retrain with data including model-influenced distributions or use offline counterfactual estimators to de-bias.
   * Use causal approaches: estimate what would have happened under baseline.
   * Add regularization to reduce drastic changes; more robust uncertainty-based constraints.

**What they want:** recognition of endogenous feedback loops, practical tests (shadow mode, counterfactuals), and remedies (conservative policies, retraining with model-in-the-loop data, causal inference).

---

## Q12 — Ship surrogate solver with 100ms latency budget: engineering failure modes?

**Answer (L6, enumerative + mitigations):**

Top failure modes and mitigations:

1. **Cold-start variability & tail latency:**

   * *Failure:* First inference suffers from JIT, cache misses.
   * *Mitigation:* Warm-up, keep hot pools, pre-loaded models, avoid dynamic code paths.

2. **Model size & compute overhead:**

   * *Failure:* Transformer attention O(N²) over budget.
   * *Mitigation:* Distill model, use sparse/linear attention, quantize to int8, use optimized runtime (TensorRT).

3. **Feature fetch latency:**

   * *Failure:* fetching many features across services exceeds 100ms.
   * *Mitigation:* Precompute embeddings, cache hot features, colocate feature store, use pipelined fetch.

4. **Network & serialization cost:**

   * *Failure:* RPCs and serialization add tens of ms.
   * *Mitigation:* Inline inference in solver service, use binary serialization, minimize cross-service calls.

5. **Throughput contention:**

   * *Failure:* burst traffic causes throttling and queueing.
   * *Mitigation:* autoscale, priority queues, precompute for high-volume queries.

6. **Determinism & flakiness:**

   * *Failure:* Non-deterministic behavior leads to inconsistent results & debugging difficulty.
   * *Mitigation:* Deterministic inference seeds, fixed threading model.

7. **Feasibility vs latency trade-off:**

   * *Failure:* 100ms budget prevents running repair heuristics, leading to infeasible suggestions.
   * *Mitigation:* Shift repair to asynchronous background with conservative filter for immediate pass; return safe fallback if not confident.

8. **Monitoring blindspots:**

   * *Failure:* No per-call monitoring, silent failures.
   * *Mitigation:* lightweight telemetry per call: latency, confidence, feasibility estimate; fail-open policies.

9. **Hardware heterogeneity:**

   * *Failure:* Performance varies across instance types.
   * *Mitigation:* standardized hardware profiles or capacity-aware routing.

**Design pattern:** Provide minimal fast-path: cheap model for 100ms decisions plus best-effort background process for refinement, and always provide safe fallback route.

---

## Q13 — Behavioral: Ownership — disagreed with modeling direction and took ownership to fix it.

**Answer (STAR, concise but L6):**

**Situation:** At my previous role we rolled out an ETA model change that optimized average ETA but increased late deliveries for high-priority customers. PMs wanted to keep the improvement because the overall metric looked better.

**Task:** As lead scientist on routing, I needed to resolve the conflict between average improvement and SLA harm, and propose a fix that balanced both.

**Action:** I dug into the data, segmented by customer SLA, and found the change increased underpredictions on long-tail routes. I built a detailed postmortem in 48 hours showing SLA regressions and their operational costs (delays, compensations). I then implemented a two-pronged fix: (1) a calibration layer penalizing underpredictions for SLA segments, and (2) a staged rollout with shadow testing for 2 weeks. I coordinated with the PM and Ops to apply temporary conservative buffers for SLA customers until the model was validated.

**Result:** Within two weeks, SLA-compliant on-time rate returned to baseline while preserving ~70% of the average ETA improvement. The PM adopted the staged rollout protocol. We also added a new dashboard tracking SLA-segment impact which prevented similar blind-rollouts later.

**Why this shows Ownership:** I proactively dug in, quantified business impact, shipped immediate mitigations, and delivered a durable process change.

---

## Q14 — Behavioral: Dive Deep — technically complex failure investigated.

**Answer (STAR, concise L6):**

**Situation:** A routing optimizer started producing infeasible routes sporadically after a library upgrade. The failures were rare but high-impact.

**Task:** I led the triage to find the root cause and restore stability.

**Action:** I reconstructed the exact environment and ran a binary search across code commits. I instrumented the data pipeline and compared feature snapshots before and after the upgrade, discovering an off-by-one bug in a time-window serialization routine introduced upstream. The serialized time-zone offset was being applied twice for some clients, shifting windows by one hour and creating subtle infeasibility. I wrote a deterministic repro test, patched the producer, and backfilled corrected feature snapshots for impacted runs. I also added schema validations and end-to-end integration tests that would catch such double-serialization issues.

**Result:** Infeasible route incidents dropped to zero. The integration test prevented a similar regression in future library upgrades.

**Why this shows Dive Deep:** I used deterministic repro, instrumentation, and preventative CI fixes rather than superficial rollbacks.

---

## Q15 — Behavioral: Deliver Results — impossible timeline but shipped.

**Answer (STAR, concise L6):**

**Situation:** We had two weeks to deliver a production-grade warm-start pipeline to meet a launch deadline. Realistic time was eight weeks.

**Task:** Deliver a minimally viable, safe warm-start that demonstrated value without delaying the launch.

**Action:** I decomposed deliverables into an MVP that produced non-breaking warm-starts and a stretch goal for high-quality starts. I prioritized safety: build only a low-risk encoder, reuse existing heuristics for repair, and integrate with a gated rollout. I split the team: half built a reliable feature pipeline and monotonic tests; half iterated on the model. We ran continuous shadow evaluation and iterative small rollouts with strict rollback criteria. I daily communicated status and risks to stakeholders. Where engineering capacity was insufficient, I negotiated a phased GA: launch with heuristic baseline + warm-start in background.

**Result:** We launched on time with the heuristic baseline and the warm-start pipeline running in shadow. Within two weeks of post-launch polish, warm-starts were enabled for 20% of traffic, reducing solve time by 3× without regression in feasibility.

**Why this shows Deliver Results:** pragmatic scoping, safety-first rollout, and delivering measurable impact quickly.

---

### Final notes — how to practice answers:

* For technical Qs, practice answering concisely (1–2 min) then dive deep if asked.
* For behavioral, use STAR but emphasize business impact numbers.
* Interviewers will probe your assumptions — preempt them by stating them upfront (e.g., “assuming feasibility means hard constraints hold”).