# LAB 08 — Multi-Constraint Payment Routing Engine

## 1. Overview

| Item | Value |
|---|---|
| Lab | 08 |
| Title | Multi-Constraint Payment Routing Engine |
| Session | Day 02 — Session 08 |
| Topic | Hop- and Risk-Constrained Shortest Paths with Multi-Dimensional Dynamic Programming |
| Language | Python 3.12 |
| Format | Jupyter Notebook, instructor-led |
| Notebook | `labs/lab08/lab08_multi_constraint_payment_routing.ipynb` |
| Target Hands-on Duration | ~30 minutes, with a 40-minute planning upper limit; an unverified planning target, not yet validated in a real classroom |
| Data | Fully synthetic |

This lab finds the cheapest interbank payment route that uses **at most K hops** and consumes **at most
R risk units**. LAB 07 showed that one distance per vertex is not enough under a hop budget. This lab
adds a second resource, so the state grows from `(hops used, vertex)` to
`(hops used, risk consumed, vertex)`. Participants fill a dense three-dimensional dynamic programming
table layer by layer, select the best state across both budgets, reconstruct the route through
predecessor states, and study how the two budgets change the optimal cost and how the state space grows.

The lab reuses the LAB 07 graph topology and edge weights as a copy and adds a risk score to every edge.
It is **independent** of LAB 01 through LAB 07: the notebook imports nothing from earlier notebooks. It
is a mathematical optimization exercise, not a production payment routing engine.

## 2. Business Problem

An originating bank must send a payment to a beneficiary bank through correspondent banks, payment hubs,
clearing banks, and settlement providers. Every directed hop has a synthetic integer **routing cost** and
a synthetic integer **risk score**. The objective is to find a route of **minimum total cost** that
satisfies two hard constraints:

- **Maximum hop budget `K`:** the route uses at most `K` hops.
- **Maximum cumulative risk budget `R`:** the risk scores along the route add up to at most `R`.

**A hop is one directed edge traversal, not an intermediate institution.** A route with `k` hops has `k`
edges and passes through `k − 1` intermediate institutions.

Both constraints are **hard**. A route that violates either one is infeasible, however cheap it is.
**Risk is not a weighted component of the cost function.** The notebook never trades cost against risk,
and it does not compute a combined score.

The lab answers the following questions:

- What is the cheapest feasible route under a hop budget and a risk budget?
- Why can the unconstrained minimum-cost route be infeasible?
- Why is a hop budget alone not enough?
- Why must the state contain both the hops used and the risk consumed?
- How do the two budgets change feasibility and the optimal cost?
- How does the state space grow when a resource dimension is added?

### Cost and risk model

All costs and risks are **synthetic, additive, non-negative integer scores**. They are not real payment
fees, currency amounts, or measurements of actual banking risk. The graph and its edge attributes stay
fixed during each optimization run.

### Why the constraints matter

On the baseline network, with source `A`, target `F`, `K = 3`, and `R = 4`:

| Question | Best route | Cost | Hops | Risk | Feasible for `K = 3`, `R = 4`? |
|---|---|---:|---:|---:|---|
| Unconstrained minimum cost | `A → C → B → D → E → F` | 10 | 5 | 10 | No: 5 hops and risk 10 |
| Hop budget only, `K = 3` | `A → B → D → F` | 16 | 3 | 5 | No: risk 5 exceeds 4 |
| Risk budget only, `R = 4` | `A → C → D → E → F` | 14 | 4 | 4 | No: 4 hops exceed 3 |
| Both budgets | `A → C → D → F` | 17 | 3 | 4 | Yes |

- **Feasibility.** The cheapest route of each single-constraint problem violates the other constraint.
  A budget pair can also leave no feasible route at all. For `K = 2`, `R = 4` no route exists.
- **Optimality.** Every added constraint shrinks the set of feasible routes, so the optimal cost can only
  stay equal or rise. The cost 17 under both budgets is at least the costs 16 and 14 under one budget.
- **Why one constraint is not enough.** A hop budget limits the length of a route, but it says nothing
  about the risk of its edges. The cheapest route under `K = 3` has risk 5, so it breaks the risk budget.
- **Why both must be in the state.** The cost of a partial route does not tell what it may still do. The
  hops left and the risk left both decide which edges can follow. A state without them cannot
  decide whether a continuation is allowed.
- **State growth.** Every added resource dimension multiplies the number of states by the size of its
  budget range. The dense table of LAB 07 holds `(K + 1)V` states. This lab holds `(K + 1)(R + 1)V`.

### Assumptions

- Edge costs and risks are additive and independent of the selected route.
- The graph, the edge attributes, and both budgets are fixed during each optimization run.
- The only constraints are the hop budget and the risk budget. There are no capacity or liquidity
  constraints.
- No payment is executed.

This is a **mathematical optimization problem**, not a production payment routing engine.

## 3. Learning Objectives

After this lab, participants can:

- Explain why one value per vertex, or one value per `(hops used, vertex)`, is not enough under a hop
  budget and a risk budget.
- Define the expanded state `(k, r, v)` and write the multi-dimensional recurrence.
- Fill a dense dynamic programming table from a base case, reading only the previous hop layer and the
  correct previous risk state.
- Store predecessor states as `(previous vertex, previous risk)` and reconstruct a route that decreases
  the hop layer by exactly one per step.
- Select the best target state across all hop layers and all risk values with an explicit tie-breaking
  order.
- Handle infeasible budgets, zero budgets, and source-equals-target consistently.
- Explain why exact-state walks may repeat vertices while a selected optimal route need not.
- Distinguish a single-constraint optimum from the multi-constraint optimum on the same graph.
- Verify a dense table with an independent bounded walk enumeration.
- State the time and space complexity of each phase, and explain why the bounds are pseudo-polynomial.
- Describe how the optimal cost changes with the hop budget and the risk budget, and how the state space
  grows with each resource dimension.

## 4. Prerequisites

- Python basics: functions, lists, dictionaries, sets, tuples.
- Exact-hop dynamic programming from LAB 07: the state `(k, v)`, the base case, previous-layer
  transitions, layer-aware predecessors, and route reconstruction.
- Shortest path vocabulary from LAB 06 (weighted directed graph, edge relaxation, predecessor mapping,
  unreachable vertices represented by `math.inf`).
- Graph vocabulary from LAB 02 and LAB 04 (directed edge, cycle, DAG, reachability).
- Dynamic Programming vocabulary from LAB 03 through LAB 05 (state, base case, transition, processing
  order).
- Environment: Python 3.12, JupyterLab, NetworkX, and Matplotlib, already defined in `pyproject.toml`.
  The heatmap also imports NumPy, which Matplotlib installs as its own dependency.
- No dependency changes are required.

LAB 08 does not use Dijkstra or Bellman-Ford, and it does not import any earlier notebook.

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

The topology and the weights are those of LAB 07. The risk column is new.

| Source | Destination | Weight | Risk |
|---|---|---:|---:|
| A | B | 8 | 1 |
| A | C | 2 | 3 |
| B | D | 2 | 3 |
| B | E | 8 | 1 |
| C | B | 3 | 3 |
| C | D | 9 | 0 |
| C | F | 15 | 4 |
| D | C | 6 | 1 |
| D | E | 1 | 0 |
| D | F | 6 | 1 |
| E | F | 2 | 1 |
| G | F | 1 | 1 |

Raw data representations:

- `nodes: list[dict]` with the required fields `node_id` and `node_name`.
- `edges: list[dict]` with the required fields `source`, `destination`, `weight`, and `risk`.

All records are synthetic. The dataset is defined inside the LAB 08 notebook.

### Expected main graph

| Property | Value |
|---|---|
| Vertices | 7 |
| Directed edges | 12 |
| Total edge weight | 63 |
| Total edge risk | 19 |
| Source | `A` |
| Target | `F` |
| Default maximum hop budget | `K = 3` |
| Default maximum risk budget | `R = 4` |
| Sensitivity maximum hop budget | `K = 5` |
| Sensitivity maximum risk budget | `R = 10` |
| Unreachable vertex from `A` | `G` |

The graph contains directed cycles, for example `C → D → C` (cost 15, risk 1) and `B → D → C → B` (cost
11, risk 7). Cycles are allowed. `G` has an outgoing edge `G → F` but no incoming edge, so it is
unreachable from `A` in every hop layer and every risk state.

### Input validation contract

| Input | Rule |
|---|---|
| Node records | Must be a non-empty list of dictionaries with the fields `node_id` and `node_name` |
| Node IDs | Non-blank strings, unique and case-sensitive; never silently normalized |
| Node names | Non-blank strings |
| Edge records | Must be a list (an empty list is valid) of dictionaries with the fields `source`, `destination`, `weight`, and `risk` |
| Endpoints | Non-blank strings that reference existing nodes |
| Weights and risks | Each satisfies `type(value) is int` and `value >= 0`; `bool`, `float`, negative, and non-numeric values are rejected; zero is valid |
| Duplicate directed edges | Rejected (a repeated `(source, destination)` pair) |
| Self-loops | Rejected |
| Opposite-direction edges | Allowed |
| Source and target | Must be strings that identify existing vertices; unknown identifiers are rejected |
| Hop budget `K` and risk budget `R` | Each an integer `>= 0`; `bool` and other types are rejected |
| Special cases | `K = 0`, `R = 0`, and source equals target are valid |
| Unknown additional fields | May be ignored |

Invalid inputs raise `ValueError`, and original datasets remain unchanged.

### Independent ground truth (baseline dataset)

The values below were derived by two separate calculations that agree on **all 462 dense states** of the
baseline for `K = 5` and `R = 10`: an exhaustive walk enumeration that prunes only walks whose risk
exceeds `R`, and a layered recurrence in a scratchpad script.

