# LAB 07 — Constrained Payment Routing

## 1. Overview

| Item | Value |
|---|---|
| Lab | 07 |
| Title | Constrained Payment Routing |
| Session | Day 02 — Session 07 |
| Topic | Hop-Constrained Shortest Paths with Exact-Hop Dynamic Programming |
| Language | Python 3.12 |
| Format | Jupyter Notebook, instructor-led |
| Notebook | `labs/lab07/lab07_constrained_payment_routing.ipynb` |
| Target Hands-on Duration | ~30 minutes, with a 40-minute planning upper limit; an unverified planning target, not yet validated in a real classroom |
| Data | Fully synthetic |

This lab finds the cheapest interbank payment route that uses **at most K hops**. Participants see why
one shortest distance per vertex is not enough under a hop budget, expand the state to
`(hops used, vertex)`, and fill an exact-hop dynamic programming table layer by layer. They then
select the best layer for the target, reconstruct a feasible route through layer-aware predecessors,
and study how the hop budget changes the optimal cost.

The lab reuses the LAB 06 baseline dataset as a copy, but it is **independent** of LAB 01 through
LAB 06: the notebook imports nothing from earlier notebooks. It is a mathematical optimization
exercise, not a production payment routing engine.

## 2. Business Problem

An originating bank must send a payment to a beneficiary bank through correspondent banks, payment
hubs, clearing banks, and settlement providers. Every directed hop has a synthetic integer routing
cost. The objective is to find a route of **minimum total cost** that uses **at most K hops**.

**A hop is one directed edge traversal, not an intermediate institution.** A route with `k` hops
has `k` edges and passes through `k − 1` intermediate institutions.

The lab answers the following questions:

- What is the cheapest feasible route under a given hop budget?
- How does the hop budget affect routing cost?
- Why is a single distance per vertex insufficient?
- What happens when no feasible route exists?
- How can Dynamic Programming preserve the necessary state information?
- How can a feasible optimal route be reconstructed?

### Cost model

All weights are **synthetic integer cost scores**. They do not represent real transfer fees or
currency amounts.

### Assumptions

- Edge costs are additive and independent of the selected route.
- The graph and the hop budget are fixed during each optimization run.
- The only constraint is the maximum hop budget `K`. There are no capacity or liquidity constraints.
- No payment is executed.

This is a **mathematical optimization problem**, not a production payment routing engine.

## 3. Learning Objectives

After this lab, participants can:

- Explain why a hop budget makes one shortest distance per vertex insufficient.
- Define an expanded state `(k, v)` and write the exact-hop recurrence.
- Fill a layered dynamic programming table from a base case, reading only the previous layer.
- Distinguish an exact-hop table from an at-most-hop answer.
- Store layer-aware predecessors and reconstruct a route that decreases the layer by exactly one per
  step.
- Select the best target state across layers with an explicit tie-breaking rule.
- Handle infeasible targets and source-equals-target consistently.
- Explain why exact-hop walks may repeat vertices while the selected optimal route need not.
- Verify a dynamic programming table with an independent bounded enumeration.
- State the time and space complexity of each phase, including the cost of the full table.
- Describe how the optimal cost changes as the hop budget grows.

## 4. Prerequisites

- Python basics: functions, lists, dictionaries, sets, tuples.
- Shortest path vocabulary from LAB 06 (weighted directed graph, edge relaxation, predecessor
  mapping, route reconstruction, unreachable vertices represented by `math.inf`).
- Graph vocabulary from LAB 02 and LAB 04 (directed edge, cycle, DAG, reachability).
- Dynamic Programming vocabulary from LAB 03 through LAB 05 (state, base case, transition,
  processing order).
- Environment: Python 3.12, JupyterLab, NetworkX, and Matplotlib, already defined in `pyproject.toml`.
- No dependency changes are required.

LAB 06 left constrained routing for this lab. LAB 07 does not use Dijkstra or Bellman-Ford.

## 5. Synthetic Dataset Contract

### Vertex records

