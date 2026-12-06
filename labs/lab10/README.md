# LAB 10 — Circular Transaction Network Analysis

## 1. Overview

| Item | Value |
|---|---|
| Lab | 10 |
| Title | Circular Transaction Network Analysis |
| Session | Day 03 — Session 10 |
| Topic | Strongly Connected Components with Kosaraju's Algorithm and the Condensation Graph |
| Language | Python 3.12 |
| Format | Jupyter Notebook, instructor-led |
| Notebook | `labs/lab10/lab10_circular_transaction_network_analysis.ipynb` |
| Target Hands-on Duration | ~30 minutes, with a 40-minute planning upper limit; an unverified planning target, not yet validated in a real classroom |
| Data | Fully synthetic |

This lab analyzes the structure of a small **directed network of synthetic bank accounts**. Participants
find the groups of accounts that can all reach each other (the **strongly connected components**, SCCs)
with a custom **Kosaraju** algorithm that uses an iterative depth-first search, mark which components
contain a directed cycle, collapse every component into one vertex to build the **condensation graph**, and
verify the result against an independent reference.

The lab is **independent** of LAB 01 through LAB 09: the notebook imports nothing from earlier notebooks.
It is a graph-structure exercise on a small synthetic instance, not a fraud detection system.

## 2. Business Problem

A bank wants to understand how money can move through a set of accounts. Each vertex is a synthetic
**account**. Each directed edge `X → Y` means that **at least one transfer from `X` to `Y` was observed**.
The model is an aggregated relationship graph: it holds no individual transaction records.

The analysis answers five structural questions:

- Which groups of accounts can all reach each other through directed transfers (the SCCs)?
- Which components contain a **directed cycle**?
- Which single-account components are cyclic (they have a self-loop), and which are not?
- What is the **condensation graph**, in which every SCC is one vertex?
- How are the components related to each other?

**Mutual reachability is a structural graph property.** Membership in an SCC, the existence of a directed
cycle, and a self-loop are **not** evidence of fraud, money laundering, or suspicious customer behavior.
They are facts about the shape of a graph. A real investigation would need amounts, timestamps, frequency,
customer information, and a decision process, and all of these are **outside this lab**.

All accounts and relationships are **synthetic**. There are no transaction amounts, no timestamps, no
customer identities, no transaction frequencies, and no fraud decisions.

**Aggregation.** If an account made several transfers to another account, they must be aggregated into one
edge before they enter this model. The simple directed graph of this lab has at most one edge per ordered
pair of accounts.

### Strong and weak connectivity

A **weakly** connected group is connected when the edge directions are ignored. A **strongly** connected
group is connected by directed paths in both directions. On the baseline, the ten accounts other than `J`
form one weakly connected group, but they split into five strongly connected components, because money can
flow from `A` to `F` and never back.

### A component need not be one cycle

A strongly connected component is a group of mutually reachable accounts. It does **not** mean that all its
accounts lie on the same simple cycle. In the component `{A, B, C}`, the cycle `A → C → A` skips `B`, while
the cycle `A → B → C → A` visits all three.

### Assumptions

- Each edge records the observed existence of a relationship, and the edge direction is its direction.
- The graph is fixed during an analysis run.
- Opposite edges (`X → Y` and `Y → X`) are independent, valid edges.
- Isolated accounts and accounts with no outgoing edges are part of the graph.

This is a **graph analysis exercise**, not a production risk scoring system.

## 3. Learning Objectives

After this lab, participants can:

- Model aggregated transfers as a simple directed graph, and explain why every account must be preserved,
  including sinks and isolated accounts.
- Define reachability, mutual reachability, strong connectivity, and a maximal strongly connected component.
- Explain why every vertex belongs to exactly one SCC, and why a vertex without a self-loop is still an SCC.
- Distinguish **DFS discovery order** from **DFS finishing order**, and compute the finishing order with an
  iterative DFS that uses explicit stack frames.
- Build the transpose graph, and run the second pass in decreasing finishing order to collect the
  components.
- Make the result deterministic with a canonical component order and canonical component IDs.
- Classify a component as cyclic or non-cyclic, including singleton components and self-loops.
- Build the condensation graph, and explain why it is a directed acyclic graph.
- Verify the result with an independent reference and an independent reachability check.
- State the time and space complexity of each phase, separating the linear core algorithm from the sorting
  needed for deterministic output.

## 4. Prerequisites

- Python basics: functions, lists, dictionaries, sets, tuples, and sorting.
- Directed graph vocabulary and depth-first traversal from LAB 02.
- DAG vocabulary from LAB 04 (a DAG is a directed graph without a directed cycle).
- Environment: Python 3.12, JupyterLab, Matplotlib, and NetworkX, already defined in `pyproject.toml`.
- No dependency changes are required.

NetworkX is used **only** for the independent validation. The custom algorithm uses no graph library, and
the notebook does not import any earlier notebook.

## 5. Synthetic Dataset Contract

### Account identifiers

The eleven approved account identifiers are, in this order:

```text
["A", "B", "C", "D", "E", "F", "G", "H", "I", "J", "K"]
```

The accounts carry no other attributes: no names, no balances, no amounts, and no weights.

### Directed edges

