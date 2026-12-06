# LAB 06 — Payment Routing Optimization

## 1. Overview

| Item | Value |
|---|---|
| Lab | 06 |
| Title | Payment Routing Optimization |
| Session | Day 02 — Session 06 |
| Topic | Single-Source Shortest Paths: Dijkstra, Bellman-Ford, and Negative Cycles |
| Language | Python 3.12 |
| Format | Jupyter Notebook, instructor-led |
| Notebook | `labs/lab06/lab06_payment_routing_optimization.ipynb` |
| Target Hands-on Duration | ~30 minutes (inside a 90-minute session); an unverified planning target, not yet validated in a real classroom |
| Data | Fully synthetic |

This lab finds minimum-total-cost routes through a small interbank payment network modeled as a
weighted directed graph. Participants implement Dijkstra's Algorithm and Bellman-Ford, reconstruct
routes from predecessor mappings, and learn when negative edge weights and negative cycles change
which algorithm can be used.

The lab is independent of LAB 01 through LAB 05. It is a mathematical shortest path exercise, not a
production payment routing engine.

## 2. Business Problem

An originating bank must send a payment to a beneficiary bank through a network of correspondent
banks, payment hubs, clearing banks, and settlement providers. Every directed hop has a synthetic
integer routing cost. The objective is to find a **minimum-total-cost route** from the originating
bank to the beneficiary bank.

The lab answers the following questions:

- What is the minimum-cost payment route?
- Is the minimum-hop route always the minimum-cost route?
- How do edge cost changes affect the selected route?
- Which shortest path algorithm supports negative edge weights?
- How should unreachable destinations be represented?
- Why do reachable negative cycles invalidate a finite shortest-walk solution?

### Cost model

Net routing cost = normalized base cost − synthetic incentive.

All weights are **synthetic integer cost scores**. They do not represent real transfer fees or
currency amounts. A negative weight means that the synthetic incentive exceeds the normalized base
cost of that hop.

### Assumptions

- Edge costs are additive.
- Edge costs are independent of the selected path.
- Edge costs are fixed during each algorithm execution.
- There are no capacity, maximum-hop, or liquidity constraints.
- No payment is executed.

This is a **mathematical shortest path problem**, not a production payment routing engine.

## 3. Learning Objectives

After this lab, participants can:

- Model a payment network as a weighted directed graph with adjacency and edge-list representations.
- Separate structural input validation from algorithm-specific weight validation.
- Explain edge relaxation, distance and predecessor state, and strict improvement.
- Implement heap-based Dijkstra with lazy deletion and explain why it requires non-negative weights.
- Implement iterative Bellman-Ford with early termination and a final negative-cycle detection pass.
- Distinguish minimum hop count from minimum weighted path cost.
- Represent unreachable vertices consistently with `math.inf`.
- Reconstruct and verify a route from a predecessor mapping.
- Explain why a reachable negative cycle makes finite shortest distances undefined.
- State the time and space complexity of each phase.
- Make a workload-based engineering decision between the two algorithms.

## 4. Prerequisites

- Python basics: functions, lists, dictionaries, sets, tuples.
- Graph vocabulary from LAB 02 (vertex, directed edge, adjacency list, reachability, and
  breadth-first minimum hop count).
- Directed graph, cycle, and DAG vocabulary from LAB 04.
- Dynamic Programming and state-transition vocabulary from LAB 03 through LAB 05 (state, base case,
  transition, processing order).
- Environment: Python 3.12, JupyterLab, NetworkX, and Matplotlib, already defined in `pyproject.toml`.
- No dependency changes are required.

LAB 02 and LAB 04 deliberately left Dijkstra, Bellman-Ford, and weighted shortest paths for this lab.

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

Record representations:

- `nodes: list[dict]` with the required fields `node_id` and `node_name`.
- `edges: list[dict]` with the required fields `source`, `destination`, and `weight`.

All records are synthetic.

### Expected main graph

| Property | Value |
|---|---|
| Vertices | 7 |
| Directed edges | 12 |
| Source | `A` |
| Target | `F` |
| Reachable vertices from `A` | 6 (`A`, `B`, `C`, `D`, `E`, `F`) |
| Unreachable vertex from `A` | `G` |

