# LAB 04 — Banking Batch Job Dependency Engine

## 1. Overview

| Item | Value |
|---|---|
| Lab | 04 |
| Title | Banking Batch Job Dependency Engine |
| Session | Day 01 — Session 04 |
| Topic | DAG, Topological Sorting & Dynamic Programming on DAG |
| Language | Python 3.12 |
| Format | Jupyter Notebook, instructor-led |
| Notebook | `labs/lab04/lab04_dag_dependency_engine.ipynb` |
| Target Hands-on Duration | ~30 minutes (inside a 90-minute session); not yet validated in a real classroom |
| Data | Fully synthetic |

This lab models End-of-Day batch jobs as a directed job dependency graph. Participants find a valid
execution order with Kahn's Algorithm, reject cyclic dependencies, and use Dynamic Programming on
the DAG to compute earliest start and finish times, the critical path, and the theoretical
minimum completion time (makespan).

The lab is independent of LAB 01, LAB 02, and LAB 03. It is a teaching exercise, not a production
job scheduler or workflow orchestration engine.

## 2. Business Problem

During End-of-Day processing a bank runs several batch jobs. Some jobs are independent, while
others must wait for earlier jobs to finish.

The lab answers the following questions:

- What is a valid execution order for dependent batch jobs?
- Does the dependency network contain a cycle?
- Which jobs can execute concurrently?
- What is the earliest start time of each job?
- What is the earliest finish time of each job?
- What is the critical path of the batch workflow?
- What is the minimum theoretical completion time?
- How does dependency-aware parallel execution differ from sequential execution?

A graph with a circular dependency is not a valid DAG and is rejected for scheduling analysis.

## 3. Learning Objectives

After this lab, participants can:

- Explain Directed Acyclic Graph (DAG) fundamentals and model dependencies as a graph.
- Compute in-degree and out-degree.
- Produce a topological ordering with Kahn's Algorithm.
- Detect cyclic dependencies.
- Identify dependency-aware parallel execution opportunities.
- Apply Dynamic Programming on a DAG with vertex durations (longest path).
- Compute earliest start time, earliest finish time, and the makespan.
- Reconstruct a critical path.
- State time and space complexity.
- Make a workload-based engineering decision.

## 4. Prerequisites

- Python basics: functions, lists, dictionaries, sets, `collections.deque`.
- Graph vocabulary from LAB 02 (directed edge, adjacency list, BFS and queues).
- Dynamic Programming vocabulary from LAB 03 (state, base case, transition).
- Environment: Python 3.12, JupyterLab, NetworkX, and Matplotlib, already defined in `pyproject.toml`.
- No dependency changes are required.

## 5. Synthetic Dataset Contract

| Job ID | Job Name | Duration (minutes) | Dependencies |
|---|---|---:|---|
| JOB-001 | Transaction Extraction | 10 | None |
| JOB-002 | Balance Calculation | 15 | JOB-001 |
| JOB-003 | Transaction Validation | 8 | JOB-001 |
| JOB-004 | Reconciliation | 12 | JOB-002, JOB-003 |
| JOB-005 | Risk Calculation | 9 | JOB-004 |
| JOB-006 | Regulatory Reporting | 6 | JOB-004 |
| JOB-007 | End-of-Day Finalization | 4 | JOB-005, JOB-006 |

Job record fields: `job_id`, `job_name`, `duration_minutes`, `dependencies`.
Representation: `list[dict]`.

Data constraints:

- Job identifiers are unique, case-sensitive, non-empty strings. Names are non-empty strings.
  Whitespace-only identifiers and names are rejected.
- Durations are strictly positive integers. Boolean durations are rejected.
- `dependencies` is a list of job identifiers. An empty list is valid.
- Dependency identifiers must refer to existing jobs.
- Duplicate dependency entries and self-dependencies are rejected.
- Multiple source jobs, multiple sink jobs, disconnected components, isolated jobs, and empty
  datasets are valid.
- Invalid input raises `ValueError`.

**Validation vs. cycle detection.** Structural input validation does not look for cycles. Indirect
cycles (for example `A → B → C → A`) pass structural validation and must be detected and rejected
by topological sorting. These are two distinct responsibilities.

### Scheduling assumptions

- Job durations are known, fixed, and deterministic.
- All source jobs are available at time zero.
- Dependencies follow finish-to-start semantics: a job starts only after all its prerequisites
  finish.
- Jobs are non-preemptive.
- Unlimited parallel execution resources are assumed, with no resource contention and no
  communication delay.
- There is no retry, failure, or recovery time, and there are no additional scheduling constraints.

The earliest completion time is a **theoretical minimum makespan under these assumptions only**.
It is not a guarantee for real banking infrastructure.