**Reference problems for `A → F`.**

| Problem | Cost | Hops | Risk | Route |
|---|---:|---:|---:|---|
| Default, `K = 3`, `R = 4` | 17 | 3 | 4 | `A → C → D → F` |
| Unconstrained | 10 | 5 | 10 | `A → C → B → D → E → F` |
| Hop budget only, `K = 3` | 16 | 3 | 5 | `A → B → D → F` |
| Risk budget only, `R = 4` | 14 | 4 | 4 | `A → C → D → E → F` |

A bounded enumeration is enough to verify the unconstrained and the risk-only optimum. Costs and risks
are non-negative, so removing a cycle from a walk never increases its cost or its risk, and an optimal
route can always be a simple route. Every simple route from `A` to `F` in this graph has at most five
edges, because `A` can reach only six vertices (`G` is unreachable).

**Selected solutions for budget pairs.** The best target state is selected across the hop layers 0
through `K` and the risk values 0 through `R`.

| K | R | Cost | Hops | Risk | Route |
|---:|---:|---:|---:|---:|---|
| 0 | 10 | inf | None | None | `[]` |
| 1 | 10 | inf | None | None | `[]` |
| 2 | 4 | inf | None | None | `[]` |
| 2 | 7 | 17 | 2 | 7 | `A → C → F` |
| 3 | 2 | inf | None | None | `[]` |
| 3 | 3 | 18 | 3 | 3 | `A → B → E → F` |
| 3 | 4 | 17 | 3 | 4 | `A → C → D → F` |
| 3 | 5 | 16 | 3 | 5 | `A → B → D → F` |
| 4 | 4 | 14 | 4 | 4 | `A → C → D → E → F` |
| 4 | 5 | 13 | 4 | 5 | `A → B → D → E → F` |
| 4 | 10 | 13 | 4 | 5 | `A → B → D → E → F` |
| 5 | 4 | 14 | 4 | 4 | `A → C → D → E → F` |
| 5 | 10 | 10 | 5 | 10 | `A → C → B → D → E → F` |

- The cost never increases when `K` or `R` grows, because a larger budget only adds options.
- For `K = 3` the budget pair `(3, 4)` costs 17, which is 7 more than the unconstrained optimum. The
  pair `(5, 10)` is the first one that reaches it: `(5, 9)` still costs 13.
- **`K = 4`, `R = 10` has two optimal routes of cost 13 and 4 hops:** `A → B → D → E → F` with risk 5 and
  `A → C → B → D → F` with risk 10. The final tie-breaking order (cost, then hops, then risk) selects
  the route with **risk 5**.

**Dense state space for `K = 5`, `R = 10`.** The table has `6 × 11 × 7 = 462` dense states.

| Measure | Value |
|---|---:|
| Dense states | 462 |
| Reachable states | 38 |
| Unreachable states | 424 |
| Reachable states per hop layer `k = 0..5` | `[1, 2, 5, 9, 11, 10]` |

`G` is unreachable in every hop layer and every risk state.

**Selected exact states.** `dp[k][r][v]` is the cost of the cheapest walk with exactly `k` edges and
exactly risk `r` that ends at `v`. The notebook verifies all 462 states. The README lists only these
ten.

| State | Cost | Walk |
|---|---:|---|
| `dp[0][0]["A"]` | 0 | `A` |
| `dp[1][1]["B"]` | 8 | `A → B` |
| `dp[1][3]["C"]` | 2 | `A → C` |
| `dp[2][3]["D"]` | 11 | `A → C → D` |
| `dp[2][4]["D"]` | 10 | `A → B → D` |
| `dp[3][4]["F"]` | 17 | `A → C → D → F` |
| `dp[3][5]["F"]` | 16 | `A → B → D → F` |
| `dp[4][5]["F"]` | 13 | `A → B → D → E → F` |
| `dp[4][10]["F"]` | 13 | `A → C → B → D → F` |
| `dp[5][10]["F"]` | 10 | `A → C → B → D → E → F` |

Original datasets and stored baseline states must remain unchanged by every operation.

## 6. Graph Modeling Contract

A simple weighted directed graph with non-negative integer weights and risks: no self-loops and no
duplicate directed edges.

| Representation | Type | Purpose |
|---|---|---|
| Canonical edge list | `list[tuple[str, str, int, int]]` | Layer transitions; each tuple is `(source, destination, weight, risk)` |
| Vertex list | `list[str]` | Every vertex in sorted order, including isolated vertices and sinks |

Requirements:

- Vertices are sorted lexicographically, and canonical edges are sorted by source, then destination.
- The vertex list includes **every** vertex, so isolated vertices and vertices without outgoing edges
  receive a state in every layer and every risk row.
- Directed edge semantics are preserved.
- The original node and edge records are not mutated.
- Graph construction stays compact. It validates the records once and builds the two structures. The
  complete structural validation infrastructure of the earlier labs is not reproduced.