**The graph is not a DAG.** It contains the directed cycles `C → D → C` (cost 6 + 9 = 15) and
`B → D → C → B` (cost 2 + 6 + 3 = 11). `C` and `D` also have edges in opposite directions, which is
allowed. Consequently, no topological order exists, and the DAG dynamic programming of LAB 04 does
not apply.

**`G` is unreachable from `A` despite its outgoing edge `G → F`.** Reachability follows edge
directions from the source. No edge enters `G`, so no route starting at `A` can arrive there. An
outgoing edge makes `F` reachable *from* `G`, not `G` reachable *from* `A`.

### Input validation contract

Structural validation (`validate_graph_inputs`):

| Input | Rule |
|---|---|
| Node records | Must be a list; an empty node dataset is rejected |
| Each node record | Must be a dictionary with the required fields `node_id` and `node_name` |
| IDs and names | Non-empty strings; whitespace-only values are rejected |
| Node IDs | Unique and case-sensitive; never silently normalized |
| Edge records | Must be a list; an empty edge list is valid |
| Each edge record | Must be a dictionary with the required fields `source`, `destination`, and `weight` |
| Endpoints | Non-empty strings that reference existing nodes |
| Weights | Integers; boolean and floating-point weights are rejected |
| Weight sign | Positive, zero, and negative weights are all structurally valid |
| Duplicate directed edges | Rejected (a repeated `(source, destination)` pair) |
| Self-loops | Rejected, so every cycle contains at least two vertices |
| Opposite-direction edges | Allowed |
| Unknown additional fields | May be ignored |

Invalid inputs raise `ValueError`, and original datasets remain unchanged.

**Structural validation is separate from algorithm-specific weight validation.** A negative weight is
not a structural input error: it is a valid edge. Only Dijkstra rejects it, under its own
non-negative weight contract. Bellman-Ford accepts it and rejects only a reachable negative cycle.

### Independent ground truth (baseline dataset)

Derived independently of the implementations, by exhaustive enumeration of all simple routes
from `A` to `F` and by a separate scratchpad Bellman-Ford calculation.

| Node | Distance | Predecessor |
|---|---:|---|
| A | 0 | None |
| B | 5 | C |
| C | 2 | A |
| D | 7 | B |
| E | 8 | D |
| F | 10 | E |
| G | Infinity | None |

The unique minimum-cost route from `A` to `F` is `A → C → B → D → E → F`, with cost
2 + 3 + 2 + 1 + 2 = 10 and 5 hops. The nine other simple `A → F` routes cost between 13 and 31.

**Minimum hop count versus minimum weighted cost.** The route `A → C → F` has only 2 hops (the
minimum), but it costs 2 + 15 = 17. Counting hops, as breadth-first search does, ignores weights.
The cheapest route uses 5 hops.

### Routing cost sensitivity scenarios

Every scenario starts from a deep copy of the baseline edge dataset and changes only the weight of
`C → D`. Each scenario is a full recomputation, not dynamic shortest path maintenance.

| Scenario | `C → D` weight | Edge validity | Dijkstra | Bellman-Ford |
|---|---:|---|---|---|
| A: Baseline | 9 | All weights non-negative | Calculates distances | Calculates distances; both agree |
| B: Negative edge, no negative cycle | −4 | One negative edge | Rejects the graph | Calculates valid distances |
| C: Reachable negative cycle | −7 | One negative edge | Rejects the negative edge | Rejects the reachable negative cycle |

**Scenario B** (cycle `C → D → C` costs −4 + 6 = 2, which is not negative):

| Node | A | B | C | D | E | F | G |
|---|---:|---:|---:|---:|---:|---:|---|
| Distance | 0 | 5 | 2 | −2 | −1 | 1 | Infinity |

The expected route is `A → C → D → E → F` with cost 2 − 4 + 1 + 2 = 1 and 4 hops. The other cycle,
`B → D → C → B`, does not use the changed edge and still costs 11, so the graph has no negative cycle.

**Scenario C** (cycle `C → D → C` costs −7 + 6 = −1, which is negative): the direct walk
`A → C → D → E → F` costs 2 − 7 + 1 + 2 = −2, and each additional lap around the cycle lowers the
cost of a walk to `F` by 1 (−3, −4, −5, ...), so no finite minimum-walk result exists. The cycle
reaches `B`, `C`, `D`, `E`, and `F`; it cannot reach `A` or `G`. The custom Dijkstra rejects the
negative weight, the custom Bellman-Ford raises `ValueError`, and NetworkX Bellman-Ford raises
`NetworkXUnbounded`. The API returns no partial result.

