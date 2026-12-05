# LAB 05 — Hierarchical Risk Aggregation

## 1. Overview

| Item | Value |
|---|---|
| Lab | 05 |
| Title | Hierarchical Risk Aggregation |
| Session | Day 02 — Session 05 |
| Topic | Tree Dynamic Programming |
| Language | Python 3.12 |
| Format | Jupyter Notebook, instructor-led |
| Notebook | `labs/lab05/lab05_tree_dynamic_programming.ipynb` |
| Target Hands-on Duration | ~30 minutes (inside a 90-minute session); not yet validated in a real classroom |
| Data | Fully synthetic |

This lab aggregates credit-portfolio risk data over a hierarchical organization tree (bank, business
units, regional offices, and branches). Participants validate a rooted tree, traverse it in
post-order, and use Tree Dynamic Programming to compute an exact state for every organizational
subtree.

The lab is independent of LAB 01 through LAB 04. It is a teaching exercise on hierarchical state
aggregation, not a combinatorial optimization problem and not a regulatory risk calculation engine.

## 2. Business Problem

A bank holds credit portfolios at branch level. Branches belong to regional offices, regional
offices to business units, and business units to the bank. Risk data attached to the leaf portfolios
must be aggregated upward through this hierarchy.

The lab answers the following questions:

- What is the total exposure of each organizational subtree?
- What is the total expected loss of each subtree?
- What is the exposure-weighted probability of default?
- How many leaf portfolios contribute to each aggregate?
- How does a change in leaf-level risk parameters affect ancestor states?
- How can hierarchical aggregation avoid double counting?

This is a **hierarchical state aggregation** problem: each subtree summarizes its leaf portfolios
in a small, exactly composable state.

## 3. Learning Objectives

After this lab, participants can:

- Model a hierarchy as a rooted tree and validate its structure.
- Distinguish local schema validation, global tree validity, and node-role risk field validation.
- Implement iterative depth-first post-order traversal with an explicit stack.
- Define a multi-component subtree state, a base case, and a transition for Tree DP.
- Aggregate exposure, expected loss, and leaf count bottom-up without double counting.
- Derive exposure-weighted PD and expected loss rate from exact integer states.
- Explain why unweighted averaging of child PD values is incorrect.
- Run a controlled risk sensitivity experiment on a copy of the dataset.
- State the time and space complexity of each phase.
- Make a workload-based engineering decision.

## 4. Prerequisites

- Python basics: functions, lists, dictionaries, sets, tuples.
- Graph vocabulary from LAB 02 (vertex, directed edge, adjacency list, DFS and stacks).
- Dynamic Programming vocabulary from LAB 03 and LAB 04 (state, base case, transition,
  processing order).
- Environment: Python 3.12, JupyterLab, NetworkX, and Matplotlib, already defined in `pyproject.toml`.
- No dependency changes are required.

## 5. Synthetic Dataset Contract

| Node ID | Node Name | Parent ID | EAD (TRY) | PD (bps) | LGD (bps) |
|---|---|---|---:|---:|---:|
| BANK | Bank Headquarters | None | None | None | None |
| RETAIL | Retail Banking | BANK | None | None | None |
| CORP | Corporate Banking | BANK | None | None | None |
| REGION | Corporate Region | CORP | None | None | None |
| BR-A | Branch A | RETAIL | 1000000 | 100 | 4000 |
| BR-B | Branch B | RETAIL | 2000000 | 300 | 5000 |
| BR-C | Branch C | REGION | 3000000 | 200 | 4000 |
| BR-D | Branch D | REGION | 4000000 | 400 | 5000 |

Node record fields: `node_id`, `node_name`, `parent_id`, `exposure_try`, `pd_bps`, `lgd_bps`.
Representation: `list[dict]`. All data is synthetic; no real bank or customer data is used.

Units: EAD (exposure at default) is in TRY. PD (probability of default) and LGD (loss given
default) are in basis points, where 10000 bps = 100%.

### Structural input contract

