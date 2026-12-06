# LAB 11 — Graph Algorithm Performance Benchmark

## 1. Overview

| Item | Value |
|---|---|
| Lab | 11 |
| Title | Graph Algorithm Performance Benchmark |
| Session | Day 03 — Session 11 |
| Topic | Reproducible Runtime and Memory Benchmarking of BFS, Dijkstra, and Bellman-Ford on Synthetic Directed Graphs |
| Language | Python 3.12 |
| Format | Jupyter Notebook, instructor-led |
| Notebook | `labs/lab11/lab11_graph_algorithm_performance_benchmark.ipynb` |
| Target Hands-on Duration | ~30 minutes, with a 40-minute planning upper limit; an unverified planning target, not yet validated in a real classroom |
| Data | Fully synthetic |

This lab measures how **implementations** of graph algorithms behave on synthetic directed graphs of growing
size and different edge density. Participants generate six deterministic graphs, build the graph
representations, **verify every algorithm against an independent reference**, and only then measure the
execution time and the traced memory allocation of each implementation with a documented protocol.

The lab compares two **pairs of equivalent implementations**, not four competitors:

- **Group A, graph representation:** breadth-first search (BFS) on an adjacency list and on an adjacency
  matrix. Both compute unweighted shortest-hop distances.
- **Group B, shortest path:** Dijkstra's algorithm with a binary heap and Bellman-Ford with early
  termination. Both compute weighted shortest-path distances.

The lab is **independent** of LAB 01 through LAB 10: the notebook imports nothing from earlier notebooks.
Its aim is to teach **experimental design and the interpretation of measurements**, not to name a universally
fastest algorithm.

## 2. Business Problem

A bank's transaction-network platform must process **directed graphs of synthetic accounts** whose vertex
count grows and whose edge density differs from one business area to another. Each vertex is a synthetic
account, and a directed edge `X → Y` means that a relationship from `X` to `Y` was observed. An integer edge
weight stands for an abstract, positive routing cost.

Before a team commits to an implementation, it needs to understand:

- How long the execution of an algorithm takes on a prepared input.
- How much the **graph representation** matters (an adjacency list against an adjacency matrix).
- How much memory the execution allocates, as a separate question from the storage of the input.
- How **sparse** and **dense** graphs change the behavior.
- How the **theoretical** complexity relates to the **empirical** measurements, and why they do not prove
  each other.
- How an optimization can be accepted only when the **result stays correct**.
- How a benchmark must be designed so that another engineer can **reproduce** it.

**The objective is to evaluate implementation behavior, not to identify a universally fastest algorithm.**
A measured difference belongs to one implementation, on one interpreter, on one machine, and on six graphs.
The two groups solve different problems, so the four implementations are **never ranked against each other**.

All graph data is **synthetic**. There is no customer data, no transaction data, and no real account.

### Assumptions

- The graph is a **simple directed graph** with positive integer weights, fixed during a run.
- The measured machine is an ordinary development machine, shared with other processes. The lab does not
  isolate the hardware and does not change any operating-system setting.
- The measured results are **descriptive** values of one run. They are not predictions.

This is a **benchmark design exercise**, not a production performance specification.

## 3. Learning Objectives

After this lab, participants can:

- Define two fair comparison groups, and explain why algorithms that solve different problems are not ranked
  together.
- Generate a deterministic synthetic graph with an exact vertex and edge count from a local random generator
  and a documented seed policy.
- Build an adjacency list, an adjacency matrix, and a weighted edge list from the same raw graph, and explain
  their storage costs.
- Implement BFS with `collections.deque`, Dijkstra with `heapq` and stale-entry skipping, and Bellman-Ford with
  early termination.
- Verify an algorithm against an independent reference and hand-checked fixtures **before** measuring it.
- Measure the execution time with `time.perf_counter_ns()` using warm-up runs, repeated runs, and an
  order policy, and report the minimum, the median, and the maximum.
- Measure the peak traced allocation with `tracemalloc` in a **separate** phase, and explain what it does and
  does not measure.
- State the time and space complexity of each implementation, and separate the algorithm from the input
  storage, the benchmark infrastructure, and the reference validation.
- Explain why three graph sizes and one graph per size and density cannot establish a complexity class.
- Read a measured result without turning it into a ranking or a speedup promise.

## 4. Prerequisites

- Python basics: functions, lists, dictionaries, tuples, and sorting.
- Breadth-first search and hop distances from LAB 02.
- Dijkstra's algorithm and Bellman-Ford from LAB 06 (the weights of this lab are strictly positive).
- Environment: Python 3.12, JupyterLab, Matplotlib, and NetworkX, already defined in `pyproject.toml`.
- Standard library modules: `collections`, `copy`, `gc`, `heapq`, `importlib.metadata`, `itertools`, `math`,
  `platform`, `random`, `statistics`, `sys`, `time`, and `tracemalloc`.
- No dependency changes are required.

NetworkX is used **only** for the independent correctness reference. It is **never** a benchmark competitor,
and the custom algorithms use no graph library. The notebook does not import any earlier notebook.

## 5. Synthetic Dataset Contract

### Graph scenarios

The six approved scenarios, with the vertex IDs `0` to `V − 1` and the source vertex `0`:

| Vertices `V` | Density | Directed edges `E` | Formula | Possible edges `V(V − 1)` | `E / V(V − 1)` |
|---:|---|---:|---|---:|---:|
| 64 | Sparse | 256 | `E = 4V` | 4,032 | 0.0635 |
| 64 | Dense | 1,008 | `E = ⌊V(V − 1) / 4⌋` | 4,032 | 0.2500 |
| 128 | Sparse | 512 | `E = 4V` | 16,256 | 0.0315 |
| 128 | Dense | 4,064 | `E = ⌊V(V − 1) / 4⌋` | 16,256 | 0.2500 |
| 256 | Sparse | 1,024 | `E = 4V` | 65,280 | 0.0157 |
| 256 | Dense | 16,320 | `E = ⌊V(V − 1) / 4⌋` | 65,280 | 0.2500 |

For `V = 64`, `128`, and `256`, the product `V(V − 1)` is divisible by 4, so the floor is exact and the dense
graphs have exactly one quarter of all possible directed edges. The two density names are labels of this
lab. They do not describe all sparse and dense graphs.

### Graph model

- A **simple directed graph**: no duplicate directed edge, and no self-loop. Opposite edges (`X → Y` and
  `Y → X`) are valid and independent.
- Vertex IDs are the integers `0` to `V − 1`, and the source vertex is `0`.
- Every edge has a **strictly positive integer weight** from 1 to 20. Strictly positive weights let Dijkstra
  and Bellman-Ford solve the same valid problem. The two BFS implementations ignore the weights.
- **Source reachability backbone.** Every graph contains the directed path `0 → 1 → 2 → ... → V − 1`, so
  every vertex is reachable from the source `0`. The backbone guarantees source reachability, **not** strong
  connectivity.
- Additional distinct directed edges are sampled until the exact edge count `E` is reached.

### Deterministic generation policy

The generator (`generate_benchmark_graph`, Section 01 of the notebook) follows this contract:

| Item | Contract |
|---|---|
| Random generator | A **local** `random.Random(seed)` instance, never the global generator |
| Base seed | `42` |
| Per-scenario seed | `seed = BASE_SEED × 1,000,000 + V × 10 + density_code`, with `density_code = 0` for sparse and `1` for dense |
| Seeds of the six scenarios | `42000640`, `42000641`, `42001280`, `42001281`, `42002560`, `42002561` |
| Hashing | Python `hash()` is **not** used to derive any seed, because the hash of a string changes between processes |
| Topology | Start with the backbone. Build the list of all other candidate pairs `(u, v)` with `u ≠ v` in ascending lexicographic order, and draw the `E − (V − 1)` additional edges with `rng.sample` |
| Canonical order | Sort the complete edge set as `(source, destination)` pairs |
| Weights | Draw one weight per edge, in the canonical order, with `rng.randint(1, 20)` from the same generator |

Because the candidate list and the final order are sorted, the result does not depend on the iteration order
of a set. The stream of `random.sample` and `random.randint` is documented for the same Python version, so
the notebook records the Python version, and the reproducibility claim is limited to Python 3.12.

### Dataset feasibility

| Vertices | Density | Backbone edges `V − 1` | Additional edges | Candidate pool `V(V − 1) − (V − 1)` |
|---:|---|---:|---:|---:|
| 64 | Sparse | 63 | 193 | 3,969 |
| 64 | Dense | 63 | 945 | 3,969 |
| 128 | Sparse | 127 | 385 | 16,129 |
| 128 | Dense | 127 | 3,937 | 16,129 |
| 256 | Sparse | 255 | 769 | 65,025 |
| 256 | Dense | 255 | 16,065 | 65,025 |

In every scenario the number of additional edges is non-negative and smaller than the candidate pool, so the
exact edge counts are feasible. The notebook generator and its validation re-check these properties for all
six graphs: the exact edge counts, no duplicate edge, no self-loop, weights from 1 to 20, every vertex
reachable from the source, and an identical graph when it is generated again.

The six graphs, with one deterministic graph per size and density, are **six samples of a generator**. They do
not represent all possible sparse and dense graph distributions.

### Input validation contract

The generator is internal infrastructure. It validates its parameters (a vertex count from the three approved
sizes and one of the two density labels) and raises `ValueError`. The representation builders trust the raw
graph contract and do not validate their input. The four algorithm functions do **not** validate their inputs
inside a timed call.

## 6. Graph Modeling Contract

Every scenario starts from **one raw graph**: the vertex count `V` and the canonical weighted edge list
`list[tuple[int, int, int]]` of `(source, destination, weight)`. All representations of one scenario are
built from this same raw graph.

| Representation | Type | Used by | Storage |
|---|---|---|---|
| Weighted adjacency list | `list[list[tuple[int, int]]]`, one list of `(destination, weight)` per source, in canonical order | BFS (adjacency list, weights ignored), Dijkstra | O(V + E) |
| Adjacency matrix | `list[list[bool]]`, entry `[u][v]` is `True` exactly when the edge `u → v` exists; it holds connectivity and no weights | BFS (adjacency matrix) | O(V²) |
| Weighted edge list | The canonical `list[tuple[int, int, int]]` | Bellman-Ford | O(E) |