Original datasets and graph mappings must remain unchanged by every scenario.

## 6. Graph Modeling Contract

A simple weighted directed graph: no self-loops, no duplicate directed edges, and no parallel edges.

| Representation | Type | Purpose |
|---|---|---|
| Adjacency mapping | `dict[str, list[tuple[str, int]]]` | Dijkstra; each tuple is `(destination, weight)` |
| Canonical edge list | `list[tuple[str, str, int]]` | Bellman-Ford; each tuple is `(source, destination, weight)` |

Requirements:

- The adjacency mapping includes **every** vertex, including isolated vertices and vertices without
  outgoing edges.
- Directed edge semantics are preserved.
- Mapping keys are sorted lexicographically, and adjacency entries are sorted by destination.
- Canonical edge records are sorted by source, then destination.
- The original node and edge records are not mutated.

**Why adjacency lists suit Dijkstra:** after a vertex is removed from the heap, the algorithm needs
only the outgoing edges of that vertex. An adjacency list gives them directly, so each edge is read
once in total.

**Why an edge list suits Bellman-Ford:** every pass relaxes *all* edges regardless of vertex order.
A flat, ordered list of edges is the natural structure for that, and it makes the processing order
explicit.

## 7. Algorithm Selection

### Shortest path state contract

Both algorithms calculate single-source shortest distances for **every** vertex.

| State | Type |
|---|---|
| `distances` | `dict[str, int \| float]` |
| `predecessors` | `dict[str, str \| None]` |

Function contracts:

| Function | Signature | Returns |
|---|---|---|
| Structural validation | `validate_graph_inputs(nodes, edges)` | `None`; raises `ValueError` |
| Graph construction | `build_weighted_graph(nodes, edges)` | `(graph, canonical_edges)` |
| Dijkstra | `dijkstra(graph, source)` | `(distances, predecessors)` |
| Bellman-Ford | `bellman_ford(graph, canonical_edges, source)` | `(distances, predecessors)` |
| Path reconstruction | `reconstruct_path(source, target, distances, predecessors)` | `list[str]` |
| Route cost | `calculate_path_cost(graph, path)` | `int \| None` |
| Reference graph | `build_reference_graph(nodes, edges)` | `nx.DiGraph` |

Initialization: the source distance is 0, all other distances are `math.inf`, and all predecessors
are `None`. Finite distances remain exact integers.

**Relaxation.** If `distance[u]` is finite and `distance[u] + weight(u, v) < distance[v]`, update
`distance[v]` and set `predecessor[v] = u`. Use **strict improvement only**: an equal-distance
candidate never replaces a predecessor.

Determinism comes from deterministic graph ordering and algorithm-specific processing rules. When
several equal-cost shortest paths exist, the two algorithms **may** select different predecessors;
only the shortest distances must be identical. An unknown or non-string source identifier raises
`ValueError`; the type is checked before the lookup.

### Dijkstra's Algorithm

Selected: iterative Dijkstra with a `heapq` min-heap.

- Heap entries are `(distance, node_id)`, so equal distances are ordered by identifier.
- Before processing, reject **any** negative edge in the supplied graph, even one in a component that
  is unreachable from the source.
- Zero-weight edges are supported.
- Outgoing adjacency entries are processed in their sorted order, with strict relaxation.
- Duplicate heap entries are allowed. A popped entry whose distance is larger than the current
  distance of its vertex is stale and is skipped.
- The input graph mappings are preserved.
- The search does **not** stop when the target is first discovered: it calculates distances for all
  reachable vertices, and unreachable distances remain `math.inf`.

**Why non-negative weights are required.** Dijkstra finalizes a vertex when it is removed from the
heap, because no remaining path can be cheaper if every edge adds a non-negative amount. A negative
edge breaks that argument: a path through a later vertex could still reduce the distance of a vertex
that was already finalized. The contract rejects negative edges up front, even if a particular
dataset happens to give correct results.

### Bellman-Ford Algorithm

Selected: iterative Bellman-Ford over the canonical edge list.