**Why an edge list suits the dense dynamic program.** Every transition scans all edges for one
`(k, r)` pair and writes one state row, so a flat, ordered edge list makes the processing order explicit
and reproducible. No adjacency mapping is needed.

## 7. Algorithm Selection

### Why one distance per state is not enough

Two partial routes reach the clearing bank `D` in two hops:

| Route to `D` | Cost | Hops used | Risk consumed |
|---|---:|---:|---:|
| `A → B → D` | 10 | 2 | 4 |
| `A → C → D` | 11 | 2 | 3 |

Let `K = 3` and `R = 4`. The edge `D → F` costs 6, uses one hop, and consumes risk 1.

- The **cheaper** route (cost 10) has consumed the whole risk budget, so it cannot continue through
  `D → F`: its risk would become 5.
- The **more expensive** route (cost 11) has risk left. It continues through `D → F` and reaches the
  beneficiary with `A → C → D → F`, cost 17, 3 hops, risk 4.

A table `dp[k][v]` keeps one value per hop layer and vertex. For `(2, D)` it keeps the cost 10 and
**discards** the cost 11, which is exactly the state that can still reach `F` within the budgets. The
hops used and the risk consumed are both part of what a partial route can still do, so **the state must
contain both**.

This does not mean that every constrained shortest path algorithm fails on this problem. The state with
fewer dimensions is insufficient, while an algorithm over an **expanded state** can solve it. This lab
expands the state to `(k, r, v)` and solves it with Dynamic Programming.

### Multi-dimensional Dynamic Programming contract

`dp[k][r][v]` is the minimum cost of reaching vertex `v` from the source `s` using **exactly** `k` edges
and consuming **exactly** `r` risk units.

- Base case: `dp[0][0][s] = 0`, and every other state is `math.inf`.
- Transition, for `k = 1, ..., K` and `r = 0, ..., R`:

  ```text
  dp[k][r][v] = min over incoming edges (u, v) with risk(u, v) <= r
                and a finite dp[k - 1][r - risk(u, v)][u]
                of dp[k - 1][r - risk(u, v)][u] + weight(u, v)
  ```

  If no such edge exists, `dp[k][r][v] = math.inf`.

Requirements:

- Allocate the hop layers `0` through `K` and the risk values `0` through `R` for **every** vertex:
  `(K + 1)(R + 1)V` dense states.
- Read transitions only from layer `k − 1`. Never relax within the same layer.
- Do **not** carry forward a previous-layer cost or a lower-risk cost. The table is exact-hop and
  exact-risk, not an at-most table.
- Do **not** merge different risk states. A state with less consumed risk is not copied into a state with
  more consumed risk.
- Give every state row its own independent dictionary.
- Use exact integer arithmetic. Only unreachable states hold `math.inf`.
- Use **strict improvement**: an equal candidate does not replace the stored value.
- Process the hop layers in increasing order, the risk values in increasing order, and the canonical edge
  list in its order, so the **first** predecessor that reaches the best value is kept on equal costs.
- Retain the complete table.
- Do not cap `K` at `V − 1`.

Zero-risk and zero-cost edges are valid. A transition into layer `k` always reads layer `k − 1`, so the
hop dimension advances even when the risk does not. The layered state graph is **acyclic** even when the
original graph has cycles, and an exact-state walk may repeat vertices.

### Predecessor state contract

- Conceptual state: `predecessors[k][r][v]`. For each successful transition into `(k, r, v)`, store the
  pair `(previous_vertex, previous_risk)`. The predecessor **state** is `(k − 1, previous_risk,
  previous_vertex)`, because the preceding hop layer is implicitly `k − 1`.
- Unreachable states and the base state `(0, 0, source)` have the predecessor `None`.
- Reconstruction starts at the selected exact-hop and exact-risk target state and follows the stored
  predecessor. It decreases the hop layer by **exactly one** per step, recovers the previous risk, and
  stops at `(0, 0, source)`. The collected route is reversed once.
- A predecessor mapping without the hop layer and the risk is not used, because one vertex can have a
  different predecessor in every `(k, r)` state.
- Defensive checks reject a malformed chain: a missing, non-pair, or unknown predecessor, a previous risk
  outside the range of the state, a predecessor state that is unreachable, and a chain that does not end
  at `(0, 0, source)` with base cost 0.
- A vertex that appears in more than one layer is **not** an error, so repeated vertices must not be
  rejected. There is no vertex-only visited set.
- The reconstructed walk must have exactly the selected hop count and exactly the selected risk. The
  defensive checks do not prove optimality. Cost, risk, and directed edge feasibility are verified
  independently.

### Final solution selection

The business constraints are **at most** `K` hops and **at most** `R` risk, so the answer combines all
states of the target vertex with `0 <= k <= K` and `0 <= r <= R`:

1. Select the state with the **lowest total cost**.
2. Among equal costs, select the **fewest used hops**.
3. Among equal costs and equal hops, select the **lowest consumed risk**.
4. Within the selected state, the predecessor is the deterministic one stored by the table.