**Distance vector.** Every algorithm returns a `list` of length `V` indexed by the vertex ID. The BFS entries
are hop counts, the Dijkstra and Bellman-Ford entries are total weights, and `math.inf` marks an unreachable
vertex. The six benchmark graphs are fully reachable from the source, but the correctness fixtures include
unreachable vertices.

Requirements:

- All representations of a scenario describe **the same directed connectivity** and, where they store
  weights, the same weights.
- The representations are constructed **before** timing starts. Their construction time and the temporary
  allocations of the graph generation are **excluded** from the algorithm measurements. This limits every
  conclusion of the lab to **algorithm execution with prepared inputs**. A team that must also build the
  representation pays that cost, and this lab does not measure it.
- The storage of the representations is **accounted theoretically**: O(V + E) for the adjacency list,
  O(V²) for the adjacency matrix, and O(E) for the edge list. The memory measurements do **not** include
  these preconstructed structures, so they say nothing about the full memory consumption of the adjacency
  matrix.
- No algorithm modifies the raw graph or any representation, and the notebook verifies this with snapshots.
- The notebook does not import any earlier notebook.

## 7. Algorithm Selection

### Two groups of equivalent problems

| Group | Problem | Implementations | Input |
|---|---|---|---|
| A, graph representation | Unweighted **shortest-hop** distances from the source `0` | BFS on the weighted adjacency list (weights ignored), BFS on the adjacency matrix | The same directed connectivity |
| B, shortest path | **Weighted** shortest-path distances from the source `0` | Dijkstra with a binary heap, Bellman-Ford with early termination | The same positive integer weights |

- Each group compares implementations of **one** problem. A hop distance is not a weighted distance, so the
  BFS results are never compared with the Dijkstra or Bellman-Ford results, and the four implementations are
  not ranked as one list.
- No other benchmark algorithm (for example Kosaraju, Held-Karp, or Floyd-Warshall) is part of this lab.

### Algorithm contracts

The notebook implements four compact functions (Section 03).

**BFS on the adjacency list.**

- Use `collections.deque`, and never `list.pop(0)`.
- Mark a vertex when it is **discovered**, before it enters the queue.
- Ignore the edge weights.
- Return the complete hop-distance vector.

**BFS on the adjacency matrix.**

- Use `collections.deque`, and mark a vertex when it is discovered.
- For every vertex taken from the queue, **scan its complete matrix row**.
- Return the same hop-distance vector.

**Dijkstra with a binary heap.**

- Use `heapq` as a binary min-heap of `(distance, vertex)` entries.
- Push an entry only after a **strict improvement**, and **skip stale entries**: an entry whose distance is
  larger than the current best distance of its vertex.
- Return the complete weighted distance vector.
- The weights are positive, so the algorithm is correct.

**Bellman-Ford with early termination.**

- Iterate over the **weighted directed edge list**.
- Run at most `V − 1` relaxation passes.
- Stop **early** after a pass in which no distance changed.
- Return the complete weighted distance vector.
- The weights are positive, so no negative-cycle detection is needed.

**Common rules.**

- Use `math.inf` for unreachable vertices.
- An algorithm **never modifies** its input representations.
- A timed call performs **no input validation and no representation construction**.

### Independent correctness strategy

NetworkX is the independent reference, in the notebook before any measurement.

- Build the reference `DiGraph` **directly from the raw vertex IDs and weighted edges**, not from the custom
  adjacency list, matrix, or edge list. Add all vertices first.
- BFS reference: `networkx.single_source_shortest_path_length`.
- Weighted reference: `networkx.single_source_dijkstra_path_length`, with the edge weights.
- Normalize the reference into the same distance vector: every vertex of `0` to `V − 1` appears, and an
  unreachable vertex receives `math.inf`.
- Compare the **complete distance vectors** for all four implementations on all six scenarios.
- **Distance equality is the correctness criterion.** The notebook does not require identical predecessor
  trees when several paths are equally short.
- Do **not** benchmark an implementation that failed its verification, and do not use the runtime of NetworkX
  as a competitor.

**Hand-verified fixtures** are compact and cover:

- A single vertex.
- Unreachable vertices.
- A directed cycle.
- Several equally short paths.
- A **stale Dijkstra heap entry**: a vertex is pushed with a long distance and later improved, so the old
  entry is popped and skipped.
- **Bellman-Ford early termination**: the distances converge before `V − 1` passes. The notebook asserts the
  distances of this fixture. The early stop itself was verified in an earlier stage by an external check that
  does not instrument the timed function. The notebook does not assert or store a pass count, and the
  timed functions carry no counter or other instrumentation.

### Runtime measurement protocol

The runtime phase measures the execution time with `time.perf_counter_ns()`.

| Item | Contract |
|---|---|
| Timer | `time.perf_counter_ns()`, with the **actual elapsed nanoseconds** captured as integers |
| Warm-up | **2** warm-up rounds per scenario. Warm-up calls use the runtime measurement helper, but their elapsed times are **discarded** and excluded from every reported statistic |
| Measured runs | **7** timed executions per scenario and implementation |
| Statistics | The **minimum**, the **median**, and the **maximum** of the seven samples, their range and relative range, and the median of the odd rounds over the median of the even rounds. Nanoseconds are converted to milliseconds only for presentation |
| Order policy | Scenarios in a fixed order: ascending `V`, sparse before dense. Within a scenario, a round with an even zero-based index runs `BFS list, BFS matrix, Dijkstra, Bellman-Ford`, and a round with an odd index runs `BFS matrix, BFS list, Bellman-Ford, Dijkstra`. The two warm-up rounds use both orders, and the seven measured rounds use the even order four times and the odd order three times |
| Garbage collection | Left in its default state; the notebook does not disable it |
| Environment | The notebook records the Python implementation and version, the platform, the machine, the processor description when the platform reports one, the garbage-collection status, the timer description, and the tracing status. It reports the installed versions of NetworkX and Matplotlib with the results |