### Independent ground truth (approved dataset)

| Job ID | In-Degree | Duration | Earliest Start | Earliest Finish |
|---|---:|---:|---:|---:|
| JOB-001 | 0 | 10 | 0 | 10 |
| JOB-002 | 1 | 15 | 10 | 25 |
| JOB-003 | 1 | 8 | 10 | 18 |
| JOB-004 | 2 | 12 | 25 | 37 |
| JOB-005 | 1 | 9 | 37 | 46 |
| JOB-006 | 1 | 6 | 37 | 43 |
| JOB-007 | 2 | 4 | 46 | 50 |

- Expected topological order (approved policy): JOB-001, JOB-002, JOB-003, JOB-004, JOB-005,
  JOB-006, JOB-007. Other valid orders exist (for example JOB-003 before JOB-002).
- Expected critical path: JOB-001 → JOB-002 → JOB-004 → JOB-005 → JOB-007 (10 + 15 + 12 + 9 + 4 = 50).
  For this dataset it is the only path of length 50.
- Total sequential execution duration: **64 minutes**.
- Theoretical minimum makespan: **50 minutes**.
- Theoretical duration reduction: **14 minutes** (21.875% of the sequential duration).
- Parallel opportunities: JOB-002 and JOB-003 can start at minute 10; JOB-005 and JOB-006 can start
  at minute 37.

These values are computed from synthetic job durations. They are **not** measured execution times,
a speedup benchmark, or a production performance improvement. A job can start as soon as all its
predecessors finish; topological order or topological generations do not imply mandatory
synchronous execution waves.

## 6. Graph Modeling Contract

- Directed graph; each vertex is one batch job.
- Each directed edge is a finish-to-start dependency, directed from the prerequisite job to the
  dependent job.
- Job durations are **vertex weights**, not edge weights.
- Every job is a vertex in the adjacency list, including terminal and isolated jobs.
- Neighbor lists are deterministic and sorted by job identifier.
- Primary representation: `dict[str, list[str]]`. Additional structures: an in-degree mapping and a
  job duration mapping.
- Graph construction and scheduling calculations must not mutate the original dataset.

Expected size for the approved dataset: 7 vertices, 8 directed edges, 1 source (JOB-001), and
1 sink (JOB-007).

## 7. Algorithm Selection

### Function contracts

| Function | Returns |
|---|---|
| `validate_job_inputs(jobs: list[dict]) -> None` | Nothing; raises `ValueError` for structurally invalid input |
| `build_dependency_graph(jobs: list[dict])` | `(graph, in_degree, durations)`: adjacency list, in-degree mapping, duration mapping |
| `topological_sort(graph, in_degree) -> list[str]` | A topological order; raises `ValueError` for a cyclic graph |
| `compute_earliest_schedule(graph, in_degree, durations)` | `(earliest_start, earliest_finish, critical_predecessor, makespan)` |
| `reconstruct_critical_path(critical_predecessor, earliest_finish) -> list[str]` | One critical path in forward execution order |
| `exhaustive_critical_path_reference(jobs: list[dict])` | `(reference_makespan, reference_critical_path, enumerated_path_count)` |

**Preconditions:** the graph, in-degree, and duration mappings come from `build_dependency_graph`
or satisfy the same structural contract (every edge endpoint exists, adjacency lists are sorted,
in-degrees equal the incoming edge counts). The algorithms do not re-validate them on every call.
`compute_earliest_schedule` runs `topological_sort` once on entry, so a cyclic graph raises
`ValueError` before any time is calculated. The exhaustive reference is a correctness oracle for
small datasets only.

### Kahn's Algorithm (topological sorting and cycle detection)

- Compute or copy the in-degree mapping; do not mutate the original graph or in-degree mapping.
- Initialize a `collections.deque` with the zero-in-degree vertices, sorted by job identifier.
- FIFO queue; process outgoing neighbors in sorted order; append newly eligible vertices.
- Each vertex is processed at most once.
- Empty graph produces an empty order.
- If fewer vertices are processed than the graph contains, raise `ValueError` for a cyclic
  dependency graph. The unprocessed vertices may include cycle members **and** vertices blocked by
  a cycle, so they are not a list of cycle members.

**Deterministic ordering policy:** sorted initial zero-in-degree vertices, sorted adjacency lists,
and a FIFO queue. This is deterministic, but it does not guarantee the globally lexicographically
smallest topological order for every graph. A topological order alone is not an execution schedule.

### Dynamic Programming on the DAG

State: `ES(v)` earliest start, `EF(v)` earliest finish, `duration(v)` known.