The seventeen approved directed edges are listed below. The component columns use the canonical component
IDs of the ground truth in this section.

| # | Edge | From component | To component | Kind |
|---:|---|---:|---:|---|
| 1 | `A → B` | 0 | 0 | internal |
| 2 | `A → C` | 0 | 0 | internal |
| 3 | `B → C` | 0 | 0 | internal |
| 4 | `B → E` | 0 | 1 | between components |
| 5 | `C → A` | 0 | 0 | internal |
| 6 | `C → D` | 0 | 1 | between components |
| 7 | `C → F` | 0 | 2 | between components |
| 8 | `D → E` | 1 | 1 | internal |
| 9 | `E → D` | 1 | 1 | internal |
| 10 | `E → F` | 1 | 2 | between components |
| 11 | `F → G` | 2 | 3 | between components |
| 12 | `G → H` | 3 | 3 | internal |
| 13 | `H → I` | 3 | 3 | internal |
| 14 | `H → K` | 3 | 5 | between components |
| 15 | `I → G` | 3 | 3 | internal |
| 16 | `I → K` | 3 | 5 | between components |
| 17 | `K → K` | 5 | 5 | internal (self-loop) |

Raw data representations:

- `vertex_ids: list[str]`
- `edges: list[tuple[str, str]]`, where an edge `(source, destination)` is directed.

All records are synthetic. The dataset is defined inside the LAB 10 notebook, and no external file is used.

### Expected structure

| Property | Value |
|---|---|
| Vertices | 11 |
| Directed edges | 17 |
| Self-loops | 1 (`K → K`) |
| Isolated vertex (no edge at all) | `J` |
| Opposite edge pairs | 2 (`A` and `C`, `D` and `E`) |
| Internal component edges (including the self-loop) | 10 |
| Original edges between components | 7 |
| Unique condensation edges | 5 |

### Input validation contract

| Input | Rule |
|---|---|
| Vertex container | Must be a `list`; an empty list is valid |
| Vertex identifiers | Unique, non-blank strings; case-sensitive; never silently normalized |
| Edge container | Must be a `list`; an empty list is valid |
| Each edge | A `tuple` of exactly two elements |
| Edge endpoints | Strings that are known vertex identifiers |
| Duplicate directed edges | Rejected |
| Opposite directed edges | Valid |
| Self-loops | Valid |
| Isolated vertices | Valid, and preserved |
| Connectivity | Not required |

Invalid inputs raise `ValueError`, and original inputs remain unchanged. Identifier types are checked
before any hashing or membership operation.

### Independent ground truth (baseline dataset)

The values below were derived in a scratchpad script by **three separate calculations that agree**: NetworkX
(`strongly_connected_components` and `condensation`), a breadth-first reachability search from every vertex
that checks the mutual reachability of all 121 ordered vertex pairs, and a recursive depth-first search that
was cross-checked against an iterative search with explicit stack frames.

**Canonical components.** Members are sorted, and the components are sorted lexicographically by their member
tuples. The component ID is the position in this order.

| Component ID | Members | Size | Cyclic |
|---:|---|---:|---|
| 0 | `A, B, C` | 3 | yes |
| 1 | `D, E` | 2 | yes |
| 2 | `F` | 1 | no |
| 3 | `G, H, I` | 3 | yes |
| 4 | `J` | 1 | no |
| 5 | `K` | 1 | yes (self-loop) |

- Canonical partition: `[("A", "B", "C"), ("D", "E"), ("F",), ("G", "H", "I"), ("J",), ("K",)]`.
- Vertex-to-component mapping: `A, B, C → 0`, `D, E → 1`, `F → 2`, `G, H, I → 3`, `J → 4`, `K → 5`.
- Component sizes: `[3, 2, 1, 3, 1, 1]`.
- Cyclic component IDs: `[0, 1, 3, 5]`. Non-cyclic component IDs: `[2, 4]`.
- Cyclic vertex count: 9. Cyclic vertices: `["A", "B", "C", "D", "E", "G", "H", "I", "K"]`.
- `F` is a non-cyclic singleton, because it has no self-loop. `K` is a cyclic singleton, because it has one.
  `J` is an isolated non-cyclic singleton.

**Deterministic traversal orders** under the approved policy (vertices ascending, neighbors ascending).

| Item | Value |
|---|---|
| First-pass roots | `A`, then `J` |
| First-pass discovery order (not the finishing order) | `A, B, C, D, E, F, G, H, I, K, J` |
| **First-pass finishing order** | `["K", "I", "H", "G", "F", "E", "D", "C", "B", "A", "J"]` |
| Second-pass vertex order (decreasing finishing time) | `J, A, B, C, D, E, F, G, H, I, K` |
| **Second-pass root order** | `["J", "A", "D", "F", "G", "K"]` |
| Raw second-pass component discovery order | `{J}, {A, B, C}, {D, E}, {F}, {G, H, I}, {K}` |

The raw discovery order is **not** the canonical order: `J` is found first but has the canonical ID 4. The
canonical order is what makes the result independent of the input order. NetworkX is **not** expected to
reproduce these traversal orders, only the partition.

**Condensation graph.** One vertex per component, and one edge per distinct pair of components.