**The timed region contains the algorithm call and the normal construction of its result, and nothing else.**
The timer starts immediately before the call and stops immediately after it returns. The unpacking of the
prepared argument tuple (`algorithm(*args)`) is part of the region and has the same form for all four
functions. No timer overhead is subtracted. The following are **outside** the timed region: the graph
generation, the representation construction, the argument preparation, the independent reference, the
correctness comparison (it runs after the timer stops), the sample storage and the invocation counters,
printing, plotting, memory profiling, and the aggregation of results. Warm-up calls run through the same
helper, and their elapsed times are discarded.

The alternating order reduces a **systematic order bias**, but it does not remove it: with seven rounds, four
rounds run in the even order and three in the odd order. The protocol does not remove every timing bias.

**Sources of timing noise.** Other processes on the machine, a changing processor clock, the state of the
processor caches, the garbage collector, interpreter overhead, and the resolution of the timer all change a
measurement. The lab does not modify any operating-system setting and does not claim hardware isolation. It
reports the measured values and does not predict a ranking.

### Memory measurement protocol

The memory phase measures the **peak traced allocation** with `tracemalloc`, and it is **separate** from the
runtime phase.

| Item | Contract |
|---|---|
| Module | `tracemalloc` |
| Profiling runs | **3** separate runs per scenario and implementation, without warm-up |
| Order | The alternating order policy of the runtime phase: an even, an odd, and an even round |
| Separation | Runtime samples are **never** collected while tracing is enabled, because tracing slows the execution |
| Start | Tracing starts **after** the input representations exist |
| Baseline | The traced size at the start of the run; the peak is measured **relative to this baseline** |
| Result lifetime | The returned result stays alive until the peak value has been read |
| Stop | Tracing is stopped reliably after every run, also after an error, and the notebook checks that it is not tracing |
| Statistic | The **median** of the three peak values |

What the measurement means:

- It counts **Python allocations** that `tracemalloc` observes during one call: the auxiliary structures of
  the algorithm (the queue, the heap, and temporary objects) and the **returned result**.
- It does **not** count the **preconstructed graph storage**, and it is **not process-level RAM**.
- Because the input is excluded, the result must **not** be used to infer the memory consumption of an
  adjacency matrix, an adjacency list, or an edge list.

### Expected benchmark workload

| Quantity | Calculation | Count |
|---|---|---:|
| Graph scenarios | 3 sizes × 2 densities | 6 |
| Algorithm implementations | 2 groups × 2 implementations | 4 |
| Scenario-implementation combinations | 6 × 4 | 24 |
| Warm-up invocations | 24 × 2 | 48 |
| Measured runtime invocations | 24 × 7 | 168 |
| Memory profiling invocations | 24 × 3 | 72 |
| **Total benchmark invocations** | 48 + 168 + 72 | **288** |

The independent correctness executions and the fixture executions are **not** part of these counts. The
notebook records the actual invocation counts while it runs, and it compares them with this plan. No
measured result is part of this README.

### Stable validation counts

The notebook asserts these structural counts. They are the same in every complete execution.

| Quantity | Count |
|---|---:|
| Graph scenarios, algorithm fixtures | 6, 6 |
| Verified distance vectors, compared distance entries | 24, 3,584 (4 × 896 vertices) |
| Reference distance vectors | 12 |
| Benchmark combinations | 24 |
| Warm-up, runtime, and memory invocations, and their total | 48, 168, 72, and 288 |
| Runtime samples, memory samples | 168 (7 per combination), 72 (3 per combination) |
| Statistical summary records, median memory values | 24, 24 |
| Comparison records, within-group ratios | 6, 12 |
| Scaling ratios | 16 |
| Figures, panels | 1, 4 |


### Complexity contract

Notation: `V` is the number of vertices, `E` the number of directed edges, and `P` the number of relaxation
passes that Bellman-Ford executes. The graph is a simple directed graph, so `E ≤ V(V − 1)`.

| Implementation | Time | Auxiliary space | Input storage (prepared before timing) |
|---|---|---|---|
| BFS, adjacency list | O(V + E) | O(V): the distance vector and the queue | O(V + E) |
| BFS, adjacency matrix | O(V + R V), where R is the number of reachable vertices: one complete row scan of V entries for each reachable vertex, so O(V²) when all vertices are reachable, as in the six benchmark graphs | O(V) | O(V²) |
| Dijkstra, binary heap | O((V + E) log V) | O(V) for the distances, plus a heap of at most E + 1 entries | O(V + E) |
| Bellman-Ford, early termination | O(V + P E) with P ≤ V − 1: O(V) initialization plus O(P E) loop work. The worst case is O(V + V E), usually written O(V E) | O(V) | O(E) |

Notes:

- **BFS on the adjacency matrix.** Its scan cost does not depend on `E`, because it reads every entry of the
  row of every discovered vertex. On a dense graph with `E` near `V²/4`, the list and the matrix variant have
  the same order, `O(V²)`, and differ only by a constant factor and by memory access patterns.
- **Dijkstra.** An entry is pushed only after a strict improvement, so the heap receives at most `E + 1`
  pushes, and **stale entries** stay in the heap until they are popped. Every push and pop costs
  `O(log(E + 1))`, which is `O(log V)` because `E < V²`. The edge relaxations cost `O(E)`. The weights are
  positive, so every vertex is processed once, by its non-stale entry. The **actual heap storage** can reach
  `E + 1` entries, which is more than `V` entries.
- **Bellman-Ford.** The early termination stops after the first pass without a change, so `P` can be much
  smaller than `V − 1`. The worst case stays `O(V E)`. The number of passes depends on the graph and on the
  order of the edge list, so the notebook does not assume a pass count.
- **The size of the result** is `O(V)` for every implementation.
- **Separate costs.** The complexity of the algorithm execution is separate from the storage of the input
  representations, the auxiliary space, the returned result, the benchmark infrastructure, and the reference
  validation. The graph generation needs `O(V²)` time and space for the candidate list, `O(E log E)` for the
  sorting, and `O(E)` for the weights. The generation, the NetworkX reference, and the benchmark
  infrastructure are not part of the algorithm bounds.
- **What the measurements can and cannot show.** Three graph sizes and one deterministic graph for every
  combination of size and density **cannot establish an asymptotic complexity** empirically. The measured
  timings are not a proof of a Big-O bound, and the notebook prescribes no expected speedup ratio. The
  theoretical formulas explain **why** a difference may exist, and the measurements show what happened on
  one machine.

### Retained objects and measured allocations

The notebook keeps several collections alive at the same time. Four quantities must be kept apart: the
**theoretical storage complexity** (for example `O(V²)` for a matrix), **approximate Python deep-size
estimates** of the retained objects, the **incremental peak traced allocations** of `tracemalloc` during one
call, and the **total process RAM**. They are different quantities, and none of them equals another:

- **Retained scenario representations:** the raw edges, the adjacency list, and the matrix of the six
  scenarios (`scenarios`). The matrices contain V² Boolean references each. In the measured synthetic
  scenarios, adjacency matrices dominate representation storage in sparse graphs, whereas weighted adjacency
  lists and edge lists are larger in dense graphs. These observations depend on graph density and the concrete
  Python object representations.
- **Mutation-protection snapshots:** `original_scenarios` (a deep copy of the scenarios), `baseline_results`,
  `fixtures_snapshot`, `raw_before`, and `runtime_snapshot`. The mutation-protection snapshot introduces
  additional retained storage. Separately calculated deep-size estimates for the original and copied
  collections are similar, but shared object references may cause overlapping counts. Therefore, these
  estimates cannot be added directly to determine the combined retained memory footprint.
- **Algorithm auxiliary structures:** the queue, the heap (up to `E + 1` entries), and the loop variables.
  They exist only during one call.
- **Returned distance vectors:** `O(V)` for each call, alive until the result has been compared.
- **Raw measurement collections:** `runtime_samples_ns`, `memory_samples_bytes`, and `benchmark_counts`.
- **Result-analysis collections:** `benchmark_summary`, `comparison_results`, and `scaling_ratios`.
- **Visualization objects:** the Matplotlib figure and its axes.

A `tracemalloc` sample counts only the allocations made **during** one call, relative to the traced size
before it. It contains the auxiliary structures and the returned vector, but none of the collections above.
It is neither a deep-size estimate of retained objects nor the memory of the whole process.


## 8. Notebook Structure

| Section | Topic | Cells |
|---|---|---|
| 00 | Learning Objectives & Business Problem | 0 |
| 01 | Synthetic Benchmark Dataset | 1 to 3 |
| 02 | Graph Representation Modeling | 4 to 8 |
| 03 | Algorithm Implementations & Independent Correctness | 9 to 14 |
| 04 | Runtime Benchmark Methodology | 15 to 17 |
| 05 | Memory Profiling | 18 to 20 |
| 06 | Benchmark Results & Visualization | 21 to 24 |
| 07 | Complexity & Performance Interpretation | 25 |
| 08 | Engineering Decision | 26 to 29 |

Cell numbers are zero-based and match the cell IDs.

Notebook path: `labs/lab11/lab11_graph_algorithm_performance_benchmark.ipynb`.

The notebook has 30 cells: 15 Markdown cells and 15 code cells (the planned maximum was 35). It contains
three short Markdown-only student exercises and **one static figure with four coordinated panels**:

| Panel | Content |
|---|---|
| A | BFS, adjacency list against adjacency matrix, sparse graphs |
| B | BFS, adjacency list against adjacency matrix, dense graphs |
| C | Dijkstra against Bellman-Ford, sparse graphs |
| D | Dijkstra against Bellman-Ford, dense graphs |