The conceptual solution is `(cost, used_hops, consumed_risk, route)`.

| Case | Cost | Used hops | Consumed risk | Route |
|---|---|---|---|---|
| Feasible target | Minimum over the allowed states | Smallest with that cost | Lowest with that cost and hops | The reconstructed route |
| Infeasible target (`math.inf` in every allowed state) | `math.inf` | `None` | `None` | `[]` |
| Source equals target | 0 | 0 | 0 | `[source]` |

With non-negative costs and risks and this tie-breaking order, a selected optimal route does not need a
cycle. Removing a cycle never increases the cost or the risk and strictly reduces the hop count, so the
shorter walk stays within both budgets and ranks before the walk with the cycle. Exact-state walks may
still repeat vertices.

### Edge case strategy

Compact, parameterized deterministic fixtures will cover:

- A zero hop budget, and a zero risk budget with a feasible zero-risk route.
- A single vertex, source equals target, an empty edge list, and an unreachable target.
- Hop infeasibility and risk infeasibility.
- A fixture that **detects same-layer relaxation**: on the chain `A → B → C` with `K = 1`, the state of
  `C` must stay unreachable.
- **Exact-risk state isolation:** a cost reached with less risk must not appear in a state with more
  risk.
- Zero-cost and zero-risk edges and cycles.
- Repeated vertices in exact states.
- Equal-cost transitions into the same state, equal-cost routes with different hop counts, and
  equal-cost routes with equal hops and different risks.
- Input ordering independence.
- Invalid budgets and invalid risk values.
- Input mutation protection.

Representative fixture data is reused. The complete LAB 07 test suite is not reproduced.

### Independent reference validation strategy

A bounded exhaustive walk enumeration validates the dense table on small inputs.

- Build a separate adjacency representation directly from the raw records. Do not call the custom graph
  builder, reuse the canonical edge list, or call the dynamic programming implementation.
- Track the current vertex, the hops used, the risk consumed, and the accumulated cost. Enumerate all
  bounded **walks**, with repeated vertices allowed, and record the minimum cost of every exact-hop and
  exact-risk state. Simple-path enumeration is not the exact-state oracle, because it would miss the
  repeated-vertex states.
- Pruning a walk whose consumed risk exceeds `R` is valid, because edge risks are non-negative and
  extending the walk cannot lower its risk. Never prune a walk because another walk reaches the same
  state more cheaply.
- Compare the **complete** dense table, including the unreachable states, not only the target cost.
- Verify each reconstructed route independently: it starts at the source, ends at the target, every
  consecutive pair is an existing directed edge, the edge count equals the selected hops, the
  independently summed cost and risk equal the selected values, and both budgets hold.
- Verify the final target selection and the tie-breaking order against the independently enumerated
  costs. Identical routes are **not** required when several optimal routes exist.
- Reference functions must not call the dynamic programming implementation.

The enumeration is a small-input correctness oracle, not a production routing algorithm. It assumes
structurally valid records and is not an input validator. Its work can grow exponentially with the hop
budget. Both implementations read the same raw records, so any shared structural validation is not
independently verified by the reference. The notebook states which components are shared.

### Complexity contract

Notation: `V` is the number of vertices, `E` the number of directed edges, `K` the maximum hop budget,
`R` the maximum risk budget, `L` the number of edges of a reconstructed walk (`L ≤ K`), and `Δ` the
maximum out-degree. The bounds assume expected constant-time hashing, constant-cost identifier
comparison, and constant-cost integer arithmetic.

| Component | Time | Space |
|---|---|---|
| Input validation and graph construction | Expected O(V + E) | O(V + E) |
| Vertex sorting and canonical edge sorting | O(V log V + E log E) | — |
| DP initialization | O((K + 1)(R + 1)V) | O((K + 1)(R + 1)V) |
| State transitions | O(K(R + 1)E) | — |
| Complete DP, including predecessors | O((K + 1)(R + 1)V + K(R + 1)E) | O((K + 1)(R + 1)V) |
| Best target state selection | O((K + 1)(R + 1)) | O(1) |
| Layer-aware path reconstruction | O(L + 1) | O(L + 1) output |
| Independent route cost and risk verification (a vertex set and an edge lookup are built per call) | O(V + E + L) | O(V + E) |
| Repeated selection for `P` budget pairs from one table of the largest budgets | O(Σ (Kᵢ + 1)(Rᵢ + 1)) | O(1) per selection |
| Independent reference enumeration (not part of the routing code) | O(V + E + (K + 1)(R + 1)V) setup, at most Σ Δ^i walk prefixes for i = 0..K | Reference table plus a stack of at most KΔ + 1 entries |

Notes:

- The table holds `K + 1` layers of `R + 1` rows of `V` states, and the predecessors have the same
  shape. The storage is `O((K + 1)(R + 1)V)`, not `O(V)`.
- Each of the `K` transition layers visits `R + 1` risk values and scans all `E` edges once per value, so
  the transitions cost `O(K(R + 1)E)`.