| Condensation edge | Original edges that produce it |
|---|---|
| `0 → 1` | `B → E`, `C → D` |
| `0 → 2` | `C → F` |
| `1 → 2` | `E → F` |
| `2 → 3` | `F → G` |
| `3 → 5` | `H → K`, `I → K` |

- Canonical edges: `[(0, 1), (0, 2), (1, 2), (2, 3), (3, 5)]`.
- Six component vertices, five unique directed edges, no self-loops, and no duplicate edges.
- Component 4 (`J`) is isolated. The condensation graph is acyclic.
- The 7 original edges between components produce only 5 unique condensation edges, because two pairs of
  components are connected twice.
- Every baseline condensation edge goes from a lower to a higher component ID. This is a property of this
  dataset and of the lexicographic ID policy. It is **not** a general guarantee, and the canonical IDs are
  **not** a topological order.

The notebook verifies the complete partition, the mapping, and the condensation graph. Original inputs and
stored adjacency and transpose representations must remain unchanged by every operation.

## 6. Graph Modeling Contract

A **simple directed graph**: at most one edge per ordered pair of accounts, self-loops allowed, and no weights.
The graph need not be connected.

| Representation | Type | Purpose |
|---|---|---|
| Vertex identifiers | `list[str]` | The raw input, kept unchanged |
| Edges | `list[tuple[str, str]]` | The raw input, kept unchanged |
| Adjacency | `dict[str, list[str]]` | Outgoing neighbors of every vertex |
| Transpose | `dict[str, list[str]]` | Incoming neighbors of every vertex, as outgoing lists of the reversed graph |

**Canonical form.** The custom representations are deterministic:

- The vertex identifiers are sorted.
- Every outgoing neighbor list is sorted.
- The directed edges are sorted as `(source, destination)` pairs.
- **Every vertex is preserved** as a key of the adjacency, including sinks and isolated vertices, which have
  empty neighbor lists.

Requirements:

- Support the empty graph, a single vertex with and without a self-loop, isolated vertices, and a graph that
  is not connected.
- Do not mutate the inputs, and do not mutate the stored adjacency or transpose after construction.
- Build the custom graph representation without NetworkX. NetworkX is used for the independent
  validation only.
- Keep the validation compact. The validation infrastructure of earlier labs is not reproduced.

## 7. Algorithm Selection

### Definitions

Let `G = (V, E)` be a directed graph.

- A **path of length zero** from a vertex to itself always exists, so every vertex **reaches** itself.
- `u` **reaches** `v` if there is a directed path from `u` to `v`.
- `u` and `v` are **mutually reachable** if `u` reaches `v` and `v` reaches `u`.
- Mutual reachability is an **equivalence relation**: it is reflexive (the zero-length path), symmetric (by
  definition), and transitive (join two paths). Its equivalence classes partition `V`.
- A **strongly connected component** is a **maximal** set of mutually reachable vertices, that is, one
  equivalence class. Maximal means that no other vertex can be added without losing mutual reachability.
- Therefore **every vertex belongs to exactly one SCC**, and a vertex with no self-loop is still an SCC of
  size one.

**Cycle classification.** A component with **more than one vertex** is cyclic: two distinct mutually
reachable vertices lie on a closed directed walk. A **singleton** component is cyclic only when its vertex
has a **self-loop**. An SCC does not always contain a non-empty directed cycle: the singleton `F` does not.
The lab does not enumerate the simple cycles of a component.

### Why Kosaraju

A single traversal from one vertex finds everything that vertex can reach, but that set can contain
several components. Kosaraju's algorithm uses two depth-first passes to separate them, and it runs in time
linear in the size of the graph.

### Kosaraju contract

**Pass 1: finishing order on the original graph.**

- Take the canonical vertices in **ascending order** as traversal roots, and start a new traversal at every
  vertex that is still unvisited. This covers disconnected parts and isolated vertices.
- Visit the outgoing neighbors in **ascending order**.
- Use an **iterative** DFS with explicit stack frames (a vertex and the position in its neighbor list), not
  recursion.
- A vertex is appended to the finishing order **only after all its outgoing neighbors have been processed**.
  This is the true **finishing order**. It is not the discovery order, which records a vertex when it is
  first reached.

**Transpose.**

- Reverse every directed edge, and preserve **all vertices** and **self-loops**.
- Keep the neighbor lists in ascending order.

**Pass 2: components on the transpose.**

- Take the vertices in **decreasing finishing order** as roots.
- Skip a vertex that is already assigned. A new root starts one component, and the DFS on the **transpose**
  collects everything it reaches among the unassigned vertices.

**Why it works.** The vertex that finishes last in pass 1 lies in a **source** component of the condensation
graph, a component with no incoming edge from another component. In the transpose, the edges between
components point the other way, so a DFS from that vertex cannot leave its component, and it collects exactly
that component. Removing it leaves the same situation for the next root.

**Canonical output.**

- Sort the identifiers inside every component, and sort the components lexicographically by their member
  tuples.
- Assign consecutive integer component IDs starting at `0`, in this order.
- Produce a deterministic vertex-to-component mapping.
- The raw second-pass discovery order differs from the canonical order. The canonical policy makes the final
  result **independent of the order of the input vertices and edges**.