| Node ID | Node Name |
|---|---|
| A | Originating Bank |
| B | Correspondent Bank |
| C | Regional Payment Hub |
| D | Clearing Bank |
| E | Settlement Provider |
| F | Beneficiary Bank |
| G | Unreachable Payment Provider |

### Directed edge records

| Source | Destination | Weight |
|---|---|---:|
| A | B | 8 |
| A | C | 2 |
| B | D | 2 |
| B | E | 8 |
| C | B | 3 |
| C | D | 9 |
| C | F | 15 |
| D | C | 6 |
| D | E | 1 |
| D | F | 6 |
| E | F | 2 |
| G | F | 1 |

Raw data representations:

- `nodes: list[dict]` with the required fields `node_id` and `node_name`.
- `edges: list[dict]` with the required fields `source`, `destination`, and `weight`.

All records are synthetic. The dataset is defined inside the LAB 07 notebook.

### Expected main graph

| Property | Value |
|---|---|
| Vertices | 7 |
| Directed edges | 12 |
| Total edge weight | 63 |
| Source | `A` |
| Target | `F` |
| Default maximum hop budget | `K = 3` |
| Unreachable vertex from `A` | `G` |

The graph contains directed cycles, for example `C → D → C` (cost 15) and `B → D → C → B` (cost 11).
Cycles are allowed. `G` has an outgoing edge `G → F` but no incoming edge, so it is unreachable from
`A` at every hop layer.

### Input validation contract

| Input | Rule |
|---|---|
| Node records | Must be a non-empty list of dictionaries with the fields `node_id` and `node_name` |
| Node IDs | Non-blank strings, unique and case-sensitive; never silently normalized |
| Node names | Non-blank strings |
| Edge records | Must be a list (an empty list is valid) of dictionaries with the fields `source`, `destination`, and `weight` |
| Endpoints | Non-blank strings that reference existing nodes |
| Weights | Integers; boolean and floating-point weights are rejected |
| Weight sign | Non-negative only (see below) |
| Duplicate directed edges | Rejected (a repeated `(source, destination)` pair) |
| Self-loops | Rejected |
| Opposite-direction edges | Allowed |
| Source and target | Must be strings that identify existing vertices; unknown identifiers are rejected |
| Hop budget `K` | An integer `>= 0`; `bool` and other types are rejected |
| Unknown additional fields | May be ignored |

Invalid inputs raise `ValueError`, and original datasets remain unchanged.

**Non-negative domain.** Unlike LAB 06, this lab restricts the optimization domain to non-negative
edge weights. Zero-weight edges and zero-weight cycles are valid. A finite-horizon dynamic program
can mathematically support signed weights, because it never iterates beyond `K` layers and so has no
negative-cycle problem. Signed-cost scenarios are **intentionally outside the scope** of this lab,
and a negative weight is rejected with `ValueError`.

### Independent ground truth (baseline dataset)

The table was derived by two separate calculations that agree: a layered recurrence in a scratchpad
script, and an exhaustive enumeration of all walks of up to 5 hops from `A`.

**Exact-hop table.** `dp[k][v]` is the minimum cost of reaching `v` from `A` using **exactly** `k`
edges. `inf` means that no walk with exactly `k` edges exists.

| k | A | B | C | D | E | F | G |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | inf | inf | inf | inf | inf | inf |
| 1 | inf | 8 | 2 | inf | inf | inf | inf |
| 2 | inf | 5 | inf | 10 | 16 | 17 | inf |
| 3 | inf | inf | 16 | 7 | 11 | 16 | inf |
| 4 | inf | 19 | 13 | 25 | 8 | 13 | inf |
| 5 | inf | 16 | 31 | 21 | 26 | 10 | inf |

Reading the table:

- `dp[1][A]` is `inf`: the table is **exact-hop**, so the base value `dp[0][A] = 0` is not carried
  forward. `dp[1][D]` is `inf`: an in-place relaxation within one layer would wrongly give `D` a
  value through `A → C → D`.