- **Do not simplify `R + 1` to `R`.** With `R = 0` there is still one risk row per layer, and only edges
  with risk 0 can be used. `K = 0`: no transition runs, and the cost is the `O((R + 1)V)` initialization
  plus constant selection work. `E = 0`: every transition layer scans no edge, so the cost is
  `O((K + 1)(R + 1)V)`. A single vertex has `E = 0`.
- A table computed for the largest budgets contains the table of every smaller pair, because a state
  with risk `r` depends only on states with a smaller or equal risk. Smaller budgets therefore need no
  new table, only a new selection. Repeating the selection for all pairs of a grid costs
  `O((K + 1)²(R + 1)²)` with the simple scan of this lab.
- **Pseudo-polynomial.** The bounds are polynomial in the **numeric values** of `K` and `R`. They are
  not polynomial in the length of the encoding of `K` and `R`, which is only `O(log K + log R)` bits, so
  the work can be exponential in the input length.
- The state count `(K + 1)(R + 1)V` is a theoretical count. It is **not** a measured memory consumption
  value, because the size of Python objects is not part of the model. No empirical performance or memory
  benchmark is performed.
- For a simple graph `E ≤ V(V − 1)`, so `O(E log E) = O(E log V)` for `V ≥ 2`.
- The reference enumeration grows exponentially in `K` when `Δ > 1`, and risk pruning only reduces it.
  For `Δ ≤ 1` it expands `O(K + 1)` prefixes, and for `Δ = 0` only the source. The number of expanded
  prefixes is not the stack size.
- The reference enumeration, the notebook assertions, and the chart are not part of the routing bounds.

### State space growth

For `K = 5` and `R = 10`, the baseline has `6 × 11 × 7 = 462` dense states, which is `R + 1 = 11` times
the 42 states of the LAB 07 table for `K = 5`. Only 38 of the 462 states are reachable. A budget range
multiplies the dense state count, so `d` risk-like budgets in addition to the hop budget give
`(K + 1)(R₁ + 1)···(R_d + 1)V` states.
This lab implements the dense table only. Two ideas stay conceptual:

- **Sparse representation:** store only the reachable states, for example 38 instead of 462.
- **Dominance pruning:** discard a state that another state at the same vertex matches or beats in cost,
  hops, and risk. This fits an at-most formulation, but it would remove states from the exact
  tables that the notebook verifies, and it is not implemented.

## 8. Notebook Structure

| Section | Topic |
|---|---|
| 00 | Learning Objectives & Business Problem |
| 01 | Synthetic Payment Network Dataset |
| 02 | Multi-Constraint Optimization & State Modeling |
| 03 | Multi-Dimensional Dynamic Programming |
| 04 | Multi-Dimensional Path Reconstruction |
| 05 | Hop and Risk Sensitivity Analysis |
| 06 | Independent Correctness Validation |
| 07 | Complexity & State Space Explosion |
| 08 | Engineering Decision |

Notebook path: `labs/lab08/lab08_multi_constraint_payment_routing.ipynb`.

Target size: 30 cells in total, about 15 Markdown and 15 code cells, with **35 cells as the maximum**.
The notebook contains three short student exercises and one static visualization of how the hop budget
and the risk budget change the optimal cost. It must read as a completed classroom deliverable and must
**not** contain development-stage language.

**Code budget (original planning targets, not measurements).** The actual budget history and the final
line count are documented in "Final notebook and code budget" below.

- 550–650 code lines in total, with a planning upper limit of 700 lines. Lines are physical source
  lines, and comments and blank lines are counted.
- Prefer code cells under 60 lines, and report any code cell above 80 lines.
- Keep the central dynamic programming implementation compact, reuse the fixture helpers and the
  validation logic, and do not duplicate validation infrastructure.
- Readability takes priority over meeting a line limit. Compressed formatting is not an acceptable way
  to reach the budget.
- **Budget gate.** Before a stage modifies the notebook, its candidate code is prepared outside the
  repository and its physical lines are counted. If the stage budget is exceeded, the stage stops before
  modifying the repository and requests approval.

### Final notebook and code budget

The completed notebook has **30 cells**: 15 Markdown cells and 15 code cells, within the maximum of 35.
It contains three Markdown-only student exercises (Sections 03, 04, and 05) and one static heatmap
(Section 05).

**The original code target of 550–650 lines was not achieved.** The notebook has **765 physical code
lines**, including comments and blank lines. Every stage that exceeded its allocation stopped before
modifying the notebook, reported the required exception, and continued only after approval. The approved
exceptions are listed below. They do not meet the original target. They document the actual budget.

| Item | Original plan | Approved final |
|---|---:|---:|
| Code target | 550–650 | not achieved |
| Planning upper limit | 700 | 750, then 765 |
| Projected allocation | 645 | 765 |
| Stage 02 allocation (dataset and state modeling) | 240 | 286 |
| Stage 03 allocation (multi-dimensional DP) | 115 | 139 |
| Stage 04 allocation (reconstruction and sensitivity) | 140 | 177 |
| Stage 05 allocation (independent validation) | 110 | 125 |
| Stage 06 allocation (final checkpoint) | 40 | 38 |