**Not implemented:** Tarjan's algorithm. It is mentioned only as a conceptual alternative that finds the
SCCs in one DFS pass, also in linear time.

### Condensation graph contract

The **condensation graph** has one vertex per SCC.

- For every original directed edge, look up the component ID of its source and of its destination.
- **Ignore** the edge when both endpoints belong to the same component.
- **Deduplicate** edges that connect the same pair of components.
- **Preserve all component vertices**, including isolated components such as component 4.
- Output the edges sorted as `(source component, destination component)` pairs.

**It is a DAG.** Suppose the condensation graph had a directed cycle through distinct components `C1, ...,
Ck`. Then every vertex of every `Ci` could reach every vertex of every other `Cj` along the cycle, in both
directions. All of them would be mutually reachable, so they would belong to **one** larger SCC. That
contradicts the maximality of the components. Therefore the condensation graph is acyclic. The lab does not
implement a topological sort.

### Independent reference validation strategy

Validation uses NetworkX as a black-box oracle.

- Build the reference graph **directly from the raw vertex identifiers and edges**, not from the custom
  adjacency or the custom components. Add all vertices first, so that isolated vertices exist.
- Use `networkx.strongly_connected_components`, `networkx.condensation`, and
  `networkx.is_directed_acyclic_graph`.
- **Normalize** the reference components into sorted member tuples before comparing. Do **not** compare the
  NetworkX component IDs with the custom IDs. Map the reference condensation vertices through their actual
  member sets.
- Compare the complete partition, the membership, the sizes, the cyclic classification, the condensation
  vertices and edges, the acyclicity, and the preserved isolated vertex.
- Add a small independent **reachability check**: run a traversal from every vertex with reference traversal
  utilities, and verify for every ordered pair of vertices that mutual reachability agrees with the SCC
  membership. On the baseline this is 11 traversals and 121 ordered pairs.
- Check the acyclicity **twice and separately**: once on the reference condensation, and once on a separate
  `DiGraph` that is built from the custom condensation output after its edges were checked for duplicates and
  self-loops. A custom graph must not pass because the reference passes.
- Do not implement a second SCC algorithm in the notebook, and do not use NetworkX inside the custom
  Kosaraju implementation.

NetworkX is not expected to reproduce the deterministic traversal orders. The custom orders are verified
against the expected constants of Section 5.

### Edge case strategy

Compact, reusable fixtures cover the following:

- The empty graph, a single vertex without a self-loop, a single vertex with a self-loop, and several
  isolated vertices.
- A directed acyclic chain, one directed cycle, and several disconnected cyclic components.
- Two SCCs joined by a one-way edge, and opposite directed edges.
- Several edges between the same two components, which condensation must deduplicate.
- The baseline with reordered vertices and edges, which must give the identical result.
- A single edge toward a smaller identifier (`B → A`), whose condensation edge `1 → 0` shows that the
  canonical component IDs are not a topological order.
- Invalid vertex identifiers, duplicate vertex identifiers, unknown edge endpoints, duplicate directed edges,
  and invalid edge containers and records.
- Input mutation protection, and mutation protection of the stored adjacency and transpose.

Representative fixture data is reused. The notebook runs 10 valid fixtures (the nine of the adjacency and
Kosaraju sections plus the reverse-ID fixture) and 14 invalid inputs. The actual counts of the independent
verification are listed in Section 11. The validation suites of earlier labs are not reproduced.

### Complexity contract

Notation: `V` is the number of vertices and `E` the number of directed edges. The bounds assume expected
constant-time hashing and indexing, and constant-time comparison of identifiers.

| Component | Time | Space |
|---|---|---|
| Input validation and unsorted adjacency construction | O(V + E) expected | O(V + E) |
| Canonical preparation: sort the vertices | O(V log V) | O(V) |
| Canonical preparation: sort the edges, which fills the neighbor lists in order | O(E log E), which is O(E log V) for a simple graph with V ≥ 2 | O(E) |
| Pass 1 (DFS finishing order) | O(V + E) | O(V) for the visited set and the stack |
| Transpose construction | O(V + E) from the canonical adjacency, visited in ascending vertex order, so the lists need no extra sort | O(V + E) |
| Pass 2 (DFS on the transpose) | O(V + E) | O(V) |
| **Core Kosaraju with prepared adjacency and transpose** | **O(V + E)** | **O(V) auxiliary, O(V + E) for the graphs** |
| Component canonicalization | O(V log V) | O(V) |
| Vertex-to-component mapping | O(V) expected | O(V) |
| Cyclic classification | O(C + E): a singleton is checked with a membership test on a **list**, which costs O(d) | O(C) |
| Condensation construction (before sorting) | O(C + V + E) = O(V + E) expected, because it walks all V adjacency keys and all E entries, and C ≤ V | O(C + E_c) for the temporary sets |
| Condensation neighbor sorting | O(Σ d_c log d_c), at most O(E_c log C) for C ≥ 2 | in place |
| Returned condensation graph | — | O(C + E_c), with C ≤ V and E_c ≤ E |
| Independent reference construction and normalization | O(V + E) to build the `DiGraph`, plus O(V log V) to sort the members and components | O(V + E) |
| Reachability verification | V reference queries, each a breadth-first search: O(V · (V + E)) worst case, plus O(V²) ordered-pair comparisons | O(V²) worst case for the retained reachable sets of one scenario |
| Mutation-protection snapshots | O(V + E) time per `deepcopy` | O(V + E) per snapshot |
| Retained reference results | — | Σ over the retained scenarios of O(V_i² + E_i): see the notes |
| NetworkX operations other than `descendants` | Black box: their internal cost is not part of the custom bounds | — |