In every panel the horizontal axis shows the vertex counts 64, 128, and 256 as **equally spaced categories**,
and the vertical axis is the **median measured execution time** in milliseconds, linear and starting at zero.
Every panel shows two series with their own color (from a palette designed for color-vision deficiency),
marker, and line style, and a legend. The minimum-to-maximum error bars are **observed sample ranges, not
confidence intervals**. The panels of one comparison (A and B, C and D) share one vertical scale, so a panel
with small values, such as the sparse weighted-shortest-path panel, can show little detail when the other
panel of its group is much larger. The four panels count as one visualization, and the figure shows
**measured** data of the current execution only. The memory results appear in one compact table, and the
notebook contains no other figure. The results are discussed only after the experiments have run. The
notebook reads as a completed classroom deliverable and contains no development-stage language.

**Code budget.** Lines are physical source lines, and comments and blank lines are counted. The numbers below
are **measured** counts of the final notebook.

| Stage | Content | New cells | Original plan | Approved limit | Actual |
|---|---|---:|---:|---:|---:|
| 02 | Sections 00 to 02: dataset, generator, representations | 9 | 165 | 165 | 160 |
| 03 | Section 03: algorithms, reference, fixtures | 6 | 145 | 145 | 145 |
| 04 | Sections 04 and 05: runtime and memory execution | 6 | 155 | 155 | 136 |
| 05 | Sections 06 and 07: results, figure, interpretation | 5 | 125 | 147 | 147 |
| 06 | Section 08: engineering decision and final checkpoint | 4 | 35 | 35 | 33 |
| **Total** | | **30** | **625** | | **621** |

- The final notebook has **621** physical code lines, which is **4 fewer** than the original projection of
  625. Stage 02 saved 5 lines, Stage 04 saved 19 lines, and Stage 06 saved 2 lines. Stage 05 used an approved
  exception of **22 additional lines** from the unallocated capacity.
- The original code target of 550–650 lines **was achieved**. The general planning upper limit is 750 lines,
  so **129 lines** of capacity remain unallocated.
- **Approximate category distribution.** The two algorithm cells (cells 10 and 12, with their imports) hold
  69 lines, and the independent reference (the import and `build_reference_distances` in cell 13) holds about
  18 lines, so the core and the oracle hold about **87** lines (planned: 85). The remaining **534** lines are
  benchmark infrastructure and supporting code. These category numbers are approximate, because they split a
  cell by line ranges. The totals of the stages and of the notebook are exact.
- Code cells above 60 lines: cell 7 (66 lines, representation checks and fixtures), cell 13 (76 lines,
  reference, verification, and fixtures), cell 16 (66 lines, benchmark configuration and helpers), and cell 22
  (65 lines, summary statistics and tables). **No code cell exceeds 80 lines.**
- Each stage prepared its code outside the repository and counted it before the notebook was modified. The
  generator, the reference verification, the repeated benchmark execution, and the visualization are
  prepared classroom demonstrations. Readability took priority over the line limit, and the validation was not
  weakened to save lines.

**Guided coding focus.** The classroom time goes to the **experimental design**: the comparison groups, the
measurement boundary, the warm-up and repetition protocol, the separate memory phase, and the interpretation
of the numbers. The participants do not rewrite every algorithm live.

**Exercises.** The three short Markdown-only exercises have no answers in the notebook. They ask the
participants to
(1) compute the hop distances and the weighted shortest-path distances of a small positively weighted graph in
which the fewest-hop route differs from the minimum-weight route, explain why BFS and Dijkstra can differ,
and name the implementation pairs that can be compared fairly (Section 03);
(2) find the methodological problems of a proposed benchmark that builds the matrix inside the timed region,
runs once, enables `tracemalloc` during timing, asserts inside the timer, and compares hop distances with
weighted distances, and propose a corrected measurement boundary (Section 04); and
(3) interpret one actual scenario of the current execution: the faster implementation within a valid group,
the median runtime ratio, the variability, the memory results, why the results prove no universal
superiority, and which memory costs are excluded (Section 07).

### Running the notebook

Run the notebook from the repository root with the **locked** project environment, which is the environment
that `pyproject.toml` and `uv.lock` define (for example installed with `uv sync --locked`). The commands do not
change either file:

```text
uv lock --check
uv run --locked --no-sync jupyter nbconvert --to notebook --execute labs/lab11/lab11_graph_algorithm_performance_benchmark.ipynb --output lab11_verified.ipynb --output-dir <a temporary directory outside the repository>
```

For interactive use, open the notebook with
`uv run --locked jupyter lab labs/lab11/lab11_graph_algorithm_performance_benchmark.ipynb`.

Run the cells from top to bottom ("Restart & Run All"). The benchmark is designed for a clean execution, not
for an arbitrary order of cells. The committed notebook keeps its outputs cleared, and executed copies belong
outside the repository. The measured values depend on the machine and on the moment of the run, so every
execution gives new samples, tables, and a new figure. The README lists no expected timing or memory output.
The checks of the notebook assert correctness, the protocol, and the counts, not specific timings.

## 9. Scope Constraints

- ~30-minute guided implementation, led by the instructor, with a 40-minute planning upper limit (target
  durations only; not verified).
- Participants are not expected to write all code from scratch.
- Six small synthetic graphs (64 to 256 vertices), plus tiny fixtures for correctness.
- Two benchmark groups, each with two equivalent implementations.
- Three short Markdown-only student exercises and one static figure with four coordinated panels.
- Assertion-based correctness validation before every measurement, and concise complexity analysis.
- Independent execution from a clean kernel; no dependency on previous LABs.
- No new dependencies, and no new architecture, design patterns, or class hierarchies.
- Measurements on a single machine, with prepared inputs, and without a statistical significance claim.