- `dp[2][D] = 10` is the walk `A → B → D` (8 + 2). The cheaper `A → C → B → D` costs 7, but it
  needs 3 hops, so it appears in `dp[3][D] = 7`.
- Exact-hop walks may **repeat vertices**. For example, `dp[4][B] = 19` is the walk
  `A → B → D → C → B` (8 + 2 + 6 + 3), which visits `B` twice.

**Layer-aware predecessors.** `predecessors[k][v]` is the vertex `u` of the state `(k − 1, u)`.

| k | B | C | D | E | F |
|---:|---|---|---|---|---|
| 1 | A | A | — | — | — |
| 2 | C | — | B | B | C |
| 3 | — | D | B | D | D |
| 4 | C | D | C | D | D |
| 5 | C | D | B | D | E |

`A` and `G` have no predecessor in any layer, and `—` marks an unreachable state.

**At-most-K results for `A → F`.** The best target state is selected across layers 0 through `K`.

| K | Cost | Used hops | Selected route |
|---:|---:|---:|---|
| 0 | inf | None | `[]` |
| 1 | inf | None | `[]` |
| 2 | 17 | 2 | `A → C → F` |
| 3 | 16 | 3 | `A → B → D → F` |
| 4 | 13 | 4 | `A → C → B → D → F` |
| 5 | 10 | 5 | `A → C → B → D → E → F` |

- The cost never increases when `K` grows, because a larger budget only adds options.
- For `K = 3` the cheapest feasible route costs 16, which is 6 more than the unconstrained optimum.
  The unconstrained optimum of LAB 06 is 10, and it needs 5 hops, so `K = 5` is the first budget
  that reaches it. Larger budgets cannot improve it.
- **`K = 4` has two optimal routes of cost 13 and 4 hops:** `A → C → B → D → F` and
  `A → B → D → E → F`. The candidates for `dp[4][F]` are 31 through `C`, 13 through `D`, and 13
  through `E`. In the canonical edge order the edge `D → F` comes before `E → F`, and strict
  improvement keeps the first one, so the predecessor of `(4, F)` is `D`. The expected route is
  therefore `A → C → B → D → F`. The other route is equally optimal but is not selected.

Original datasets and stored baseline states must remain unchanged by every operation.

## 6. Graph Modeling Contract

A simple weighted directed graph with non-negative integer weights: no self-loops and no duplicate
directed edges.

| Representation | Type | Purpose |
|---|---|---|
| Canonical edge list | `list[tuple[str, str, int]]` | Layer transitions; each tuple is `(source, destination, weight)` |
| Vertex list | `list[str]` | Every vertex in sorted order, including isolated vertices and sinks |

Requirements:

- Vertices are sorted lexicographically, and canonical edges are sorted by source, then destination.
- The vertex list includes **every** vertex, so isolated vertices and vertices without outgoing edges
  receive a state in every layer.
- Directed edge semantics are preserved.
- The original node and edge records are not mutated.
- Graph construction stays compact. It validates the records once and builds the two structures. The
  complete structural validation infrastructure of LAB 06 is not reproduced.

**Why an edge list suits layered dynamic programming.** Every layer scans all edges once and writes
the next layer, so a flat, ordered edge list makes the processing order explicit and reproducible.
No adjacency mapping is needed.

## 7. Algorithm Selection

### Why one distance per vertex is not enough

Consider the two ways of reaching `D`:

| Route to `D` | Cost | Hops used |
|---|---:|---:|
| `A → B → D` | 10 | 2 |
| `A → C → B → D` | 7 | 3 |

Let `K = 3`. The cheaper route (cost 7) has already used all 3 hops, so it cannot continue with
`D → F`. The more expensive route (cost 10) has one hop left and reaches `F` with
`A → B → D → F` at cost 16. A table with a single value per vertex keeps only the cost 7, discards
the state that is needed, and finds no feasible route through `D`.