Notes:

- The **linear bound belongs to the core algorithm** with prepared representations. The end-to-end result
  with deterministic ordering adds the sorting: `O(V log V + E log V)`. Linear end-to-end execution is
  **not** claimed.
- Sorting the neighbor lists costs `O(Σ d log d)` for out-degrees `d`, which is at most `O(E log V)`.
  Sorting `E` edges costs `O(E log E)`, which is `O(E log V)` because `E ≤ V²`.
- Components are disjoint, so two sorted member tuples differ at their first element. Ordering the
  components therefore needs `O(1)` per comparison and `O(k log k)` for `k ≤ V` components.
- The DFS stack holds at most `V` frames. Each frame refers to one vertex and a position in its neighbor
  list.
- Notation: `C` is the number of components, `E_c` the number of unique condensation edges, and `d_c` the
  out-degree of a condensation vertex. `C ≤ V`, and `E_c ≤ E` because repeated component pairs merge.
- The `V` term of the condensation cost comes from walking every adjacency key, including keys without
  edges. The returned condensation graph needs only O(C + E_c) space.
- `nx.descendants` is a breadth-first search (the NetworkX source was inspected), so each of the V
  reachability queries costs O(V + E), and the set that it returns holds up to V vertices.
- **Retained reference storage.** The notebook keeps the reference result of the baseline and of every
  fixture: 11 objects, because `ref` is the baseline result and not a copy. Each holds one reachable set per
  vertex and a condensation `DiGraph`. The retained storage is therefore the **sum** over the scenarios, not
  the peak of one. On the actual data the reachable sets hold 63 entries for the baseline and 107 for the
  ten fixtures (170 in total, below the 316 ordered pairs). The snapshots taken inside `run_fixture` are
  transient, while the baseline `original_*` snapshots and the copy of the fixture collection are retained.
- The empty graph has no vertex and no edge. It is handled as a separate case with constant work.
- The oracle, the sorting for canonical output, the fixtures, and the figure are not part of the linear
  core claim. No empirical performance benchmark is performed.

## 8. Notebook Structure

| Section | Topic |
|---|---|
| 00 | Learning Objectives & Business Problem |
| 01 | Synthetic Transaction Network Dataset |
| 02 | Directed Graph & Strong Connectivity Modeling |
| 03 | Kosaraju Strongly Connected Components |
| 04 | Condensation Graph Construction |
| 05 | Circular Transaction Interpretation & Visualization |
| 06 | Independent Correctness Validation |
| 07 | Complexity & Engineering Trade-offs |
| 08 | Engineering Decision |

Notebook path: `labs/lab10/lab10_circular_transaction_network_analysis.ipynb`.

Target size: 30 cells in total, about 15 Markdown and 15 code cells, with **35 cells as the maximum**.
The notebook contains three short Markdown-only student exercises and **one static figure with two
coordinated panels**: the original graph colored by component, and the condensation graph. The two panels
count as one visualization. The figure is a schematic layout, drawn with Matplotlib only and fixed
positions. The notebook must read as a completed classroom deliverable and must **not** contain
development-stage language.

**Code budget (original planning targets, not measurements).** The actual budget history and the final line
count are documented in "Final notebook and code budget" below. Lines are physical source lines, and
comments and blank lines are counted. The core algorithm and the oracle are budgeted apart from the
supporting validation code.

| Stage | Core / oracle | Support & validation | Total |
|---|---:|---:|---:|
| 02 | 50 | 140 | 190 |
| 03 | 55 | 70 | 125 |
| 04 | 50 | 85 | 135 |
| 05 | 30 | 90 | 120 |
| 06 | 0 | 35 | 35 |
| **Planned total** | 185 | 420 | **605** |

- The original code target is 550–650 lines. The planned total is 605 lines.
- The general planning upper limit is 750 lines, so **145 lines are reserved**. Reserved capacity is not
  used automatically.
- Prefer code cells under 60 lines, and report any code cell above 80 lines.
- Keep the core algorithm compact. The fixture and validation infrastructure is a prepared classroom
  demonstration.
- Readability takes priority over meeting a line limit. Compressed formatting is not an acceptable way to
  reach the budget.
- **Budget gate.** Before a stage modifies the notebook, its candidate code is prepared outside the
  repository and its physical lines are counted. If the stage budget is exceeded, the stage stops before
  modifying the repository and requests approval.

**Guided coding focus.** The classroom time goes to three ideas: the DFS **finishing order**, the **transpose
construction**, and the **second-pass component discovery**. Validation, fixtures, the reference check, and
the figure are prepared demonstrations.

### Final notebook and code budget

The completed notebook has **30 cells**: 15 Markdown cells and 15 code cells, within the maximum of 35.
It contains three Markdown-only student exercises (Sections 03, 04, and 05, in cells 9, 15, and 18) and one
static figure with two coordinated panels (Section 05, cell 19).

