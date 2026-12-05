# LAB 02 — Suspicious Account Network Analysis

## 1. Overview

| Item | Value |
|---|---|
| Lab | 02 |
| Title | Suspicious Account Network Analysis |
| Session | Day 01 — Session 02 |
| Topic | Graph Traversal Algorithms |
| Language | Python 3.12 |
| Format | Jupyter Notebook, instructor-led |
| Notebook | `labs/lab02/lab02_graph_traversal.ipynb` |
| Target Hands-on Duration | ~30 minutes (inside a 90-minute session); not yet validated in a real classroom |
| Data | Fully synthetic; no real customer data |

This lab introduces Breadth-First Search (BFS) and Depth-First Search (DFS) on a directed
transaction graph. Participants trace the accounts connected to a flagged account and compare
how the two traversal strategies behave.

The lab is independent of LAB 01. It reuses LAB 01's modeling conventions but does not require
running or importing the LAB 01 notebook.

## 2. Business Problem

A bank's Anti-Money Laundering (AML) team has flagged account `ACC-001` as suspicious. The team
must identify other accounts connected to it through transaction flows.

The lab answers the following questions:

- Which accounts received funds directly from the flagged account?
- Which accounts are indirectly reachable?
- Which accounts are reachable within two transaction hops?
- What is the minimum hop count to each reachable account?
- How can cyclic transactions be handled safely?
- How do BFS and DFS differ in their exploration strategies?

**Interpretation caveat:** Graph connectivity alone is not evidence of fraud or money laundering.
Traversal results are *investigation candidates* for analyst review, not findings.

## 3. Learning Objectives

After this lab, participants can:

- Implement Breadth-First Search (BFS) with a queue.
- Implement iterative Depth-First Search (DFS) with a stack.
- Manage a visited set explicitly to prevent repeated work.
- Compute directed reachability from a starting vertex.
- Handle cycles safely.
- Compute minimum hop distance with BFS on an unweighted graph.
- Apply a hop limit with depth-limited BFS.
- State the time and space complexity of both traversals.
- Choose between BFS and DFS for a given question.

Key principles:

- BFS explores level by level, so on an unweighted graph it yields the **minimum hop distance**.
- DFS follows one path as deep as possible before backtracking. It does **not** guarantee
  minimum hop distance.

## 4. Prerequisites

- Python basics: functions, lists, dictionaries, sets.
- Basic graph vocabulary (vertex, directed edge, adjacency list), as covered in LAB 01.
- Environment: Python 3.12, JupyterLab, NetworkX, Matplotlib (already in `pyproject.toml`).
- No dependency changes are required.

## 5. Graph Modeling Contract

| Rule | Decision |
|---|---|
| Vertices | Bank accounts, each with a unique identifier |
| Edges | Directed; source-to-destination transfer direction |
| Repeated transactions | Repeated transfers between the same ordered pair produce one edge |
| Amounts | May be kept as metadata; never affect traversal order or hop distance |
| Cycles | Allowed |
| Reciprocal edges | Allowed (`A → B` and `B → A` are distinct edges) |
| Self-loops | Excluded |
| Isolated / disconnected vertices | Must be supported |
| Traversal | Follows outgoing edges only |
| Start vertex | Hop distance 0 |
| Data | Synthetic only; not linked to real customers |

## 6. Technical Approach

| Decision | Choice |
|---|---|
| Python | 3.12 |
| Medium | Jupyter Notebook |
| Representation | Dictionary-based adjacency list |
| BFS | `collections.deque` as the queue |
| DFS | Iterative, using a Python list as the stack |
| Visited tracking | Explicit visited set |
| Ordering | Deterministic (stable neighbor ordering) |
| Visualization | NetworkX and Matplotlib |
| Validation | Basic `assert` statements |
| Execution | Runs independently from a clean kernel |
| Dependencies | None added |

NetworkX is used only for visualization and optional reference validation. It does not replace
the custom BFS and DFS implementations.

## 7. Algorithm Selection

| Question | Preferred algorithm | Reason |
|---|---|---|
| Minimum hops to each account | BFS | Level-order exploration gives minimum hops on an unweighted graph |
| Accounts within *k* hops | Depth-limited BFS | Stops expanding at the hop limit |
| Is an account reachable at all? | BFS or DFS | Both discover the same reachable set |
| Explore one transaction chain deeply | DFS | Follows a path to its end before backtracking |

Complexity on the adjacency list (V and E may refer to the reachable subgraph):