The cost alone does not describe a partial route: the number of hops already used decides what is
still possible. **The state must contain both the vertex and the hops used.** This does not mean that
Dijkstra's Algorithm is incapable of constrained problems in general. Vertex-only state is
insufficient, while a suitable expanded-state algorithm can solve the problem. This lab uses
**Dynamic Programming** over `(k, v)` states, because layers make the hop dimension explicit.

The state graph is acyclic even though the original graph has cycles. Every transition moves from
layer `k − 1` to layer `k`, so the layers give a natural processing order.

### Exact-hop Dynamic Programming contract

`dp[k][v]` is the minimum cost of reaching vertex `v` from the source `s` using **exactly** `k`
edges.

- Base case: `dp[0][s] = 0`, and `dp[0][v] = inf` for every other vertex.
- Transition, for `k = 1, ..., K`:

  `dp[k][v] = min(dp[k − 1][u] + weight(u, v))` over all incoming edges `(u, v)` with a finite
  `dp[k − 1][u]`.

  If no such edge exists, `dp[k][v] = inf`.

Requirements:

- Calculate layers 0 through `K`, which is `K + 1` layers.
- Read transitions only from layer `k − 1`. Never relax within the same layer.
- Initialize each new layer independently to `math.inf`.
- Use exact integer arithmetic. Only unreachable states hold `math.inf`.
- Use **strict improvement**: an equal candidate does not replace the stored value.
- Iterate through the canonical edge list in order, so the **first** predecessor that reaches the
  best value is kept on equal-cost transitions.
- **Do not carry forward** `dp[k − 1][v]` into `dp[k][v]`. This is an exact-hop table, not an
  at-most-hop table.
- Retain the complete table of `K + 1` layers.

### Layer-aware predecessor contract

- Conceptual state: `predecessors[k][v]`. For each successful transition into the state `(k, v)`,
  store the previous vertex `u`. The predecessor **state** is implicitly `(k − 1, u)`.
- Unreachable states, and every state in layer 0, have no predecessor (`None`).
- Reconstruction starts at the selected state `(k, target)` and decreases the layer by **exactly one**
  at every step until layer 0, which must hold the source. The collected route is reversed once.
- A vertex-only predecessor mapping is not used, because one vertex can have a different predecessor
  in every layer.
- Defensive checks reject a malformed chain: a missing, non-string, or unknown predecessor, a
  predecessor whose state is unreachable, and a first state that is not the source or whose base cost
  is not 0. The layer decreases by exactly one per step, so every chain reaches layer 0 by
  construction.
- An exact-hop walk may repeat a vertex. A vertex that appears in more than one layer is **not** an
  error, so repeated vertices must not be rejected.
- The defensive checks do not prove optimality. The route cost is compared with the table value.

### Final solution selection

The business constraint is **at most** `K` hops, so the answer combines layers 0 through `K`:

1. Select the target state with the **lowest total cost**.
2. Among equal costs, select the **fewest used hops**.
3. Within the selected layer, the predecessor is the deterministic one stored by the table.

| Case | Cost | Selected hop count | Route |
|---|---|---|---|
| Feasible target | Minimum over layers 0 through `K` | The smallest layer with that cost | The reconstructed route |
| Infeasible target (`inf` in every layer) | `math.inf` | `None` | `[]` |
| Source equals target | 0 | 0 | `[source]` |

With non-negative weights and fewest-hop tie-breaking, the selected optimal route does not need to
contain a cycle: removing a cycle never increases the cost and reduces the hop count. No separate
simple-path restriction is imposed on the transitions.

### Edge case strategy

Compact, parameterized deterministic fixtures will cover:

- `K = 0`, a single vertex, and source equals target.
- An unreachable target, and no feasible route under a small hop budget.
- Zero-weight edges and zero-weight cycles.
- Equal-cost alternatives with different hop counts, and with the same hop count.
- Repeated vertices in exact-hop walks.
- Input ordering independence.
- Invalid hop budgets and invalid graph inputs.
- Input mutation protection.
- A fixture that **detects accidental same-layer relaxation**: on the chain `A → B → C` with
  `K = 1`, `dp[1][C]` must be `inf`, while an in-place relaxation would give 2.