- The top-level input is a list, and each record is a dictionary containing all required fields.
- Node identifiers are unique, non-empty, case-sensitive strings. Node names are non-empty strings.
  Whitespace-only identifiers and names are rejected. Identifiers are never silently normalized.
- `parent_id` is `None` or the identifier of an existing node. Self-parent relationships are
  rejected. Forward parent references (a parent listed after its child) are accepted.
- Boolean values are not accepted as integers.
- Exposure is a non-negative integer when provided. PD and LGD are integers between 0 and 10000,
  inclusive, when provided.
- Internal nodes have `None` for all three risk input fields. Leaf nodes have valid values for all
  three. Zero-exposure leaf portfolios are valid.
- Invalid input raises `ValueError`. The original input data is never mutated.

Node type is inferred from the actual child relationships, not from the presence of risk fields.
Internal node risk values are derived states, not direct portfolio inputs.

Three responsibilities remain distinguishable:

| Responsibility | Examples |
|---|---|
| Local schema validation | Record type, required fields, identifier and name rules, integer and range checks, valid parent reference |
| Global tree validity | Exactly one root, no cycles, all nodes reachable from the root |
| Node-role risk field validation | Internal nodes carry no risk inputs; leaf nodes carry all three |

Role validation depends on the parent-child relationships, so it follows the tree construction step.

### Risk assumptions

- Leaf portfolios are mutually exclusive, with compatible exposure definitions and risk parameter
  horizons.
- Expected loss uses the simplified educational formula `EL = EAD × PD × LGD`, with PD and LGD
  converted from basis points to ratios. It is an approximation, not an IFRS 9 or regulatory
  calculation.

### Independent ground truth (approved dataset)

| Node | Exposure (TRY) | Expected Loss (TRY) | Weighted PD (%) | Leaf Count |
|---|---:|---:|---:|---:|
| BR-A | 1000000 | 4000 | 1.00 | 1 |
| BR-B | 2000000 | 30000 | 3.00 | 1 |
| RETAIL | 3000000 | 34000 | 2.333333... | 2 |
| BR-C | 3000000 | 24000 | 2.00 | 1 |
| BR-D | 4000000 | 80000 | 4.00 | 1 |
| REGION | 7000000 | 104000 | 3.142857... | 2 |
| CORP | 7000000 | 104000 | 3.142857... | 2 |
| BANK | 10000000 | 138000 | 2.90 | 4 |

Exact integer state of the root (`BANK`):

| Component | Value |
|---|---:|
| `total_exposure` | 10000000 |
| `weighted_pd_numerator` | 2900000000 |
| `expected_loss_numerator` | 13800000000000 |
| `leaf_count` | 4 |

Expected bank-level loss rate: 1.38%. These values are synthetic calculation results, not measured
regulatory risk metrics.

### Risk sensitivity experiment (Exercise 3)

Students predict the outcome first (Exercise 3). The notebook then increases the `BR-D` PD from
400 bps to 600 bps on a deep copy of the dataset, keeps exposure and LGD unchanged, rebuilds the
tree, and recomputes all states with the same functions.

| Node | Expected Loss before (TRY) | Expected Loss after (TRY) |
|---|---:|---:|
| BR-D | 80000 | 120000 |
| REGION | 104000 | 144000 |
| CORP | 104000 | 144000 |
| BANK | 138000 | 178000 |

- The bank expected loss increases by 40000 TRY. Bank weighted PD becomes 3.70%, and the bank
  expected loss rate becomes 1.78%.
- The sensitivity `BANK` state is `(10000000, 3700000000, 17800000000000, 4)`.
- Only the states of `BR-D`, `REGION`, `CORP`, and `BANK` change. The `RETAIL` subtree (`BR-A`,
  `BR-B`, `RETAIL`) and `BR-C` are unchanged, and total exposure and leaf count are unchanged for
  every node.
- The original dataset, tree, node records, post-order, and baseline states remain unchanged.

This is sensitivity analysis by full recomputation, not an incremental update engine.

