# SoftCluVRPTW

**Learning-Augmented Optimization for Time-Dependent Soft-Clustered Vehicle Routing**

> 🎓 **This was my internship project at Sabanci University** (Pure Internship Program, Summer 2026), supervised by Dr. Erhun Kundakcioglu.

A MILP-based solver for last-mile delivery with flexible cluster assignments and time windows, benchmarked against a DFS-Greedy heuristic.

---

## What is this?

Classical VRP assumes customers are visited in any order. Real last-mile delivery often groups customers by zones — but strict clusters hurt routing efficiency. **Soft-CluVRPTW** keeps the cluster structure while allowing flexible assignments, and adds time windows on top.

During my internship, I:
- Formulated the problem as a **MILP** and solved it with Gurobi
- Generated **synthetic urban delivery instances**
- Built a **DFS-Greedy baseline** (exhaustive cluster assignment + nearest-neighbor + 2-opt)

**Result:** 7.6–15.5% cost reduction over the baseline.

---

## Problem Setup

| Parameter | Range |
|---|---|
| Customers | 10–20 |
| Clusters | 3–5 |
| Vehicles | 3–5 (capacity 100) |
| Demands | 5–30 units |
| Service times | 5–20 min |
| Time windows | 120–200 min duration |
| Horizon | 400–600 min |
| Grid | 120×120 – 200×200 |

Travel time = Euclidean distance × 1.3 (curvature) ÷ 60 km/h.  
Travel cost = travel time × 2.5 × random(0.7–1.3) + 5–15% surcharge.

---

## MILP Formulation

Minimizes fixed vehicle costs + travel costs. Constraint groups:

- **Routing (1–3):** visit each customer once, flow conservation
- **Vehicle capacity (4–6):** 100-unit limit
- **Cluster capacity (7–8):** cluster-level demand limits
- **Time windows (9–12):** service within windows
- **Soft clustering (13–15):** flexible assignments
- **Coupling (16–19):** vehicle–cluster–route consistency
- **Transitivity (20–21):** assignment propagation
- **Infeasibility (22):** handling

---

## Baseline: DFS-Greedy

1. **DFS** explores all feasible cluster-vehicle assignments under capacity
2. **Greedy nearest-neighbor** builds routes sequentially
3. **2-opt** local search improves routes while keeping time windows feasible

---

## Results

| Customers | Clusters | Vehicles | DFS-Greedy | MILP | Improvement |
|-----------|----------|----------|------------|------|-------------|
| 10 | 3 | 4 | 827.14 | 827.14 | 0% |
| 12 | 4 | 3 | 1116.82 | 943.33 | **15.50%** |
| 15 | 5 | 4 | 1533.21 | 1413.84 | **7.80%** |
| 20 | 5 | 5 | 1749.00 | 1616.00 | **7.60%** |

The MILP shines on mid-sized instances where cluster flexibility matters most.

---
## References

1. Hintsch & Irnich (2020) — Exact branch-and-cut for Soft-CluVRP
2. Heßler & Irnich (2021) — MTZ-like cluster capacity formulation
3. Dabia et al. (2013) — Branch-and-price for TDVRPTW
4. Gendreau et al. (2015) — Review of time-dependent routing

---

## Author

**Raha Kariminia** — Amir Kabir University of Technology  
Internship at **Sabanci University** (Pure Internship Program, Summer 2026)  
Supervisor: Dr. Erhun Kundakcioglu  
Research Assistant: Ulvi Fındık

---

## Acknowledgements

Thanks to Dr. Erhun Kundakcioglu for guidance, Ulvi Fındık for contributions.