The baseline table itself also detects a carried-forward base value (`dp[1][A]`) and same-layer
relaxation (`dp[1][D]`).

### Independent reference validation strategy

An independent bounded enumeration validates the dynamic programming table on small inputs.

- Build a separate representation directly from the raw records. Do not reuse the custom canonical
  edge list or call the dynamic programming implementation.
- Enumerate all **walks**, with repeated vertices allowed, of up to a small maximum hop budget.
  Simple-path enumeration would miss the repeated-vertex states, so it is not used.
- Record the independently calculated minimum cost of every exact-hop state `(k, v)`.
- Compare **all** states of the table with the enumeration, not only the target cost.
- Verify each reconstructed route independently: it starts at the source, ends at the target, every
  consecutive pair is an existing directed edge, the number of edges equals the selected hop count,
  the count does not exceed `K`, and the independently summed cost equals the table value.
- Identical routes are **not** required when several optimal routes exist.
- Reference functions must not call the dynamic programming implementation.

The enumeration is a small-input correctness oracle, not a production routing algorithm. Its work
can grow exponentially with the hop budget (up to roughly `d^K` walks for maximum out-degree `d`).
Both implementations read the same raw records, so any shared structural validation is not
independently verified by the reference. The notebook states which components are shared.

### Complexity contract

Notation: `V` is the number of vertices, `E` the number of directed edges, `K` the maximum hop
budget, `L` the number of edges of a reconstructed walk (`L ≤ K`), and `Δ` the maximum out-degree.
The bounds assume expected constant-time hashing, constant-cost identifier comparison, and
constant-cost integer arithmetic.

| Component | Time | Space |
|---|---|---|
| Input validation and graph construction | Expected O(V + E) | O(V + E) |
| Vertex sorting and canonical edge sorting | O(V log V + E log E) | — |
| DP initialization | O((K + 1)V) | O((K + 1)V) |
| State transitions | O(KE) | — |
| Complete DP, including predecessors | O((K + 1)V + KE) | O((K + 1)V) |
| Best target state selection | O(K + 1) | O(1) |
| Layer-aware path reconstruction | O(L + 1) | O(L + 1) output |
| Walk cost validation (a vertex set and an edge lookup are built per call) | O(V + E + L) | O(V + E) |
| Selection and reconstruction for all budgets 0 through K, from one table | O((K + 1)²) | O(K + 1) per route |
| Walk cost validation for all budgets 0 through K | O((K + 1)(V + E) + (K + 1)²) | O(V + E) |
| Independent reference enumeration (not part of the routing code) | O(V + E + (K + 1)V) setup, at most Σ Δ^i walk prefixes for i = 0..K | Reference table plus an explicit stack of at most KΔ + 1 entries |

Notes:

- The table holds `K + 1` layers of `V` states, and the predecessors have the same shape, so the
  complete implementation needs `O((K + 1)V)` storage. It does **not** need only `O(V)`. A rolling
  array would reduce the distance storage but would lose the predecessors, and it is outside this
  lab.
- Each of the `K` transition layers scans all `E` edges once, so the transitions cost `O(KE)`.
- `K = 0`: no transition runs, and the cost is the `O(V)` initialization plus constant selection
  work. `E = 0`: every transition layer is empty, so the cost is `O((K + 1)V)`. A single vertex has
  `E = 0`.
- Input validation, deterministic ordering, and independent route cost validation are accounted for
  separately, as in the table.
- For a simple graph `E ≤ V(V − 1)`, so `O(E log E) = O(E log V)` for `V ≥ 2`.
- The sensitivity experiment computes one table and does not repeat the dynamic program for smaller
  budgets, but it is not an `O(K + 1)` computation: every budget repeats selection, reconstruction,
  and walk cost validation.
- The reference enumeration grows exponentially in `K` when `Δ > 1`. For `Δ ≤ 1` it expands `O(K + 1)`
  prefixes, and for `Δ = 0` only the source. The number of expanded prefixes is not the stack size.