- Source vertex `v`: `ES(v) = 0`, `EF(v) = duration(v)`.
- Non-source vertex `v`: `ES(v) = max(EF(u))` over all predecessors `u`, and
  `EF(v) = ES(v) + duration(v)`.
- Makespan: the maximum `EF` over all jobs (0 for an empty graph).

A topological order guarantees that predecessor states are computed before the dependent vertex.
The implementation uses iterative forward propagation: every edge passes the prerequisite's
earliest finish to the dependent job's earliest start.

### Critical path reconstruction

The critical path is a dependency path with the maximum total vertex duration. It is not a new
optimization algorithm.

- Keep a critical predecessor for each job. Update it when a predecessor gives a strictly larger
  earliest finish; when finish times are equal, keep the lexicographically smaller predecessor
  identifier.
- Select the terminal job with the maximum earliest finish; ties choose the lexicographically
  smaller identifier.
- Follow predecessor references back and return the path in forward execution order (empty for an
  empty graph).

This tie-breaking only makes the selection deterministic. Several critical paths may exist, and the
policy does not enumerate them. Latest start/finish, total float, and a full Critical Path Method
backward pass are out of scope.

### Independent reference validation strategy

NetworkX serves only as an independent reference, never as a replacement for the custom Kahn and
DAG DP implementations. The reference graph is built directly from the original job records. It
checks DAG validity, topological-order validity (every dependency edge goes forward), cycle
rejection, and the makespan. For the makespan, `exhaustive_critical_path_reference` enumerates the
source-to-sink paths of a small DAG with `nx.all_simple_paths` and sums the vertex durations. It
does not call the custom graph builder, Kahn, DP, or reconstruction functions, and NetworkX's
edge-weighted longest-path functions are not applied to this vertex-weighted problem. Because
several valid topological orders exist, exact equality with an arbitrary NetworkX order is not
required.

Among equal-duration paths the reference prefers the lexicographically smaller **reversed path
tuple**: the comparison starts at the terminal vertex and then compares predecessor identifiers
backward. This matches the custom rules (smaller terminal identifier, then smaller critical
predecessor identifier) and is not the globally lexicographically smallest forward path. A small
fixture with two equal-length critical paths (`A → Z → T` and `B → C → T`) separates the two
orderings.

### Complexity contract

`V` is the number of jobs, `E` the number of dependencies, and `Z` the number of initial
zero-in-degree vertices. Bounds assume expected constant-time dictionary and set operations and
constant-cost identifier comparisons.

| Component | Time | Auxiliary / extra space |
|---|---|---|
| Structural input validation | O(V + E) expected | O(V) |
| Graph construction (before sorting) | O(V + E) expected | O(V + E) graph storage |
| Deterministic sorting (identifiers and adjacency lists) | O(V log V + E log V) | — |
| Kahn's Algorithm (complete function) | O(V + E + Z log Z) | O(V), plus O(V) output |
| DAG DP forward propagation (given a topological order) | O(V + E) | O(V) state storage |
| `compute_earliest_schedule` (includes Kahn once) | O(V + E + Z log Z) | O(V) |
| Critical path reconstruction | O(V) worst case | O(V) output |
| Path-enumeration reference | exponential in the worst case | O(V) current path, plus the reference graph |

The complete custom pipeline (validation, construction with sorting, Kahn, DP, and reconstruction)
is O((V + E) log V) in the worst case for V ≥ 2, with O(V + E) storage; an empty or single-vertex
graph needs constant work. Visualization, the exhaustive reference, and the notebook assertions are
not part of that bound. Path enumeration is used only on small validation fixtures. No empirical
performance benchmark is performed.

## 8. Notebook Structure

| Section | Topic |
|---|---|
| 00 | Learning Objectives & Business Problem |
| 01 | Synthetic Batch Job Dataset |
| 02 | DAG Modeling & In-Degree |
| 03 | Kahn's Topological Sorting |
| 04 | Cycle Detection |
| 05 | Dynamic Programming on DAG |
| 06 | Critical Path & Schedule Visualization |
| 07 | Correctness & Complexity Analysis |
| 08 | Engineering Decision |

Notebook path: `labs/lab04/lab04_dag_dependency_engine.ipynb`.
Target size: 25–35 cells in total, about 15–20 of them executable code cells. The final notebook
has 33 cells (15 Markdown, 18 code) and three short student exercises.

### Running the notebook

From the repository root, with the project environment installed (`uv sync`):

```text
uv run jupyter lab labs/lab04/lab04_dag_dependency_engine.ipynb
```

Run the cells from top to bottom ("Restart & Run All"); later cells reuse earlier variables.
For a headless run:

```text
uv run jupyter nbconvert --to notebook --execute labs/lab04/lab04_dag_dependency_engine.ipynb --output-dir <directory outside the repository>
```