## 6. Graph Modeling Contract

The hierarchy is a directed rooted tree with parent-to-child edges.

- Primary representation: `dict[str, list[str]]` (parent identifier to its children). A second
  mapping, `node_records`, holds an independent copy of each node record. The parent of a vertex is
  available through the `parent_id` field of its record, so no separate parent mapping is returned.
- Every vertex appears in the adjacency list, including leaves (with an empty child list).
- Children are sorted lexicographically by node identifier; mapping keys are deterministic.

Tree requirements:

- Exactly one root, and every non-root node has exactly one parent.
- All vertices are reachable from the root, and there are no directed cycles.
- Multiple roots and disconnected components are rejected.
- Cyclic parent relationships are rejected, including a disconnected cycle alongside a valid root.
- Empty datasets are rejected. A single valid leaf node is a valid rooted tree.

A valid tree with V vertices has exactly V − 1 edges. This is **necessary but not sufficient**: a
graph with V − 1 edges can still be invalid, for example a valid subtree plus a disconnected cycle.
Reachability from a single root and the absence of cycles must be established separately.

Expected main hierarchy:

```text
BANK → CORP, RETAIL
CORP → REGION
REGION → BR-C, BR-D
RETAIL → BR-A, BR-B
```

Expected statistics: 8 vertices, 7 edges, root `BANK`, 4 internal vertices, 4 leaf vertices,
maximum depth 3 (root depth 0). Leaf vertices appear at different depths (`BR-A` and `BR-B` at
depth 2, `BR-C` and `BR-D` at depth 3).

## 7. Algorithm Selection

### Function contracts

| Function | Contract |
|---|---|
| `validate_node_inputs(nodes) -> None` | Local structural validation in two passes; raises `ValueError` for invalid records, risk values, or parent references; never mutates input |
| `build_rooted_tree(nodes) -> (root_id, tree, node_records)` | Validates the input once and returns the root identifier, the sorted children mapping, and a mapping of independent node records. Raises `ValueError` for an invalid tree (global validation) or invalid node-role risk fields. Parent information is available through `node_records` |
| `post_order_traversal(root_id, tree) -> list[str]` | Deterministic iterative post-order of a validated tree, with each child before its parent |
| `compute_subtree_states(tree, node_records, post_order) -> dict[str, SubtreeState]` | One state per vertex, in post-order. Requires valid mappings and a complete valid post-order. It is not a traversal validator: a parent-before-child violation may raise `KeyError`, but missing or duplicate vertices may pass without an exception |
| `derive_risk_metrics(state) -> dict[str, int \| float \| None]` | Returns `total_exposure`, `expected_loss`, `weighted_pd`, `loss_rate`, and `leaf_count`; does not modify the state |
| `reference_subtree_states(nodes) -> dict[str, SubtreeState]` | Independent NetworkX oracle that returns the same state mapping from the raw records |

`SubtreeState` is an immutable `collections.namedtuple` with the four integer fields
`total_exposure`, `weighted_pd_numerator`, `expected_loss_numerator`, and `leaf_count`. It compares
equal to a plain tuple of the same values.

Traversal and aggregation operate on an already validated rooted tree.

### Iterative post-order traversal

- Use an explicit stack, so the traversal has no recursion depth limit.
- Process every child before its parent and respect the sorted child order.
- Visit every vertex exactly once in a valid tree, without mutating the tree.

Expected deterministic post-order for the approved dataset:

`BR-C, BR-D, REGION, CORP, BR-A, BR-B, RETAIL, BANK`

### Tree Dynamic Programming

State of vertex `v` (exact integers):

| Component | Meaning |
|---|---|
| `total_exposure` | Sum of leaf exposure in the subtree of `v` |
| `weighted_pd_numerator` | Sum of `exposure × pd_bps` over the leaves |
| `expected_loss_numerator` | Sum of `exposure × pd_bps × lgd_bps` over the leaves |
| `leaf_count` | Number of leaf portfolios in the subtree |

Leaf base case:

- `total_exposure = exposure_try`
- `weighted_pd_numerator = exposure_try × pd_bps`
- `expected_loss_numerator = exposure_try × pd_bps × lgd_bps`
- `leaf_count = 1`

Internal transition: each component equals the sum of the same component over the immediate child
states.

Requirements:

- Process vertices in valid post-order and compute each vertex state exactly once.
- Store states in a mapping indexed by node identifier and reuse child states for parents.
- Calculate an internal state in a single pass over its direct children with four integer
  accumulators, without building temporary lists of child states.
- Do not enumerate all descendants separately for each internal vertex.
- Do not hard-code the hierarchy depth.
- Do not count internal nodes as additional portfolios.
- Keep DP states as exact integers; no premature floating-point division or rounding.

Derived metrics (computed from the exact states):

| Metric | Formula |
|---|---|
| Weighted PD (decimal ratio) | `weighted_pd_numerator / (total_exposure × 10000)` |
| Expected Loss (TRY) | `expected_loss_numerator / 100000000` |
| Expected Loss Rate | `Expected Loss / total_exposure` |

For zero exposure, weighted PD and expected loss rate are `None`, and expected loss is zero.
Ratios stay decimal ratios in the code (for example `0.029`) and are compared with `math.isclose`.
They are converted to percentages and rounded for presentation only. Expected loss is not rounded
before display, so a fractional TRY amount (for example 83.32875) is preserved.

**Why unweighted averaging is wrong.** Averaging child PD percentages ignores portfolio size.
`RETAIL` has children with PD 1% (1000000 TRY) and 3% (2000000 TRY): the unweighted average is
2.00%, while the exposure-weighted PD is 2.3333...%. At the bank level, the average of the four
leaf PDs is 2.50%, while the exposure-weighted PD is 2.90%.

**Why summing every stored state double counts.** Each stored state already includes all leaf
portfolios below that vertex. Summing the exposure of all eight stored states gives 37000000 TRY
instead of 10000000 TRY, and summing expected loss gives 518000 TRY instead of 138000 TRY. Only
the root state (or the states of a set of disjoint subtrees) represents each leaf exactly once.

This is a Tree DP aggregation problem, not an optimization problem: there is no choice to make at
any vertex.

### Independent reference validation strategy

NetworkX serves only as an independent reference, never as a replacement for the custom
implementation.

- Build a separate `nx.DiGraph` directly from the original node records, with every node added
  (including a single-node tree) and parent-to-child edges.
- Validate the directed tree with `nx.is_arborescence`, and validate root reachability and
  parent-child relationships. Empty datasets, invalid hierarchies, and invalid node-role risk fields
  raise `ValueError`.
- For each node, enumerate its descendants with `nx.descendants` (one node at a time, without
  caching), add the node itself, keep the vertices with out-degree 0, and calculate exposure,
  weighted PD numerator, expected loss numerator, and leaf count directly from the original leaf
  records. Zero-exposure leaves are included in the leaf count.
- Compare all subtree states with the custom Tree DP results, by vertex identifier. Derived metrics
  are compared with exact `Fraction` arithmetic and a floating-point tolerance.

The reference does not call the custom tree builder, post-order traversal, Tree DP aggregation, or
derived metric function. It **shares the local schema validator `validate_node_inputs` and the
`SubtreeState` representation** with the custom implementation, so it does not independently
validate those shared components. Descendant enumeration is a small-dataset correctness oracle, not
the selected aggregation algorithm.

The notebook compares the reference with the custom pipeline on the main dataset, ten focused
fixtures (including the sensitivity dataset), and six invalid cases that both builders must reject.

### Complexity contract

`V` is the number of vertices, `E` the number of directed edges, and `d(v)` the number of children
of vertex `v`. For a valid tree, `E = V − 1`. Bounds assume expected constant-time dictionary and
set operations, constant-cost identifier comparisons, and constant-cost integer arithmetic.