- The notebook assertions and the chart are not part of any bound. No empirical performance or
  memory benchmark is performed.

## 8. Notebook Structure

| Section | Topic |
|---|---|
| 00 | Learning Objectives & Business Problem |
| 01 | Synthetic Payment Network Dataset |
| 02 | Constrained Optimization & State Modeling |
| 03 | Exact-Hop Dynamic Programming |
| 04 | State-Based Path Reconstruction |
| 05 | Hop Constraint Sensitivity & Visualization |
| 06 | Independent Correctness Validation |
| 07 | Complexity Analysis |
| 08 | Engineering Decision |

Notebook path: `labs/lab07/lab07_constrained_payment_routing.ipynb`.

Target size: 30 cells in total, about 15 Markdown and 15 code cells, with **35 cells as the maximum**.
The notebook contains three short student exercises and one static visualization of how the hop
budget changes the optimal cost. It must read as a completed classroom deliverable and must **not**
contain development-stage language.

**Code budget.**

- Initial planning target: 450–550 code lines in total, with an original planning upper limit of 600
  lines.
- Approved revised planning upper limit: 650 lines.
- Final measured count: **609 physical code lines** (comments and blank lines included) in 15 code
  cells. The initial 450–550 target was **not** achieved, and the original 600-line limit was exceeded
  under approved budget exceptions.
- Approved exceptions: the dataset, validation, and fixture cells of Section 01 and Section 02 use 263
  lines, including one 103-line fixture cell, which is the only code cell above 80 lines. The
  reconstruction and sensitivity cells of Sections 04 and 05 use an approved allocation of 130 lines.
- Lines per part: 263 (Sections 01–02), 90 (Section 03), 130 (Sections 04–05), 93 (Section 06), and
  33 (Section 08).
- Prefer code cells under 60 lines, and report any code cell above 80 lines.
- Keep the main dynamic programming implementation compact, use concise parameterized fixtures, and
  do not repeat validation infrastructure.
- Readability takes priority over meeting a line limit. Compressed formatting is not an acceptable
  way to reach the budget, and any necessary budget exception is reported before implementation.

### Running the notebook

Run it from the repository root with the project environment installed (`uv sync`):

```text
uv run jupyter lab labs/lab07/lab07_constrained_payment_routing.ipynb
```

Run the cells from top to bottom ("Restart & Run All"); later cells reuse earlier variables. The
committed notebook keeps its outputs cleared.

## 9. Scope Constraints

- ~30-minute guided implementation, led by the instructor, with a 40-minute planning upper limit
  (target durations only; not verified).
- Participants are not expected to write all code from scratch.
- Small static synthetic dataset (7 nodes, 12 edges), plus tiny fixtures for edge cases.
- Three short student exercises and one static visualization.
- Basic assertion-based correctness validation and concise complexity analysis.
- Independent execution from a clean kernel; no dependency on previous LABs.
- No new dependencies, and no new architecture, design patterns, or class hierarchies.
- A single constraint, the hop budget. Multi-constraint routing is reserved for LAB 08.

## 10. Out of Scope

- Real customer or bank transaction data
- Actual payment execution
- Signed edge-weight scenarios
- Negative-cycle analysis
- Reimplementation of Dijkstra's Algorithm or Bellman-Ford
- Multi-constraint routing (LAB 08)
- Liquidity and capacity constraints
- Multi-objective optimization
- Minimum-cost flow
- K-shortest paths
- Rolling array optimization
- Dynamic shortest path maintenance
- Production-scale performance or memory benchmarking
- API or database integration
- New dependencies

## 11. Acceptance Criteria

Finite integer costs are compared exactly. Unreachable states use `math.inf` consistently. No
criterion is marked as passed before the implementation and its validation exist.

