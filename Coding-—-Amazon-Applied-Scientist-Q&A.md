---

# 🧠 **Coding — Amazon Applied Scientist Q&A (Deep, Intuitive Explanations)**

*Patterns, problem-solving approach, sample problems with end-to-end explanations and solutions.*

---

# 📑 **Table of Contents**

- [📌 Problem-solving approach & communication](#-problem-solving-approach--communication)
- [📌 Arrays & Two-Pointer Patterns](#-arrays--two-pointer-patterns)
- [📌 Sliding Window (fixed & variable)](#-sliding-window-fixed--variable)
- [📌 Hashmaps & Frequency Counting](#-hashmaps--frequency-counting)
- [📌 Sorting patterns & selection problems](#-sorting-patterns--selection-problems)
- [📌 Heaps / Priority Queues](#-heaps--priority-queues)
- [📌 Graphs: BFS, DFS, Topological Sort, Dijkstra](#-graphs-bfs-dfs-topological-sort-dijkstra)
- [📌 Union-Find (Disjoint Set Union)](#-union-find-disjoint-set-union)
- [📌 Dynamic Programming (intuition + templates)](#-dynamic-programming-intuition--templates)
- [📌 Interview code hygiene & complexity reporting](#-interview-code-hygiene--complexity-reporting)
- [📌 Sample problems (detailed): Merge Intervals, K Closest Points, Course Schedule, 0/1 Knapsack](#-sample-problems-detailed-merge-intervals-k-closest-points-course-schedule-01-knapsack)

---

## 📌 Problem-solving approach & communication

Before typing code, pause and structure the answer. Interviewers at Amazon assess reasoning and clarity as much as correctness.

1. **Restate the problem** in one sentence and clarify edge cases.
2. **Ask constraints**: n size, values range, memory/latency needs. If none given, state your assumptions.
3. **Give a plan**: propose 1–2 approaches (brute force + optimized) and pick one with complexity justification.
4. **Write clear code**: name variables descriptively, keep functions short, add brief comments.
5. **Explain complexity**: time & space. Be exact.
6. **Test on 2 examples**: include edge cases (empty input, single element, duplicates).
7. **If time**, mention extensions/optimizations and trade-offs.

Talk through trade-offs while coding. Communication > raw speed.

---

## 📌 Arrays & Two-Pointer Patterns

**When to use:** sorted arrays, pairs, partitioning problems. Two pointers are ideal when the relative order matters and you can move from both ends (or front and back) to meet a condition.

**Intuition:** instead of O(n²) nested loops, maintain pointers that converge toward the solution while preserving invariants. Always reason about pointer movement: which pointer moves when and why.

**Common problems:** two-sum on sorted array (two pointers), remove duplicates in-place, container-with-most-water.

---

## 📌 Sliding Window (fixed & variable)

**When to use:** subarray/subsequence with contiguous indices and an objective based on sum, average, max/min, or counts.

**Fixed-size:** move window by one each step, update running aggregate in O(1).

**Variable-size:** expand until constraint violated, then shrink from left to restore constraint. Maintain invariant: window always satisfies (or slightly violates) the condition used to advance/shrink.

**Common pitfalls:** forgetting to update counts when shrinking, off-by-one indexes, not handling empty windows.

---

## 📌 Hashmaps & Frequency Counting

**When to use:** need O(1) lookups, counts, grouping, mapping values to indices. Hashmaps simplify problems that otherwise require nested loops.

**Intuition:** convert expensive searches into table lookups; use combined hashes (tuples) for compound keys; clear memory if needed for large streams.

**Common problems:** two-sum (un-sorted), anagrams grouping, longest substring without repeating chars.

---

## 📌 Sorting patterns & selection problems

Sorting simplifies many problems by imposing order: it makes duplicates adjacent, enables two-pointer solutions, and reduces complex relationships to ordered ones.

**Trade-off:** sorting costs O(n log n). If selection (kth) is needed, consider Quickselect (average O(n), worst O(n²)) or using heaps.

---

## 📌 Heaps / Priority Queues

**Use when:** need kth largest / smallest, streaming top-k, or merging k-sorted lists.

**Intuition:** heaps maintain local order and enable O(log k) inserts/pops. For top-k smallest use a max-heap of size k; for top-k largest use a min-heap.

**Caveats:** Python’s `heapq` is a min-heap; simulate max-heap with negative values.

---

## 📌 Graphs: BFS, DFS, Topological Sort, Dijkstra

**BFS / DFS:** BFS finds shortest path in unweighted graphs (in edges); DFS useful for reachability, connected components, and cycle detection.

**Topological sort:** order nodes in a DAG; used for scheduling/course prerequisite problems.

**Dijkstra:** shortest path with non-negative weights; uses priority queue and produces single-source shortest paths in O((V+E) log V).

**Edge cases:** disconnected graphs, self-loops, multiple components.

---

## 📌 Union-Find (Disjoint Set Union)

Useful for connectivity queries, dynamic connectivity, Kruskal’s MST. Key operations: `find` (with path compression) and `union` (by rank/size). Amortized near-constant time.

**Interview tip:** explain why path compression + union by rank yields almost O(α(n)) per op.

---

## 📌 Dynamic Programming (intuition + templates)

**Core idea:** break problem into overlapping subproblems with optimal substructure. Two templates:

* **Top-down memoization:** easier to reason, good for tree-like recurrences.
* **Bottom-up tabulation:** efficient and explicit about iteration order and space usage.

**Common DP classes:** 1D (knapsack variants, LIS), 2D (edit distance, LCS), stateful (bitmask DP for TSP-like small n).

**Trick:** always define the state clearly — what does `dp[i]` or `dp[i][j]` represent? Then write the recurrence and base cases.

---

## 📌 Interview code hygiene & complexity reporting

* Always name functions and variables descriptively.
* Break code into functions: `solve()`, `helper()`.
* Add 1–2-line comments for non-obvious logic.
* Report time complexity (Big-O) and space complexity. For complexity arithmetic, show how you computed it briefly.
* Test the code with small examples and edge-cases in the chat.

---

## 📌 Sample problems (detailed)

Below are four canonical problems with full explanations, an interview-style approach, Python code, and complexity analysis.

---

### Merge Intervals — explain & code

**Problem:** Given an array of intervals `[start, end]`, merge all overlapping intervals and return the merged list sorted by start time.

**Why this pattern:** Sorting intervals by start simplifies overlap detection: overlaps only occur between consecutive intervals in the sorted order.

**Approach (interview narration):**

1. If intervals empty or single, return as-is.
2. Sort intervals by start (O(n log n)).
3. Initialize `merged = []`. Iterate sorted intervals; if current.start <= last_merged.end, merge by updating end = max(last_end, current_end); otherwise append new interval.

**Python code:**

```python
def merge_intervals(intervals):
    if not intervals:
        return []
    intervals.sort(key=lambda x: x[0])  # sort by start
    merged = [intervals[0]]
    for s, e in intervals[1:]:
        last_s, last_e = merged[-1]
        if s <= last_e:
            # overlap: extend the last interval's end
            merged[-1][1] = max(last_e, e)
        else:
            merged.append([s, e])
    return merged

# Complexity:
# Time: O(n log n) due to sort. Space: O(n) for merged (output).
```

**Edge-cases to test:** intervals nested inside others, intervals sharing endpoints, empty list.

---

### K Closest Points to Origin — explain & code

**Problem:** Given points in 2D, return k closest to origin.

**Approach options:**

* Sort by distance O(n log n).
* Use a max-heap of size k to keep top k closest: O(n log k).
* Use Quickselect for expected O(n).

**Interview narration (heap approach preferred for streaming constraints):**
Maintain a max-heap of size k; push negative distance or (−dist, point). If heap size > k, pop the largest (furthest). At the end, heap contains k closest.

**Python code:**

```python
import heapq
def k_closest(points, k):
    # max-heap by pushing negative squared distance
    heap = []
    for x, y in points:
        dist = x*x + y*y
        if len(heap) < k:
            heapq.heappush(heap, (-dist, x, y))
        else:
            if -heap[0][0] > dist:
                heapq.heapreplace(heap, (-dist, x, y))
    return [(x, y) for (_, x, y) in heap]

# Complexity:
# Time: O(n log k). Space: O(k).
```

**Edge-cases:** k == n, k == 0, duplicate points.

---

### Course Schedule (Topological Sort) — explain & code

**Problem:** Given `numCourses` and `prerequisites` edges `[a, b]` meaning "to take a you must first take b", determine if all courses can be finished.

**Why this pattern:** This is a cycle detection in directed graphs. Use Kahn's algorithm (BFS topo sort) or DFS with recursion stack. Kahn's algorithm provides in-degree-based cycle detection.

**Approach (Kahn):**

1. Build adjacency list and in-degree array.
2. Initialize queue with nodes of in-degree 0.
3. Pop nodes, decrement neighbors' in-degree; push newly zero in-degree nodes.
4. If processed count == numCourses → acyclic; else cycle exists.

**Python code:**

```python
from collections import deque, defaultdict

def can_finish(numCourses, prerequisites):
    graph = defaultdict(list)
    indeg = [0] * numCourses
    for course, pre in prerequisites:
        graph[pre].append(course)
        indeg[course] += 1
    q = deque([i for i in range(numCourses) if indeg[i] == 0])
    seen = 0
    while q:
        node = q.popleft()
        seen += 1
        for neigh in graph[node]:
            indeg[neigh] -= 1
            if indeg[neigh] == 0:
                q.append(neigh)
    return seen == numCourses

# Complexity:
# Time: O(V + E), Space: O(V + E).
```

**Edge-cases:** disconnected components, no prerequisites, long chains.

---

### 0/1 Knapsack (DP) — explain & code

**Problem:** Given weights and values and capacity W, maximize value without exceeding capacity (each item at most once).

**DP intuition:** define `dp[i]` = max value achievable with capacity `i`. Iterate items and update dp backwards to avoid reuse in same iteration.

**Approach:** 1D bottom-up DP with reversed capacity loop.

**Python code:**

```python
def knapsack_01(weights, values, W):
    n = len(weights)
    dp = [0] * (W + 1)
    for i in range(n):
        w, v = weights[i], values[i]
        # iterate capacities descending to prevent reuse of item i
        for cap in range(W, w - 1, -1):
            dp[cap] = max(dp[cap], dp[cap - w] + v)
    return dp[W]

# Complexity:
# Time: O(n * W), Space: O(W).
```

**Interview commentary:** Explain trade-offs: pseudo-polynomial time depends on W; for large W, consider alternative approximations (meet-in-the-middle, branch and bound).

---

## Final tips for interview coding

* Start with simple, correct solution, then optimize. If asked to code the optimized approach, narrate the transition.
* When using language features, keep portability in mind (explain use of `heapq`, `defaultdict`).
* Be explicit about integer overflow only when applicable (e.g., C++), or about squared distances for very large coordinates.
* When asked to write production-ready code, mention input validation, logging, and defensive checks briefly.
* Practice speaking succinctly: state assumptions, write code, and test.

---