| Component | Time | Auxiliary / extra space |
|---|---|---|
| Structural input validation | O(V) expected | O(V) |
| Construction (before sorting) | O(V + E) expected | O(V + E) = O(V) storage |
| Root reachability validation | O(V + E) | O(V) |
| Node-role validation | O(V) | O(1) |
| Vertex identifier sorting | O(V log V) | — |
| Child list sorting | O(Σ d(v) log d(v)) | — |
| Post-order traversal | O(V + E) = O(V) | O(V) worst-case stack (not O(H)), O(V) output |
| Bottom-up Tree DP (given a valid post-order) | O(V + E) = O(V) | O(1) auxiliary excluding the returned states, O(V) returned states |
| Derived metrics | O(1) per state, O(V) for all states | O(V) if all metrics are retained |
| Reference: graph construction | O(V + E) expected | O(V + E) |
| Reference: descendant enumeration | O(V²) worst case | O(V) peak, including the output states |

The complete custom pipeline including deterministic sorting is O(V log V) in the worst case for
V ≥ 2, with O(V) total algorithmic storage. A single-node tree needs constant work. The sensitivity
experiment is one full recomputation of this pipeline, not an incremental update.
Independent descendant enumeration can require quadratic time across all subtrees of a chain-shaped
tree, because the subtree sizes sum to Θ(V²); it is used only on small validation datasets.
Visualization, the reference validation, and the notebook assertions are not part of the pipeline
bound. No empirical performance or memory benchmark is performed.

## 8. Notebook Structure

| Section | Topic |
|---|---|
| 00 | Learning Objectives & Business Problem |
| 01 | Synthetic Risk Dataset |
| 02 | Rooted Tree Modeling & Validation |
| 03 | Post-Order Traversal |
| 04 | Bottom-Up Tree Dynamic Programming |
| 05 | Risk Aggregation & Visualization |
| 06 | Risk Sensitivity Analysis |
| 07 | Correctness & Complexity Analysis |
| 08 | Engineering Decision |

Notebook path: `labs/lab05/lab05_tree_dynamic_programming.ipynb`.
Target size: 25–35 cells in total, about 15–20 of them executable code cells, and three short
student exercises. The final notebook has 34 cells (17 Markdown, 17 code), three student exercises
(in Sections 03, 04, and 06), and one static Matplotlib visualization (the expected loss of the four
leaf portfolios). Section 08 ends with a compact final checkpoint, which does not replace a full
"Restart & Run All". The notebook reads as a completed classroom deliverable and contains no
development-stage language.

### Running the notebook

From the repository root, with the project environment installed (`uv sync`):

```text
uv run jupyter lab labs/lab05/lab05_tree_dynamic_programming.ipynb
```

Run the cells from top to bottom ("Restart & Run All"); later cells reuse earlier variables.
For a headless run:

```text
uv run jupyter nbconvert --to notebook --execute labs/lab05/lab05_tree_dynamic_programming.ipynb --output-dir <directory outside the repository>
```

The committed notebook keeps its outputs cleared.

## 9. Scope Constraints

- ~30-minute guided implementation, led by the instructor (target duration only).
- Participants are not expected to write all code from scratch.
- Small static synthetic dataset (8 nodes), plus tiny fixtures for edge cases.
- Two or three short student exercises.
- Basic assertion-based correctness validation and concise complexity analysis.
- Independent execution from a clean kernel; no dependency on previous LABs.
- No new dependencies, and no new architecture, design patterns, or class hierarchies.

## 10. Out of Scope

- Real customer or bank data
- Production credit risk modeling
- Regulatory capital calculation
- IFRS 9 Expected Credit Loss implementation
- Forward-looking macroeconomic scenarios
- Discounting and maturity modeling
- Portfolio correlation and concentration risk modeling
- Value at Risk and stress testing engines
- Model calibration
- Overlapping portfolios and shared leaf ownership
- DAG-based organizational hierarchies
- Recursive implementation as a second full algorithm
- Rerooting Dynamic Programming
- Tree Knapsack
- Subtree optimization problems
- Incremental state update engines
- Real-time risk calculation
- Large-scale benchmarks
- Production-scale runtime or memory validation
- API or database integration
- New dependencies or infrastructure changes