**The original code target of 550–650 lines was not achieved.** The notebook has **661 physical code
lines**, including comments and blank lines. That is 56 lines above the original projection of 605 and 11
lines above the upper bound of the original target. Stages 03, 04, and 05 each stopped before modifying the
notebook, reported the required exception, and continued only after approval. The approved exceptions do not
meet the original target. They document the actual budget, which stays within the planning upper limit of
750 lines.

| Stage | Description | Original plan | Approved limit | Actual | Core / oracle | Support |
|---|---|---:|---:|---:|---:|---:|
| 02 | Dataset, validation, canonical graph | 190 | 190 | 190 | 38 | 152 |
| 03 | Kosaraju strongly connected components | 125 | 145 | 145 | 75 | 70 |
| 04 | Cyclic classification, condensation, figure | 135 | 150 | 150 | 24 | 126 |
| 05 | Independent validation | 120 | 141 | 141 | 37 | 104 |
| 06 | Final checkpoint | 35 | 35 | 35 | 0 | 35 |
| **Total** | | **605** | | **661** | **174** | **487** |

- The three approved exceptions are Stage 03 (+20 lines, 125 to 145), Stage 04 (+15, 135 to 150), and
  Stage 05 (+21, 120 to 141). Together they account for the 56 lines above the original projection.
- The original target was 550–650 lines, the original projection was 605 lines, and the general planning
  upper limit was 750 lines, which left **145 lines** of reserved capacity. The actual total uses 56 of
  them, and **89 lines** remain unallocated. Reserved capacity was never used automatically.
- The actual physical code lines per code cell, in notebook order, are 18, 29, 19, 65, 59, 26, 49, 70, 24,
  79, 47, 37, 70, 34, and 35.
- No code cell exceeds 80 lines. Four cells exceed the preferred 60 lines: Cell 7 (65, ground truth
  constants), Cell 13 (70, baseline results and the fixture loop of the second pass), Cell 17 (79, baseline
  results and fixtures of the condensation), and Cell 23 (70, independent verification). All four are
  prepared demonstrations or hold several checks, and none is a live-coding component.

### Running the notebook

Run the notebook from the repository root with the project environment installed (`uv sync`):

```text
uv run jupyter lab labs/lab10/lab10_circular_transaction_network_analysis.ipynb
```

To execute it from a clean kernel without changing the repository, check that the lock file is current and
write the executed copy outside the repository:

```text
uv lock --check
uv run --locked --no-sync jupyter nbconvert --to notebook --execute labs/lab10/lab10_circular_transaction_network_analysis.ipynb --output lab10_final_verified.ipynb --output-dir <a temporary directory outside the repository>
```

Run the cells from top to bottom ("Restart & Run All"); later cells reuse earlier variables. The final
checkpoint cell re-checks stored results and complements a full run, but does not replace it. The committed
notebook keeps its outputs cleared.

## 9. Scope Constraints

- ~30-minute guided implementation, led by the instructor, with a 40-minute planning upper limit (target
  durations only; not verified).
- Participants are not expected to write all code from scratch.
- Small static synthetic dataset (11 accounts, 17 edges), plus tiny fixtures for edge cases.
- Three short Markdown-only student exercises and one static figure with two coordinated panels.
- Basic assertion-based correctness validation and concise complexity analysis.
- Independent execution from a clean kernel; no dependency on previous LABs.
- No new dependencies, and no new architecture, design patterns, or class hierarchies.
- Aggregated relationships only: no amounts, timestamps, or customer data.

### Instructional design review

The 30-minute and 40-minute durations are planning targets. **No classroom duration has been measured.**

- **Largest code cells:** Cell 17 (79 lines), Cell 13 (70), Cell 23 (70), and Cell 7 (65). None exceeds 80
  lines. They are prepared material or hold several checks.
- **Live or guided coding.** The iterative DFS with explicit stack frames, the discovery and finishing
  orders (Cell 10), the transpose construction and the second-pass component discovery (Cell 12), and the
  core mapping and deduplication of the condensation edges (Cell 16).
- **Prepared demonstrations.** The input validation (Cell 4), the ground truth constants (Cell 7), the
  fixtures and defensive assertions (Cells 8, 13, and 17), the canonicalization support, the figure
  (Cell 19), the NetworkX reference and the mutual-reachability verification (Cells 22 to 24), and the final
  checkpoint (Cell 29).
- **Classroom bottlenecks.** The **finishing-order semantics** carry the most new ideas: a vertex is
  completed after its neighbors, which is not the order of discovery. The **second pass on the transpose in
  decreasing finishing order** is the second hard step, because the reason that each search stays inside one
  component is a proof, not an observation. Explicit stack frames add a further load for participants who
  are used to recursion.
- **Why separate algorithm from validation.** The learning goal is the finishing order, the transpose, and
  the second pass. The validation infrastructure builds trust in the result, but typing it would consume
  the time that the algorithm needs. The notebook keeps the algorithm cells short and presents the
  infrastructure as prepared material.

## 10. Out of Scope