| Algorithm | Time | Auxiliary space |
|---|---|---|
| BFS | O(V + E) | O(V) |
| Iterative DFS (visited-on-pop) | O(V + E) | O(V + E) worst case, because duplicate pending stack entries are possible |
| Depth-limited BFS | O(V_k + E_scan) | O(V_k) |

These are theoretical statements; no timing or memory benchmark is part of this lab.

## 8. Notebook Structure

| Section | Topic |
|---|---|
| 00 | Learning Objectives & Business Problem |
| 01 | Synthetic Dataset |
| 02 | Graph Modeling |
| 03 | BFS Implementation |
| 04 | DFS Implementation |
| 05 | Hop-Based Account Analysis & Visualization |
| 06 | Correctness & Cycle Handling |
| 07 | Complexity & Algorithm Comparison |
| 08 | Engineering Decision |

Target size: 25–35 cells in total, about 15–20 of them executable code cells. The final notebook
has 33 cells (16 Markdown, 17 code) and three short student exercises.

### Running the notebook

From the repository root, with the project environment installed (`uv sync`):

```text
uv run jupyter lab labs/lab02/lab02_graph_traversal.ipynb
```

Run the cells from top to bottom ("Restart & Run All"); later cells reuse earlier variables.
For a headless run:

```text
uv run jupyter nbconvert --to notebook --execute labs/lab02/lab02_graph_traversal.ipynb --output-dir <directory outside the repository>
```

The committed notebook keeps its outputs cleared.

## 9. Scope Constraints

- 30-minute guided implementation, led by the instructor.
- Participants are not expected to write all code from scratch.
- Small synthetic dataset, hand-readable (including at least one cycle and one disconnected
  or isolated account).
- Two or three short student exercises.
- Basic correctness validation with assertions.
- Concise complexity analysis, with no benchmarking.
- No new architecture, design patterns, class hierarchies, or abstractions beyond plain
  functions.

## 10. Out of Scope

- Comprehensive performance benchmark infrastructure
- Memory profiling
- Hypothesis evaluation framework
- Large-scale synthetic data generators
- Recursive DFS implementation
- Dijkstra and Bellman-Ford
- Weighted shortest path algorithms
- Strongly connected components
- Production AML scoring systems
- Machine learning models
- Database integration
- API development
- New framework abstractions
- Changes to Docker infrastructure

## 11. Acceptance Criteria

| # | Criterion | Verification |
|---|---|---|
| AC-1 | BFS returns correct minimum hop distances | Assert against hand-computed distances on the synthetic graph |
| AC-2 | DFS discovers all reachable vertices | Assert against the expected reachable set |
| AC-3 | BFS and DFS return equivalent reachable vertex sets | Assert set equality |
| AC-4 | Cyclic graphs terminate safely | Run on a graph with a cycle; the traversal completes with no repeated vertices |
| AC-5 | Disconnected vertices are not reported as reachable | Assert the isolated and disconnected accounts are absent from results |
| AC-6 | Depth-limited BFS respects the maximum hop count | Assert every returned distance ≤ limit; limit 0 returns only the start; limit 1 returns direct recipients; invalid `max_hops` raises `ValueError` |
| AC-7 | Unknown starting accounts are handled explicitly | Documented behavior (raising `KeyError`) with an assertion |
| AC-8 | Traversal behavior is deterministic | Repeated runs return identical visit order |
| AC-9 | The notebook runs independently from a clean kernel | "Restart & Run All" succeeds without LAB 01 |
| AC-10 | The implementation remains within the approved classroom scope | Cell counts within the Section 8 targets; no Section 10 items present |

## 12. Development Roadmap

| Stage | Description | Status |
|---|---|---|
| Stage 01 | Business Problem & Scope | Completed |
| Stage 02 | Synthetic Dataset & Graph Modeling | Completed |
| Stage 03 | BFS & DFS Implementation | Completed |
| Stage 04 | Hop-Based Analysis & Visualization | Completed |
| Stage 05 | Correctness Testing & Complexity | Completed |
| Stage 06 | Engineering Decision & Validation | Completed |

Each stage requires approval before the next begins.

## 13. Expected Learning Outcomes

Participants will be able to:

- Explain why BFS gives minimum hop distance on an unweighted graph and why DFS does not.
- Implement and trace BFS with a queue and DFS with a stack.
- Use a visited set to terminate safely on cyclic graphs.
- Report direct, indirect, and within-*k*-hops accounts from a flagged account.
- State the time and auxiliary space of BFS, iterative DFS (O(V + E) worst case), and depth-limited BFS.
- Choose BFS, depth-limited BFS, or DFS for a given investigation question.
- Treat traversal output as investigation candidates rather than proof of wrongdoing.