The revised upper limits were 700 → 750 (Stage 03 approval) → 765 (Stage 05 approval). The actual physical
code lines per code cell, in notebook order, are 34, 59, 25, 63, 105, 34, 50, 55, 77, 65, 35, 29, 75, 21,
and 38. Only the fixture cell with 105 lines exceeds 80 lines (approved exception). The cells with 63,
77, 65, and 75 lines exceed the preferred 60 lines.

### Running the notebook

Run the notebook from the repository root with the project environment installed
(`uv sync`):

```text
uv run jupyter lab labs/lab08/lab08_multi_constraint_payment_routing.ipynb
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
- Two constraints only: the hop budget and the risk budget, both hard constraints.

## 10. Out of Scope

- Real banking or customer data
- Actual payment execution
- Real credit or operational risk modeling
- Negative cost or risk values
- Reimplementation of Dijkstra's Algorithm or Bellman-Ford
- More than two resource constraints
- Weighted multi-objective optimization
- Pareto-frontier algorithms
- Dominance pruning implementation
- Sparse DP implementation
- Rolling array optimization
- Minimum-cost flow
- Liquidity and capacity constraints
- Dynamic routing updates
- Production-scale benchmarking
- API or database integration
- New dependencies

## 11. Acceptance Criteria

Finite integer costs and risks are compared exactly. Unreachable states use `math.inf` consistently. The
criteria were evaluated against the completed notebook. The results are listed after the table.

| # | Criterion | Validation method |
|---|---|---|
| AC-1 | Invalid graph records, edge attributes, and routing budgets raise `ValueError` | Assert `ValueError` for non-list input, non-dictionary records, missing fields including `risk`, duplicate, blank, or non-string IDs and names, unknown endpoints, boolean, floating-point, negative, or non-numeric weights and risks, duplicate directed edges, self-loops, an empty node dataset, unknown source or target, and a negative, boolean, or non-integer `K` or `R` |
| AC-2 | Structural graph ground truth matches the approved dataset | Assert 7 vertices, 12 directed edges, total weight 63, total risk 19, source `A`, target `F`, default `K = 3` and `R = 4`, sensitivity maxima `K = 5` and `R = 10`, and the unreachable vertex `G` |
| AC-3 | The canonical graph representation is deterministic | Assert sorted vertices, edges sorted by source and destination as 4-tuples, all seven vertices and twelve edges present, and the same result for reordered records |
| AC-4 | The dense DP base state and the layer independence are correct | Assert `dp[0][0][A] = 0` and `math.inf` for every other state, `K + 1` layers with `R + 1` risk rows, every vertex in every row, and no dictionary shared between rows |
| AC-5 | Transitions read only the previous hop layer and the correct previous risk state | Assert the chain fixture (`C` unreachable for `A → B → C` with `K = 1`), the exact-risk isolation fixture, and the stored predecessors `(previous vertex, previous risk)` |
| AC-6 | Baseline exact-state costs match the independent ground truth | Exact comparison of all 462 dense states for `K = 5`, `R = 10` (38 reachable, 424 unreachable, per layer `[1, 2, 5, 9, 11, 10]`), including the ten listed states |
| AC-7 | The default solution and the selected budget-pair solutions match the expected results | Exact comparison of cost, hops, risk, and route for the default pair, the 13 pairs of Section 5, and the unconstrained, hop-only, and risk-only references |
| AC-8 | Reconstructed walks satisfy directed edge feasibility, exact cost, exact risk, and both budgets | Assert start and end vertices, existing directed edges, edge count equal to the selected hops, an independently summed cost and risk equal to the table values, and hops at most `K` and risk at most `R` |
| AC-9 | Infeasible, zero-budget, and source-equals-target behavior is correct | Assert `(math.inf, None, None, [])` for infeasible pairs and the unreachable target, a feasible route for `R = 0` with zero-risk edges, the zero hop budget, and `(0, 0, 0, [source])` |
| AC-10 | Strict state improvement and the final cost-hop-risk tie-breaking are deterministic | Assert the first equal-cost predecessor is kept, risk 5 is selected for `K = 4`, `R = 10`, and the fewest-hop and lowest-risk choices on fixtures with equal-cost alternatives |
| AC-11 | Zero-cost edges, zero-risk edges, cycles, and repeated-vertex states are handled correctly | Assert zero-cost and zero-risk edge and cycle fixtures and a repeated-vertex exact state against the enumeration, and a selected route without a repeated vertex |
| AC-12 | Independent bounded walk enumeration validates every DP state and reconstructed route | Compare the complete dense table, including unreachable states, with the enumeration on the baseline and on the fixtures, and verify every reconstructed route and the final selection independently |
| AC-13 | Original inputs and stored baseline states remain unchanged | Compare deep copies before and after every operation |
| AC-14 | The notebook executes independently from a clean kernel | Clean-kernel execution with `jupyter nbconvert --execute`, without imports of earlier notebooks |
| AC-15 | The notebook satisfies the approved instructional scope, cell budget, and documented code budget | Cell counts within the Section 8 targets, three exercises, one visualization, code lines within the budget of Section 8, and no Section 10 items present |

### Final validation results

Every criterion was evaluated against the completed notebook with Restart & Run All equivalents (a clean
namespace and a clean kernel). The evidence names the notebook cell that provides it.

| # | Status | Evidence |
|---|---|---|
| AC-1 | PASS | Cell 8: 26 invalid graph inputs and 12 invalid routing requests raised `ValueError` |
| AC-2 | PASS | Cells 7 and 29: 7 vertices, 12 edges, total weight 63, total risk 19, source, target, budgets, and `G` |
| AC-3 | PASS | Cells 7, 8, and 13: sorted vertices and edges, and identical tables for reordered records |
| AC-4 | PASS | Cell 12: base state, 4 and 6 layers, `R + 1` rows, all vertices, and no shared dictionary |
| AC-5 | PASS | Cells 12 and 13: the chain fixture, exact-risk isolation, and the four stored predecessors |
| AC-6 | PASS | Cell 23: all 462 states equal the enumeration (38 reachable, 424 unreachable, per layer `[1, 2, 5, 9, 11, 10]`) |
| AC-7 | PASS | Cells 17, 19, 23, and 29: the default pair, the 13 pairs, the hop-only pair `(3, 10)`, and all 66 pairs against the enumeration |
| AC-8 | PASS | Cells 17, 19, and 23: endpoints, hop count, directed edges, and independently summed cost and risk |
| AC-9 | PASS | Cells 13 and 17: infeasible pairs, the unreachable target, zero budgets, and `(0, 0, 0, [source])` |
| AC-10 | PASS | Cells 13 and 17: the first equal-cost predecessor, risk 5 for `K = 4`, `R = 10`, and fewest hops before lowest risk |
| AC-11 | PASS | Cells 13, 17, 23, and 29: zero-cost and zero-risk fixtures, the exact state `(4, 8, B)`, and selected routes without repeated vertices |
| AC-12 | PASS | Cells 23 and 24: 15 enumeration runs, 961 exact states, route checks, and selections against the enumeration |
| AC-13 | PASS | Cells 12, 17, 23, and 29: deep-copy snapshots of the records, the graph, and the stored tables |
| AC-14 | PASS | `jupyter nbconvert --execute` from a clean kernel, directly and through `uv run --locked --no-sync`, with no earlier-notebook imports |
| AC-15 | PASS with approved exceptions | 30 cells (15 Markdown, 15 code), three exercises, one heatmap, no Section 10 items. The code budget is 765 lines. The original 550–650 target was not achieved |

AC-15 is documented separately: the code budget exceeds the original plan through approved stage
exceptions, listed under "Final notebook and code budget" in Section 8. The Matplotlib rendering of the
heatmap was inspected as a PNG. The rendering of the notebook in JupyterLab or in the exported HTML was
**not** inspected.

## 12. Development Roadmap

| Stage | Description | Status |
|---|---|---|
| Stage 01 | Business Problem & Scope | Completed |
| Stage 02 | Synthetic Dataset & State Modeling | Completed |
| Stage 03 | Multi-Dimensional Dynamic Programming | Completed |
| Stage 04 | Path Reconstruction & Constraint Sensitivity | Completed |
| Stage 05 | Independent Correctness & Complexity | Completed |
| Stage 06 | Engineering Decision & Final Validation | Completed |

Each stage requires approval before the next begins.

## 13. Expected Learning Outcomes

Participants will be able to:

- Explain why a hop budget and a risk budget need an expanded state instead of one distance per vertex.
- Write and trace the recurrence for `dp[k][r][v]`, including its base case, the previous risk state, and
  strict improvement.
- Explain why the table reads only the previous hop layer and does not carry costs forward or merge risk
  states.
- Reconstruct a route through `(previous vertex, previous risk)` predecessors and verify its edge count,
  cost, and risk.
- Select the best target state across hop layers and risk values with the order cost, hops, risk, and
  represent an infeasible target with `math.inf`, `None`, `None`, and an empty route.
- Explain how each constraint changes feasibility and optimality, using the four reference problems.
- Explain why exact-state walks may repeat vertices and why the selected optimal route need not.
- Verify a dense table with an independent bounded walk enumeration, including the unreachable states.
- State the complexity of each phase, including the `O((K + 1)(R + 1)V)` storage, and explain why it is
  pseudo-polynomial.
- Describe how the state space grows with every added resource dimension, and name sparse
  representation and dominance pruning as ideas beyond this lab.
- Treat the results as synthetic educational values, not real transfer fees or real risk measurements.