The committed notebook keeps its outputs cleared.

The final notebook must read as a completed classroom deliverable: it must **not** contain
development-stage language.

## 9. Scope Constraints

- ~30-minute guided implementation, led by the instructor (target duration only).
- Participants are not expected to write all code from scratch.
- Small static synthetic dataset (7 jobs), plus tiny fixtures for edge cases.
- Two or three short student exercises.
- Basic assertion-based correctness validation and concise complexity analysis.
- Independent execution from a clean kernel; no dependency on previous LABs.
- No new dependencies, and no new architecture, design patterns, or class hierarchies.

## 10. Out of Scope

- Production batch job execution
- Actual concurrent or asynchronous task execution
- Threading and multiprocessing
- Distributed workflow execution
- Resource-constrained scheduling
- Worker pool optimization
- Priority scheduling
- Real-time scheduling decisions
- Production-scale runtime and memory validation
- Retry and failure recovery mechanisms
- Apache Airflow or other orchestration integrations
- Full Critical Path Method backward pass
- Latest start and latest finish calculations
- Slack and total float calculations
- Enumeration of every critical path
- DFS-based topological sorting implementation
- Strongly connected components
- Dijkstra and Bellman-Ford
- Large-scale synthetic graph generation
- Execution time benchmarks
- Memory profiling
- API and database integration
- New dependencies
- Infrastructure changes

## 11. Acceptance Criteria

| # | Criterion | Validation method |
|---|---|---|
| AC-1 | Structural input validation rejects invalid job records and invalid dependencies | Assert `ValueError` for duplicate IDs, blank IDs or names, non-positive, non-integer, or boolean durations, unknown, duplicate, or self dependencies |
| AC-2 | Graph representation contains all expected vertices and directed edges | Assert 7 vertices, 8 edges, 1 source, 1 sink, and the expected sorted neighbor lists |
| AC-3 | In-degree mapping matches the independent expected values | Compare with the in-degree column of the ground truth table |
| AC-4 | Kahn's Algorithm returns a valid deterministic topological order for the approved dataset | Assert the expected order and that every dependency edge goes forward |
| AC-5 | Cyclic dependency graphs raise `ValueError` | Direct and indirect cycle fixtures |
| AC-6 | Earliest start and earliest finish times match the independent ground truth | Compare with the ES/EF columns of the ground truth table |
| AC-7 | Theoretical makespan equals 50 minutes | Assert 50 |
| AC-8 | Reconstructed critical path matches the expected path and total duration | Assert JOB-001 → JOB-002 → JOB-004 → JOB-005 → JOB-007 and duration 50 |
| AC-9 | Dependency feasibility is preserved for every scheduled job | Assert each job's start ≥ the finish of every prerequisite |
| AC-10 | Multiple sources, multiple sinks, isolated jobs, disconnected components, empty graphs, and equal-duration critical paths are handled correctly | Small hand-computed fixtures |
| AC-11 | Independent NetworkX reference validation confirms DAG validity and optimal makespan | Compare with NetworkX DAG checks and small-DAG path enumeration |
| AC-12 | Original dataset, adjacency list, and in-degree mapping remain unchanged after algorithm execution | Compare deep copies before and after |
| AC-13 | Notebook executes successfully from a clean kernel without running previous LABs | Clean-kernel execution with `jupyter nbconvert --execute` |
| AC-14 | Notebook remains within the approved classroom scope | Cell counts within the Section 8 targets; no Section 10 items present |

## 12. Development Roadmap

| Stage | Description | Status |
|---|---|---|
| Stage 01 | Business Problem & Scope | Completed |
| Stage 02 | Synthetic Dataset & DAG Modeling | Completed |
| Stage 03 | Topological Sorting & Cycle Detection | Completed |
| Stage 04 | DAG Dynamic Programming & Critical Path Visualization | Completed |
| Stage 05 | Correctness Testing & Complexity | Completed |
| Stage 06 | Engineering Decision & Validation | Completed |

Each stage requires approval before the next begins.

## 13. Expected Learning Outcomes

Participants will be able to:

- Model batch job dependencies as a directed acyclic graph.
- Produce and explain a deterministic topological order with Kahn's Algorithm.
- Reject cyclic dependency graphs and explain why unprocessed vertices are not necessarily cycle members.
- Compute earliest start and finish times with Dynamic Programming on a DAG.
- Reconstruct a critical path and read the theoretical makespan.
- Distinguish a topological order from an execution schedule, and dependency-aware parallelism from sequential execution.
- State the complexity of each phase, including the separate cost of sorting.
- Treat the results as theoretical values under stated assumptions, not as measured performance.