### Methodological limitations

- The benchmark uses six deterministic graphs: three sizes, one graph for each size and density, and one
  execution environment.
- Each combination has seven runtime samples and three memory samples. The runtime samples split into four
  even-round and three odd-round samples.
- Warm-up and the alternating order reduce a timing bias without removing it. Timing noise, interpreter
  overhead, and the timer resolution remain.
- The canonical edge order affects the number of Bellman-Ford passes, which the benchmark does not collect.
- The prepared input storage, the graph generation, the representation construction, and the reference
  validation are excluded from the measurements. `tracemalloc` counts Python allocations during one call and
  not the total process memory.
- Reproducible input data do not give identical measured performance.
- There is no production-scale load test, no distributed or GPU execution, and no service-level or capacity
  conclusion.
- The classroom duration of 30 minutes (40 minutes at most) is a planning target and has **not** been
  verified.

## 10. Out of Scope

- Real banking data
- Production service-level guarantees
- Distributed graph processing
- GPU benchmarking
- Multiprocessing benchmarks
- External performance libraries
- Additional benchmark algorithms
- Hyperparameter tuning
- Statistical significance claims
- Production load testing
- Operating-system optimization
- Comparing non-equivalent algorithm objectives
- Mutation testing or fault injection
- Additional dependencies

## 11. Acceptance Criteria

Finite structural values and the distance vectors are compared exactly. **No acceptance criterion defines a
performance superiority, a runtime threshold, or an expected speedup ratio.** The criteria below are
unchanged. Their review against the final notebook follows the table.

| # | Criterion | Validation method |
|---|---|---|
| AC-1 | The synthetic graph generation is deterministic | Generate every scenario twice from the documented seed policy (`42000640` to `42002561`) and assert identical canonical edge lists with identical weights; assert that the generator uses a local `random.Random` instance and no `hash()` |
| AC-2 | The vertex and edge counts are exact | Assert the six pairs `(64, 256)`, `(64, 1008)`, `(128, 512)`, `(128, 4064)`, `(256, 1024)`, `(256, 16320)`, the formulas `4V` and `⌊V(V − 1) / 4⌋`, and that the edge list has no duplicate pair |
| AC-3 | The graph representations are equivalent | For every scenario, derive the edge set and the weights from the adjacency list, the matrix (edge set only), and the edge list, and assert equality with the raw graph and with each other |
| AC-4 | The source reachability and the graph contract are preserved | Assert vertex IDs `0` to `V − 1`, no self-loop, no duplicate edge, weights that are integers from 1 to 20, the backbone edges `i → i + 1`, and that every vertex is reachable from the source `0` |
| AC-5 | BFS on the adjacency list returns the correct hop distances | Compare the complete distance vector with the independent reference on all six scenarios and on the fixtures |
| AC-6 | BFS on the adjacency matrix returns the correct hop distances | Compare the complete distance vector with the independent reference on all six scenarios and on the fixtures, and assert equality with the adjacency-list result |
| AC-7 | Dijkstra returns the correct weighted distances | Compare the complete distance vector with the independent reference on all six scenarios and on the fixtures, including the stale-entry fixture |
| AC-8 | Bellman-Ford returns the correct weighted distances | Compare the complete distance vector with the independent reference on all six scenarios and on the fixtures, including the early-termination fixture, and assert equality with the Dijkstra result |
| AC-9 | The independent reference agrees, and the focused fixtures pass | Assert agreement with NetworkX built from the raw inputs, with `math.inf` for unreachable vertices, and assert the hand-verified fixtures: a single vertex, unreachable vertices, a directed cycle, several equally short paths, a stale Dijkstra entry, and Bellman-Ford early termination |
| AC-10 | The runtime protocol is followed, and the actual invocation counts are recorded | Assert 2 warm-up and 7 measured invocations for each of the 24 combinations, so 48 and 168 in total; assert that every sample is an integer number of nanoseconds, that the order policy is applied, and that the timed region holds only the algorithm call; report the minimum, the median, and the maximum |
| AC-11 | The memory profiling is separate, and the actual invocation counts are recorded | Assert 3 profiling runs for each of the 24 combinations, so 72 in total; assert that no runtime sample was collected while tracing was enabled, that tracing starts after the representations exist, that the result stays alive until the peak is read, and that tracing is stopped after every run |
| AC-12 | The inputs and the stored representations are not mutated | Compare deep copies of the raw graph and of every representation, taken before and after the algorithm calls, outside the timed region |
| AC-13 | The actual benchmark statistics, the visualization, and a defensible interpretation exist | Assert the minimum, the median, and the maximum for all 24 combinations, the compact memory table, one four-panel figure (verified as a PNG), and an interpretation that cites only measured values, claims no complexity proof, ranks no non-equivalent algorithms, and states the limits of the measurement |
| AC-14 | The notebook executes independently from a clean kernel | Clean-kernel execution with `jupyter nbconvert --execute`, without imports of earlier notebooks |
| AC-15 | The notebook satisfies the approved instructional scope, cell count, and code budget | Cell counts within the Section 8 targets, three exercises, one four-panel figure, code lines within the approved budget of Section 8, and no Section 10 items present |