| # | Criterion | Validation method |
|---|---|---|
| AC-1 | Invalid graph inputs and invalid hop budgets raise `ValueError` | Assert `ValueError` for non-list input, non-dictionary records, missing fields, duplicate, blank, or non-string IDs and names, unknown endpoints, boolean, floating-point, or negative weights, duplicate directed edges, self-loops, an empty node dataset, unknown source or target, and a negative, boolean, or non-integer `K` |
| AC-2 | The synthetic graph matches the independent structural ground truth | Assert 7 vertices, 12 directed edges, total weight 63, source `A`, target `F`, default `K = 3`, and the unreachable vertex `G` |
| AC-3 | The deterministic canonical representation preserves all vertices and edges | Assert sorted vertices, sorted canonical edges, all seven vertices present, all twelve edges present, and the same result for reordered records |
| AC-4 | Layer zero matches the exact-hop base case | Assert `dp[0][A] = 0` and `inf` for every other vertex |
| AC-5 | State transitions read only the preceding layer | Assert the chain fixture (`dp[1][C] = inf` for `A → B → C`), `dp[1][A] = inf`, and `dp[1][D] = inf` |
| AC-6 | The complete baseline exact-hop table matches the independent ground truth | Exact comparison of layers 0 through 5 with the table in Section 5, for all seven vertices |
| AC-7 | At-most-hop target solutions match the expected results for `K = 0` through `5` | Exact comparison of cost, used hops, and route with the table in Section 5 |
| AC-8 | Reconstructed routes are feasible, satisfy the hop budget, and match the optimal cost | Assert the start and end vertices, existing directed edges, edge count equal to the selected hops and at most `K`, and an independently summed cost equal to the table value |
| AC-9 | Infeasible targets and source-equals-target cases are handled correctly | Assert cost `math.inf`, hops `None`, and `[]` for `K = 0, 1` and for `G`; assert cost 0, hops 0, and `[source]` for the source |
| AC-10 | Equal-cost transitions and the final selection follow the approved tie-breaking contract | Assert predecessor `D` for the state `(4, F)`, the route `A → C → B → D → F` for `K = 4`, and the fewest-hop choice on fixtures with equal-cost alternatives |
| AC-11 | Cycles, zero-weight edges, and repeated-vertex exact-hop states are handled correctly | Assert the walk `A → B → D → C → B` for the state `(4, B)`, and zero-weight edge and cycle fixtures against the enumeration |
| AC-12 | Independent bounded enumeration confirms the state correctness and route feasibility | Compare every state of the table with the independent walk enumeration on the baseline and on the fixtures |
| AC-13 | Original inputs and stored baseline states remain unchanged | Compare deep copies before and after every operation |
| AC-14 | The notebook executes successfully from a clean kernel independently of previous LABs | Clean-kernel execution with `jupyter nbconvert --execute` |
| AC-15 | The notebook satisfies the approved instructional scope and cell budget | Cell counts within the Section 8 targets, code lines within the budget, and no Section 10 items present |

## 12. Development Roadmap

| Stage | Description | Status |
|---|---|---|
| Stage 01 | Business Problem & Scope | Completed |
| Stage 02 | Synthetic Dataset & State Modeling | Completed |
| Stage 03 | Exact-Hop Dynamic Programming | Completed |
| Stage 04 | Path Reconstruction & Hop Sensitivity | Completed |
| Stage 05 | Correctness Testing & Complexity | Completed |
| Stage 06 | Engineering Decision & Validation | Completed |

Each stage requires approval before the next begins.

## 13. Expected Learning Outcomes

Participants will be able to:

- Explain why a hop budget needs an expanded state instead of one distance per vertex.
- Write and trace the exact-hop recurrence, including its base case and strict improvement.
- Explain why the table reads only the previous layer and does not carry values forward.
- Reconstruct a route through layer-aware predecessors and verify its edge count and cost.
- Select the best target state across layers, and represent an infeasible target with `math.inf`,
  `None`, and an empty route.
- Explain why exact-hop walks may repeat vertices and why the selected optimal route need not.
- Predict how the optimal cost changes as the hop budget grows.
- Verify a dynamic programming table with an independent bounded enumeration.
- State the complexity of each phase, including the `O((K + 1)V)` storage of the complete table.
- Treat the results as synthetic educational values, not real transfer fees.