## 11. Acceptance Criteria

Floating-point derived metrics are compared with appropriate tolerances. Exact integer DP states are
compared exactly.

| # | Criterion | Validation method |
|---|---|---|
| AC-1 | Invalid node records and invalid risk input values raise `ValueError` | Assert `ValueError` for non-list input, non-dictionary records, missing fields, duplicate, blank, or whitespace-only IDs and names, boolean or out-of-range values, and wrong node-role risk fields |
| AC-2 | Invalid rooted trees, including multiple roots and disconnected cycles, are rejected | Assert `ValueError` for multiple roots, self-parent, unknown parent, cycles, a cycle alongside a valid root, and empty input |
| AC-3 | The main tree contains 8 vertices, 7 edges, the expected root, and four leaf vertices | Assert the counts, the root `BANK`, and the expected sorted children mapping |
| AC-4 | Post-order traversal matches the deterministic expected order and processes each vertex exactly once | Assert the expected order list and that its length equals the vertex count with no duplicates |
| AC-5 | Every child precedes its parent in post-order | Assert the position of each child is smaller than the position of its parent |
| AC-6 | All leaf DP states match the independent ground truth | Exact integer comparison with the leaf rows of the ground truth |
| AC-7 | All internal DP states match the independent ground truth | Exact integer comparison with the internal rows of the ground truth |
| AC-8 | Bank-level exposure equals 10000000 TRY and expected loss equals 138000 TRY | Assert the exact root state values |
| AC-9 | Bank-level weighted PD equals 2.90%, expected loss rate equals 1.38%, and leaf count equals four | Assert with a floating-point tolerance for ratios and exactly for the count |
| AC-10 | The sensitivity experiment produces the expected ancestor state changes without altering the unrelated subtree | Compare `BR-D`, `REGION`, `CORP`, and `BANK` with the sensitivity ground truth; assert `RETAIL` states are unchanged |
| AC-11 | Single-node trees, zero-exposure portfolios, unbalanced trees, forward references, and invalid hierarchy edge cases are handled correctly | Small hand-computed fixtures |
| AC-12 | Independent NetworkX-based reference validation confirms all subtree states | Compare every node state with descendant-enumeration results from a separately built graph |
| AC-13 | Original datasets, tree mappings, and computed input states remain unchanged by subsequent operations | Compare deep copies before and after |
| AC-14 | The notebook executes successfully from a clean kernel without previous LABs | Clean-kernel execution with `jupyter nbconvert --execute` |
| AC-15 | The notebook remains within the approved classroom scope | Cell counts within the Section 8 targets; no Section 10 items present |

## 12. Development Roadmap

| Stage | Description | Status |
|---|---|---|
| Stage 01 | Business Problem & Scope | Completed |
| Stage 02 | Synthetic Dataset & Rooted Tree Modeling | Completed |
| Stage 03 | Post-Order Traversal | Completed |
| Stage 04 | Bottom-Up Tree DP & Risk Sensitivity | Completed |
| Stage 05 | Correctness Testing & Complexity | Completed |
| Stage 06 | Engineering Decision & Validation | Completed |

Each stage requires approval before the next begins.

## 13. Expected Learning Outcomes

Participants will be able to:

- Model an organizational hierarchy as a rooted tree and validate it.
- Explain why V − 1 edges alone do not prove tree validity.
- Implement and trace iterative post-order traversal with an explicit stack.
- Define a Tree DP state, base case, and transition, and compute every subtree state exactly once.
- Aggregate exposure, expected loss, and leaf count while avoiding double counting.
- Explain why exposure-weighted PD differs from an unweighted average of child PD values.
- Predict and verify how a leaf-level change propagates to ancestor states.
- State the complexity of each phase, including the separate cost of sorting.
- Treat the results as synthetic educational values, not regulatory risk metrics.