- Initialize all distances and predecessors.
- Perform at most V − 1 full passes, processing edges in the canonical order.
- Skip an edge whose source distance is infinite.
- Apply strict relaxation.
- Terminate early when a complete pass produces no change. This pass already proves that no edge can
  be relaxed, so the final detection pass is not needed after an early exit.
- Otherwise, perform a final detection pass: if any edge can still be relaxed, a negative cycle is
  reachable from the source.
- A negative cycle reachable from the selected source raises `ValueError`. No partial result is
  returned.
- A negative cycle in a component that is **not** reachable from the source is **not** rejected,
  because edges whose source distance is infinite are skipped.
- The input graph mappings are preserved.
- **Representation consistency precondition.** `graph` supplies the vertex set and `canonical_edges`
  supplies the edges. Both must come from the same `build_weighted_graph` call. The function does
  not revalidate that they are consistent, so independently modified representations can disagree.

The API conservatively rejects the **entire** single-source result if any reachable negative cycle
exists. A reachable negative cycle does not necessarily affect every target (in Scenario C it
affects `B` through `F` but not `A`). Per-target negative-cycle propagation is outside this lab.

### Path reconstruction

Reconstruct a route from the predecessor mapping of the selected algorithm.

- Source equals target returns `[source]`. An unreachable target returns `[]`.
- An unknown or non-string source or target raises `ValueError`.
- Follow predecessor references backward from the target, then reverse the collected route once.
- Reject a malformed predecessor chain (a missing, unknown, or unreachable predecessor, or a cycle)
  with `ValueError` instead of looping indefinitely. These defensive checks do not prove that the
  route is optimal.
- Route cost is a separate function. `calculate_path_cost` verifies that consecutive route vertices
  form existing directed edges (`ValueError` otherwise) and returns the exact integer sum of the
  weights. An empty route has cost `None`, and a single-vertex route has cost 0. The caller compares
  the cost with the computed finite distance.
- Input mappings are preserved.

Do not enumerate all shortest paths. Different equally optimal routes may be valid.

### Edge case strategy

Compact deterministic fixtures cover:

- Single vertex, empty edge list, and isolated vertex.
- Unreachable target, and source equals target.
- Zero-weight edges and a zero-weight cycle.
- Equal-cost shortest paths.
- Stale heap entries.
- Negative edge without a negative cycle, and a reachable negative cycle.
- An **unreachable negative cycle**: Bellman-Ford accepts it, while Dijkstra rejects it under its
  global non-negative weight contract.
- Invalid source and target identifiers.
- Input mutation protection.

### Independent reference validation strategy

The existing NetworkX dependency validates the results.

- Build a separate `nx.DiGraph` directly from the raw records, including all vertices. Do not reuse
  the custom graph builder.
- On non-negative graphs, compare Dijkstra distances with
  `nx.single_source_dijkstra_path_length`.
- Compare Bellman-Ford distances with `nx.single_source_bellman_ford_path_length`.
- Normalize vertices that NetworkX omits as unreachable to `math.inf`.
- Verify custom reconstructed routes by edge feasibility and total cost. Identical route selection
  is **not** required for equal-cost alternatives.
- A reachable negative cycle is confirmed independently, because NetworkX raises
  `NetworkXUnbounded` for it. An unreachable negative cycle does not stop NetworkX, so it confirms
  that such a cycle does not invalidate the Bellman-Ford result. `nx.negative_edge_cycle` is global,
  so it is not used for reachability decisions.
- Reference functions must not call the custom shortest path algorithms.
- NetworkX silently overwrites a repeated edge, so the reference builder rejects a repeated directed
  edge explicitly.
- The reference Dijkstra runs only on graphs whose weights are all non-negative. NetworkX does not
  implement the global negative-weight rejection contract, which is verified against the custom
  algorithm.

Both graph builders call `validate_graph_inputs`, so the reference does not independently verify
that shared structural validator. The notebook states which components are shared.

### Complexity contract

Notation: V is the number of vertices and E the number of directed edges. The bounds assume expected
constant-time hashing, constant-cost identifier comparison, and constant-cost integer arithmetic.