### Acceptance review

The review of the final notebook against the criteria above. Cell numbers are zero-based.

| # | Status | Evidence |
|---|---|---|
| AC-1 | PASS | Cells 2, 3, and 7: the seed formula and the six seeds are asserted, every graph is generated again and compared, and the global random state is unchanged. The absence of a `hash()` call follows from a scan of the source syntax tree |
| AC-2 | PASS | Cells 2, 7, and 29: the six vertex and edge counts, the formulas, and the absence of duplicate pairs |
| AC-3 | PASS | Cells 5 and 7: the edges rebuilt from the adjacency list and the pairs read from the matrix equal the raw graph, for the six scenarios and the fixtures |
| AC-4 | PASS | Cells 7 and 13: vertex IDs, no self-loop, no duplicate edge, integer weights from 1 to 20, the backbone, and a finite distance for every vertex |
| AC-5 | PASS | Cells 10 and 13: the complete hop vectors equal the NetworkX reference on six scenarios and six fixtures |
| AC-6 | PASS | Cells 10 and 13: the same checks, and equality with the adjacency-list result |
| AC-7 | PASS | Cells 12 and 13: the complete weighted vectors equal the reference, including the stale-entry fixture |
| AC-8 | PASS | Cells 12 and 13: the same checks, including the early-termination fixture, and equality with the Dijkstra result |
| AC-9 | PASS | Cell 13: a reference built from the raw inputs with `math.inf` for unreachable vertices, and six hand-written fixtures. The Bellman-Ford early stop was verified outside the notebook in an earlier stage |
| AC-10 | PASS | Cells 16, 17, 22, and 29: 48 and 168 counted invocations, and minimum, median, and maximum. The samples are integer nanoseconds by construction (`perf_counter_ns` differences), without an assertion on their type. The order policy and the boundary of the timed region were verified by an external same-kernel test and by a syntax-tree check of the source, and the notebook does not assert them |
| AC-11 | PASS | Cells 16, 19, and 29: 72 counted invocations, tracing asserted inactive before every timed call and after the phase, and runtime samples unchanged during the memory phase. The start after the arguments exist, the live result, and the `try`/`finally` stop follow from the source |
| AC-12 | PASS | Cells 7, 13, 17, 19, 24, and 29: deep-copy snapshots compared after the algorithm calls |
| AC-13 | PASS | Cells 22 to 25: 24 summaries, the memory table, one four-panel figure (verified as a PNG outside the notebook), and an interpretation that cites no fixed value and states the limits |
| AC-14 | PASS | A clean-kernel `jupyter nbconvert --execute` under `uv run --locked --no-sync` after `uv lock --check`, and one same-kernel execution with an external verification cell. The notebook imports only standard-library modules, NetworkX, and Matplotlib |
| AC-15 | PASS with approved exception | 30 cells (15 Markdown, 15 code), three exercises, one four-panel figure, and no Section 10 item. The 621 code lines respect the stage budgets, including the approved Stage 05 exception of 147 instead of 125 lines, and lie inside the original 550–650 target |

**Not verified:** the palette validator (Node.js is not available), the rendering in JupyterLab and in HTML
(including the formulas), full accessibility compliance, and the classroom duration.


## 12. Development Roadmap

| Stage | Description | Status |
|---|---|---|
| Stage 01 | Business Problem & Scope | Completed |
| Stage 02 | Synthetic Dataset & Graph Representations | Completed |
| Stage 03 | Algorithm Implementations & Independent Correctness | Completed |
| Stage 04 | Runtime & Memory Benchmark Execution | Completed |
| Stage 05 | Results, Visualization & Complexity Interpretation | Completed |
| Stage 06 | Engineering Decision & Final Validation | Completed |

Each stage was approved before the next began. The Stage 05 code budget exception (147 instead of 125 lines)
was approved explicitly.

## 13. Expected Learning Outcomes

Participants will be able to:

- Generate a deterministic synthetic benchmark dataset from a local random generator and a documented seed
  policy, and explain why `hash()` is not used for seeds.
- Compare sparse and dense graph structures with their actual edge counts.
- Construct an adjacency list, an adjacency matrix, and an edge list from one raw graph, and state their
  storage complexity.
- Implement BFS, Dijkstra with a binary heap and stale-entry skipping, and Bellman-Ford with early
  termination, and explain what each returns.
- Validate complete distance vectors against an independent reference, and establish correctness before any
  measurement.
- Define fair comparison groups: two pairs of equivalent implementations, not a ranking of four algorithms.
- Design controlled measurement boundaries, and explain why generation, construction, validation, printing,
  and plotting stay outside the timed region.
- Collect repeated runtime samples with warm-up rounds and an alternating order, and explain the sources of
  timing noise.
- Profile incremental peak traced allocations in a separate phase, and explain why they are not process memory
  and not the storage of the input.
- Interpret the minimum, the median, the maximum, and the relative range, and calculate within-group runtime
  ratios and observed scaling ratios.
- Distinguish theoretical complexity, including the stale heap entries of Dijkstra and the number of passes of
  Bellman-Ford, from measured performance, and explain why three sizes and one graph per combination cannot
  prove a complexity class.
- Make evidence-based engineering decisions without turning one experiment into a ranking or a speedup
  promise.