- Real bank accounts or transactions
- Actual customer identities
- Fraud detection models
- Money laundering classification
- Transaction amount or timestamp analysis
- Cycle enumeration
- Tarjan implementation
- Johnson cycle enumeration
- Shortest-path optimization
- Another topological sorting implementation
- Dynamic or streaming SCC updates
- Distributed graph processing
- Graph databases
- Production risk scoring
- Performance benchmarking
- Additional dependencies

## 11. Acceptance Criteria

Finite structural values are compared exactly. The criteria were evaluated against the completed notebook.
The results are listed after the table.

| # | Criterion | Validation method |
|---|---|---|
| AC-1 | Invalid graph inputs raise `ValueError` | Assert `ValueError` for a vertex or edge container that is not a list, a blank, duplicate, or non-string vertex identifier, an edge that is not a two-element tuple, an unknown or non-string endpoint, and a duplicate directed edge |
| AC-2 | The structural dataset ground truth matches the approved values | Assert 11 vertices, 17 directed edges, 1 self-loop (`K`), the isolated vertex `J`, 10 internal component edges, 7 edges between components, and 5 unique condensation edges |
| AC-3 | Canonical vertex, edge, and neighbor ordering is deterministic | Assert sorted vertices, sorted neighbor lists, sorted canonical edges, every vertex present as an adjacency key (including `J` and sinks), and the same result for reordered input |
| AC-4 | The first-pass DFS finishing order is correct and covers every vertex exactly once | Assert the order `["K", "I", "H", "G", "F", "E", "D", "C", "B", "A", "J"]`, 11 distinct vertices, and that it differs from the discovery order |
| AC-5 | The transpose reverses every edge while preserving all vertices and self-loops | Assert that every edge `(u, v)` appears as `(v, u)`, the same edge count, all 11 vertices, the self-loop `K → K`, and the sorted neighbor lists |
| AC-6 | The custom Kosaraju returns the approved complete SCC partition | Exact comparison with the six canonical components and the second-pass root order `["J", "A", "D", "F", "G", "K"]` |
| AC-7 | Every vertex belongs to exactly one non-empty component | Assert that the components are non-empty, pairwise disjoint, and cover all 11 vertices |
| AC-8 | Canonical component IDs and the vertex-to-component mapping are deterministic | Assert IDs `0` to `5` in lexicographic order, the approved mapping, the sizes `[3, 2, 1, 3, 1, 1]`, and an identical result for reordered input |
| AC-9 | Cyclic classification handles multi-vertex SCCs, singleton SCCs, and self-loops | Assert the cyclic IDs `[0, 1, 3, 5]`, the non-cyclic IDs `[2, 4]`, 9 cyclic vertices, and the fixtures for singletons with and without a self-loop |
| AC-10 | The condensation graph contains the approved component vertices and deduplicated edges | Exact comparison with 6 vertices and the edges `[(0, 1), (0, 2), (1, 2), (2, 3), (3, 5)]`, with no self-loops and no duplicates |
| AC-11 | The condensation graph is acyclic and preserves isolated components | Assert acyclicity, and that component 4 has no incident edge; check the isolated-vertex and chain fixtures |
| AC-12 | Independent NetworkX and mutual-reachability verification agree with the custom results | Compare the normalized partition, sizes, cyclic classification, condensation vertices and edges, and acyclicity with NetworkX built from the raw inputs, and compare the reachability of all ordered vertex pairs with the SCC membership, on the baseline and on the fixtures |
| AC-13 | Raw inputs, stored adjacency, and stored transpose remain unchanged | Compare deep copies taken before and after every operation |
| AC-14 | The notebook executes independently from a clean kernel | Clean-kernel execution with `jupyter nbconvert --execute`, without imports of earlier notebooks |
| AC-15 | The notebook satisfies the approved instructional scope, cell count, and code budget | Cell counts within the Section 8 targets, three exercises, one two-panel figure, code lines within the approved budget of Section 8, and no Section 10 items present |

### Final validation results

Every criterion was evaluated against the completed notebook with Restart & Run All equivalents (a clean
namespace and a clean kernel). The evidence names the notebook cell that provides it (cells are numbered
from 0).