| Component | Time | Space |
|---|---|---|
| Graph construction (before sorting) | Expected O(V + E) | O(V + E) |
| Vertex sorting | O(V log V) | — |
| Adjacency list sorting | O(Σ d(v) log d(v)) | — |
| Canonical edge sorting | O(E log E) | — |
| Dijkstra (complete) | O((V + E) log V) for simple graphs, V ≥ 2 | O(V) state, O(E + 1) worst-case heap, O(V + E) total |
| Bellman-Ford (relaxation) | O(VE) worst case | O(V) additional state |
| Bellman-Ford (complete) | O(V + E + VE) | O(V) additional state, excluding input |
| Path reconstruction | O(V) worst case | O(V) output and defensive validation |

Notes:

- Dijkstra performs at most E + 1 heap insertions, because the source is inserted once and each
  successful relaxation inserts one entry. The lazy heap can therefore hold more than V entries; do
  not assume V. The complete bound includes initialization and the O(V + E) non-negative edge
  validation.
- Bellman-Ford performs at most V − 1 relaxation passes plus one detection pass, so O(VE) in the
  worst case. Early termination helps many inputs but does not improve the worst-case bound.
- With adjacency sorting, d(v) ≤ V − 1 in a simple graph, so the sum is O(E log V). For E ≥ 1, sorting
  E edges costs O(E log E) = O(E log V) when V ≥ 2.
- Path reconstruction follows at most V − 1 predecessors. `calculate_path_cost` scans adjacency
  lists, so its bound is O(V + E) for a simple route. This bound does not extend to arbitrary walks
  with repeated vertices.
- The O(V) additional state of Bellman-Ford is the returned distance and predecessor mappings. It
  needs O(1) working space beyond them.
- Arbitrary-precision integers do not have a constant cost for very large values. The fixture with
  weights near 10^400 checks correctness only.
- The empty-edge and single-vertex cases need only O(V) initialization, or constant work when V = 1;
  the logarithmic bounds are stated for V ≥ 2.
- The reference validation and the notebook assertions are not part of the algorithm bounds. No
  empirical performance or memory benchmark is performed.

## 8. Notebook Structure

| Section | Topic |
|---|---|
| 00 | Learning Objectives & Business Problem |
| 01 | Synthetic Payment Network Dataset |
| 02 | Weighted Directed Graph Modeling |
| 03 | Dijkstra's Algorithm |
| 04 | Bellman-Ford Algorithm & Negative Cycles |
| 05 | Path Reconstruction & Routing Visualization |
| 06 | Routing Cost Sensitivity Analysis |
| 07 | Correctness & Complexity Analysis |
| 08 | Engineering Decision |

Notebook path: `labs/lab06/lab06_payment_routing_optimization.ipynb`.
Target size: 25–35 cells in total, 15–20 of them executable code cells, three short student
exercises, and one static routing graph visualization. The completed notebook has 34 cells (17
Markdown and 17 code cells), three student exercises, and one static routing visualization. It must
read as a completed classroom deliverable and must **not** contain development-stage language.

Section 08 ends with a final checkpoint cell that summarizes the main results. It does not replace
**Restart & Run All**.

### Running the notebook

Run the notebook from the repository root with the project environment installed (`uv sync`):

```text
uv run jupyter lab labs/lab06/lab06_payment_routing_optimization.ipynb
```

Run the cells from top to bottom ("Restart & Run All"); later cells reuse earlier variables. For a
headless run:

```text
uv run jupyter nbconvert --to notebook --execute labs/lab06/lab06_payment_routing_optimization.ipynb --output-dir <directory outside the repository>
```

The committed notebook keeps its outputs cleared.

## 9. Scope Constraints

- ~30-minute guided implementation, led by the instructor (target duration only; not verified).
- Participants are not expected to write all code from scratch.
- Small static synthetic dataset (7 nodes, 12 edges), plus tiny fixtures for edge cases.
- Three short student exercises and one static visualization.
- Basic assertion-based correctness validation and concise complexity analysis.
- Independent execution from a clean kernel; no dependency on previous LABs.
- No new dependencies, and no new architecture, design patterns, or class hierarchies.
- Constrained routing is reserved for LAB 07, and multi-constraint routing for LAB 08.

## 10. Out of Scope

- Real customer or bank transaction data
- Actual payment execution
- Real payment fees and currency conversion
- Regulatory payment routing requirements
- Liquidity management
- Capacity-constrained routing
- Maximum-hop-constrained routing
- Multi-objective optimization
- Multi-constraint optimization
- Minimum-cost flow
- Maximum flow
- K-shortest paths
- All-pairs shortest paths
- Floyd-Warshall
- Johnson's Algorithm
- A* search
- Dynamic shortest path updates
- Per-target negative-cycle impact propagation
- Enumerating all shortest routes
- Multigraph and parallel-edge modeling
- Production-scale performance or memory validation
- API or database integration
- New dependencies