| # | Status | Evidence |
|---|---|---|
| AC-1 | PASS | Cells 4 and 8: 14 invalid inputs raised `ValueError` with the expected message, and the raw inputs stayed unchanged |
| AC-2 | PASS | Cells 7, 17, and 29: 11 vertices, 17 directed edges, 1 self-loop (`K`), the isolated vertex `J`, 10 internal edges, 7 edges between components, 5 unique condensation edges |
| AC-3 | PASS | Cells 5, 7, 8, and 13: sorted vertices, neighbor lists, and canonical edges, every vertex a key (including `J` and the sinks), and the same result for the reordered baseline |
| AC-4 | PASS | Cells 7, 10, 13, and 29: the exact finishing order, 11 distinct vertices, and a discovery order that differs from it |
| AC-5 | PASS | Cells 12 and 13: every edge reversed, 17 edges, 11 vertices, the self-loop `K → K`, sorted lists, and the double transpose restores the original |
| AC-6 | PASS | Cells 13 and 29: the six canonical components and the second-pass roots `["J", "A", "D", "F", "G", "K"]` |
| AC-7 | PASS | Cell 13: non-empty, pairwise disjoint components that cover all 11 vertices, for the baseline and the nine fixtures of that section |
| AC-8 | PASS | Cells 13, 23, and 24: IDs `0` to `5`, the approved mapping, the sizes `[3, 2, 1, 3, 1, 1]`, and the identical reordered result |
| AC-9 | PASS | Cells 17, 24, and 29: cyclic IDs `[0, 1, 3, 5]`, non-cyclic IDs `[2, 4]`, 9 cyclic vertices, and the singleton fixtures with and without a self-loop |
| AC-10 | PASS | Cells 17 and 29: 6 vertices and the edges `[(0, 1), (0, 2), (1, 2), (2, 3), (3, 5)]`, no self-loops, no duplicates, and the 7 original edges that produce them |
| AC-11 | PASS | Cells 17, 23, and 24: component 4 is isolated, the isolated-vertex and chain fixtures hold, and the acyclicity was checked on the reference and, separately, on the custom condensation, including the reverse-ID fixture |
| AC-12 | PASS | Cells 22 to 24 and 29: 11 scenarios, 44 reachability queries, and 316 ordered pairs (86 mutual, 230 not mutual) agree with the custom results |
| AC-13 | PASS | Cells 8, 13, 17, 23, 24, and 29: deep-copy snapshots of the inputs, the stored adjacency, transpose, components, and condensation, taken before the checks |
| AC-14 | PASS | `jupyter nbconvert --execute` from a clean kernel, directly and through `uv run --locked --no-sync`, after `uv lock --check`, with no earlier-notebook imports |
| AC-15 | PASS with approved exceptions | 30 cells (15 Markdown, 15 code), three exercises, one two-panel figure, no Section 10 items implemented. The code budget is 661 lines, within the approved stage budgets. The original 550–650 target was not achieved |

**Independent validation metrics.** These are different counts and must not be added into one test total.

| Metric | Baseline | Fixtures | Combined |
|---|---:|---:|---:|
| Reference scenarios | 1 | 10 | 11 |
| SCC partition comparisons | 1 | 10 | 11 |
| Vertex membership comparisons | 11 | 33 | 44 |
| Cyclic classification comparisons | 1 | 10 | 11 |
| Condensation comparisons | 1 | 10 | 11 |
| Reference DAG checks | 1 | 10 | 11 |
| Custom DAG checks | 1 | 10 | 11 |
| Reachability queries | 11 | 33 | 44 |
| Ordered vertex-pair comparisons | 121 | 195 | 316 |
| Mutually reachable pairs | 25 | 61 | 86 |
| Non-mutually-reachable pairs | 96 | 134 | 230 |

The ordered pairs include the diagonal, and the number of mutually reachable pairs equals the sum of the
squared component sizes. The reordered baseline repeats the topology of the baseline, so the 11 scenarios
are not 11 different graph shapes. Passing these focused scenarios does not establish that the code is
correct for every graph.

**Checks that were not verified.**

- The palette validator of the visualization guidance was **not** run, because Node.js is not available.
- The rendering of the notebook in JupyterLab, in a browser, or with LaTeX was **not** inspected. The HTML
  export succeeded, which shows that the export works, not how the page looks.
- No classroom duration was measured.

The figure was inspected as a PNG (1027 × 513 pixels): both panels, the two pairs of opposite edges, the
self-loop of `K`, the isolated `J`, and the isolated component 4 are visible, and the colors identify
components, not risk.

AC-15 is documented separately: the code budget exceeds the original plan through approved stage
exceptions, listed under "Final notebook and code budget" in Section 8.

## 12. Development Roadmap

| Stage | Description | Status |
|---|---|---|
| Stage 01 | Business Problem & Scope | Completed |
| Stage 02 | Synthetic Dataset & Graph Modeling | Completed |
| Stage 03 | Kosaraju Strongly Connected Components | Completed |
| Stage 04 | Condensation Graph & Visualization | Completed |
| Stage 05 | Independent Correctness & Complexity | Completed |
| Stage 06 | Engineering Decision & Final Validation | Completed |

Each stage requires approval before the next begins.

## 13. Expected Learning Outcomes

Participants will be able to:

- Explain why mutual reachability, and not a single cycle or a fraud signal, defines a strongly connected
  component, and why an SCC need not lie on one simple cycle.
- Distinguish weak from strong connectivity, using the baseline as an example.
- Explain why every vertex belongs to exactly one SCC, and why a singleton is an SCC without a self-loop.
- Compute the DFS finishing order with an iterative DFS, and explain how it differs from the discovery
  order.
- Build the transpose graph, and run the second pass in decreasing finishing order to collect the
  components.
- Explain why the second pass collects exactly one component per root.
- Canonicalize the components so that the result does not depend on the input order.
- Classify multi-vertex components, singleton components, and self-loops as cyclic or non-cyclic.
- Build the condensation graph, deduplicate its edges, and explain why it is a DAG.
- Verify the result against an independent reference and an independent reachability check.
- State the complexity of each phase, and explain why the end-to-end result with deterministic sorting is
  not linear although the core algorithm is.
- Explain why a structural property of an aggregated graph is not a fraud decision, and treat the data as
  synthetic.