## 11. Acceptance Criteria

Finite integer distances are compared exactly. Unreachable distances use `math.inf` consistently.

| # | Criterion | Validation method |
|---|---|---|
| AC-1 | Invalid node and edge records raise `ValueError` | Assert `ValueError` for non-list input, non-dictionary records, missing fields, duplicate, blank, or whitespace-only IDs and names, unknown endpoints, boolean or floating-point weights, duplicate directed edges, self-loops, and an empty node dataset |
| AC-2 | The weighted directed graph matches the independent structural ground truth | Assert 7 vertices, 12 directed edges, the source `A`, 6 reachable vertices, and the unreachable vertex `G` |
| AC-3 | Deterministic adjacency and edge representations preserve all vertices | Assert sorted keys, sorted adjacency entries, sorted canonical edges, and that isolated and sink vertices appear in the mapping |
| AC-4 | Dijkstra computes the expected baseline shortest distances | Exact comparison with the baseline ground truth table |
| AC-5 | Bellman-Ford computes the expected baseline shortest distances | Exact comparison with the baseline ground truth table |
| AC-6 | Both algorithms agree on applicable non-negative graphs | Compare distances on the baseline and on small non-negative fixtures |
| AC-7 | Path reconstruction returns feasible minimum-cost routes | Assert `A → C → B → D → E → F`, edge existence, and that the route weight equals the distance |
| AC-8 | Unreachable destinations and source-equals-target cases are handled correctly | Assert `[]` for `G` and `[source]` for the source; assert `math.inf` for unreachable distances |
| AC-9 | Dijkstra rejects negative edge weights | Assert `ValueError` for Scenarios B and C, and for a negative edge in an unreachable component |
| AC-10 | Bellman-Ford correctly handles negative edges without negative cycles | Compare Scenario B with its ground truth distances and the route `A → C → D → E → F` |
| AC-11 | Reachable negative cycles are rejected and unreachable negative cycles are handled according to the algorithm contracts | Assert `ValueError` from Bellman-Ford for Scenario C; assert that Bellman-Ford accepts an unreachable negative cycle while Dijkstra rejects it |
| AC-12 | Independent NetworkX validation confirms shortest distances and route feasibility | Compare with NetworkX single-source results from a separately built `nx.DiGraph`; verify route edges and cost |
| AC-13 | Original datasets and graph mappings remain unchanged | Compare deep copies before and after every operation |
| AC-14 | The notebook executes successfully from a clean kernel independently of previous LABs | Clean-kernel execution with `jupyter nbconvert --execute` |
| AC-15 | The notebook remains within the approved classroom scope | Cell counts within the Section 8 targets; no Section 10 items present |

## 12. Development Roadmap

| Stage | Description | Status |
|---|---|---|
| Stage 01 | Business Problem & Scope | Completed |
| Stage 02 | Synthetic Dataset & Weighted Graph Modeling | Completed |
| Stage 03 | Dijkstra's Algorithm | Completed |
| Stage 04 | Bellman-Ford, Path Reconstruction & Routing Sensitivity | Completed |
| Stage 05 | Correctness Testing & Complexity | Completed |
| Stage 06 | Engineering Decision & Validation | Completed |

Each stage requires approval before the next begins.

## 13. Expected Learning Outcomes

Participants will be able to:

- Model a payment network as a weighted directed graph and validate it.
- Explain why the cheapest route is not necessarily the route with the fewest hops.
- Implement and trace edge relaxation with distance and predecessor state.
- Implement Dijkstra with a min-heap and stale entry skipping, and explain why it needs non-negative
  weights.
- Implement Bellman-Ford with early termination and negative-cycle detection.
- Represent unreachable destinations with `math.inf` and an empty route.
- Reconstruct and verify a route from predecessors.
- Explain why a reachable negative cycle leaves no finite shortest-walk answer.
- Predict and verify how an edge cost change affects distances and routes.
- State the complexity of each phase, including the separate cost of sorting.
- Treat the results as synthetic educational values, not real transfer fees.
