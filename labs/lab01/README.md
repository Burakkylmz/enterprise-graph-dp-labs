# LAB 01 — Banking Transaction Graph

## 1. Overview

| Item | Value |
|---|---|
| Lab | 01 |
| Title | Banking Transaction Graph |
| Domain | Banking and Financial Technologies |
| Topic | Graph Fundamentals and Representation |
| Difficulty | Foundation to Intermediate |
| Language | Python 3.12 |
| Format | Jupyter Notebook, instructor-led |
| Notebook | `labs/lab01/lab01_graph_fundamentals.ipynb` |
| Core Classroom Duration | 30 minutes (target for the core exercise, not the complete extended notebook) |
| Approach | Applied Algorithm Engineering |
| Data | Fully synthetic; no real customer data |

The laboratory includes a core classroom exercise and extended correctness, complexity, and benchmark work. The 30-minute target is not a verified duration for the complete notebook.

## 2. Business Problem

### Business Context

Modern banking systems contain complex relationships
between accounts, customers, transactions, payment
providers, and financial institutions.

Traditional data structures can represent individual
transactions. However, graph structures provide
a natural way to represent and analyze relationships
between entities.

In this laboratory, we will model a synthetic banking
transaction network and implement two fundamental
graph representation techniques.

### Business Scenario

A large financial institution processes transactions
between thousands of bank accounts every day.

Each transaction contains information about the
source account, destination account, and transferred
amount.

The engineering team needs a data structure that
represents relationships between bank accounts
and supports efficient relationship queries.

The proposed solution must preserve transaction
direction, transaction amounts, and accounts without
any transaction activity.

The engineering team will evaluate two fundamental
graph representation techniques:

- Adjacency List
- Adjacency Matrix

The final representation will be selected based on
correctness, computational complexity, memory
requirements, and expected workload characteristics.

### Business Questions

The proposed solution should answer the following
questions:

1. How many bank accounts exist in the network?
2. How many directed account relationships exist?
3. Has Account A transferred money to Account B?
4. Which accounts have received money from Account A?
5. Which accounts have transferred money to Account B?
6. What is the total transferred amount between two
   accounts within the observation period?
7. How many incoming relationships does an account have?
8. How many outgoing relationships does an account have?
9. Which accounts are isolated from the transaction network?
10. How densely connected is the transaction network?

### Business Entities

| Entity | Description |
|---|---|
| Bank Account | A uniquely identifiable financial account |
| Transaction | A money transfer between two accounts |
| Source Account | The account sending money |
| Destination Account | The account receiving money |
| Transaction Amount | The monetary value of a transfer |
| Transaction Network | The collection of accounts and transfer relationships |
| Observation Period | The time interval covered by the dataset |

## 3. Learning Objectives

By completing this laboratory, participants will
be able to:

### Graph Fundamentals

- Represent a business problem as a graph.
- Identify vertices, edges, and edge weights.
- Distinguish directed and undirected graphs.
- Distinguish weighted and unweighted graphs.
- Understand cyclic and acyclic structures.
- Distinguish sparse and dense graphs.
- Identify isolated vertices.

### Graph Representation

- Implement an adjacency list using Python.
- Implement an adjacency matrix using Python.
- Preserve vertex identity and edge direction.
- Represent weighted relationships.
- Query connections between vertices.

### Graph Analysis

- Calculate vertex and edge counts.
- Calculate in-degree and out-degree.
- Calculate graph density.
- Visualize graph structures.
- Interpret graph representation results.

### Correctness and Reliability

- Validate graph representation equivalence.
- Define and test modeling assumptions.
- Identify relevant edge cases.
- Compare custom implementations with NetworkX.

### Performance and Scalability

- Analyze time complexity.
- Analyze space complexity.
- Measure graph construction time.
- Measure edge lookup performance.
- Measure Python memory allocations.
- Evaluate scalability limitations.

### Engineering Decision-Making

- Select an appropriate graph representation.
- Justify representation choices using evidence.
- Evaluate business and technical trade-offs.
- Identify limitations of educational implementations.

## 4. Prerequisites

- Python fundamentals: functions, dictionaries, lists, sets, loops, and assertions.
- Python 3.12, as required by `pyproject.toml`.
- uv for project environment and dependency management.
- JupyterLab and ipykernel for notebook execution.
- NetworkX and Matplotlib for reference validation and visualization; both are existing project dependencies.
- Sufficient available memory for the extended benchmark workloads.

Install the existing project environment with `uv sync` from the repository root. No dependency changes are required for this documentation update.

## 5. Graph Modeling Contract

### Modeling Assumptions

The initial business model uses the following
proposed assumptions:

- Each bank account has a unique identifier.
- Transactions have a source and a destination.
- Transaction relationships are directional.
- All transaction amounts use the same currency.
- All records belong to a single observation period.
- Accounts without transactions must be preserved.
- Multiple transactions between the same ordered
  account pair may require aggregation.

The detailed graph modeling contract is defined in Section 03.

### Formal Contract (Section 03)

| Rule | Decision |
|---|---|
| Vertices | Unique, non-empty, case-sensitive string account identifiers from the account master dataset |
| Edges | Directed, weighted simple graph; one edge per ordered account pair |
| Edge weights | Positive integer gross transferred amounts in kuruş (TRY), not net balance, distance, risk, or routing cost |
| Repeated transactions | Aggregate valid transfers with distinct transaction IDs; keep source records unchanged |
| Duplicate transaction identifiers | Reject with `ValueError` |
| Unknown accounts and invalid transactions | Reject with `ValueError`; never create unknown vertices implicitly |
| Self-loops | Not allowed in this lab |
| Cycles and reciprocal edges | Allowed; the reference dataset itself is acyclic |
| Isolated vertices | Preserve accounts without transactions |
| Empty graph | Allowed when both datasets are empty |
| Missing edge | `None` for weight queries; `False` for existence queries on valid vertices |
| Unknown vertex in a query | Raise `KeyError` |
| Density | Use aggregated directed edges and V(V-1) possible edges; define density as 0.0 for V < 2 |

Boolean, zero, negative and non-integer amounts are invalid. See Section 03 of the notebook for the complete validation policy, mathematical definitions, and representation semantics.

## 6. Technical Approach

### Engineering Methodology

Business Problem Definition
→ Graph Modeling
→ Representation Selection
→ Python Implementation
→ Correctness Validation
→ Complexity Analysis
→ Performance Evaluation
→ Engineering Decision

### Engineering Constraints

- Use Python 3.12.
- Use Python Standard Library data structures for
  core graph representations.
- Do not use NetworkX as the primary implementation.
- Use deterministic synthetic datasets.
- Avoid unnecessary architectural abstractions.
- Validate correctness before optimization.
- Apply safe memory limits during benchmarking.

### Implementation Decisions

| Decision | Choice |
|---|---|
| Core implementation | Python Standard Library |
| Adjacency List | Nested dictionaries: `dict[str, dict[str, int]]` |
| Adjacency Matrix | Nested lists: `list[list[int | None]]` and vertex-to-index mapping |
| Missing matrix edge | `None` |
| Monetary representation | Integer minor currency units |
| Reference validation | NetworkX |
| Visualization | NetworkX and Matplotlib |
| Benchmark scope | Synthetic workloads; execution time and traced Python allocations measured separately |

NetworkX does not replace the custom graph implementations.

## 7. Graph Representation Selection

### Expected Workload

The engineering team expects the following
graph operations:

| Operation | Example |
|---|---|
| Graph construction | Build a transaction network |
| Edge lookup | Check whether A transferred money to B |
| Neighbor lookup | Retrieve accounts receiving money from A |
| Incoming neighbor lookup | Retrieve accounts sending money to B |
| Weight retrieval | Retrieve the total transfer amount from A to B |
| Degree calculation | Count incoming and outgoing relationships |
| Density calculation | Measure network connectivity |
| Visualization | Display account relationships |

Different graph representations may perform
differently depending on the workload.

Therefore, representation selection must consider
the expected frequency and computational cost
of these operations.

### Engineering Question

Which graph representation is more appropriate
for a banking transaction network?

The answer should not be based on assumptions
or personal preference.

It should be supported by:

- Business requirements.
- Graph characteristics.
- Expected workload.
- Correctness validation.
- Time complexity.
- Space complexity.
- Performance measurements.
- Scalability limitations.

The notebook refers to a planned Section 12 for the final engineering decision. That section is not present in the current version.

### Selection Considerations

| Operation or consideration | Adjacency List | Adjacency Matrix |
|---|---|---|
| Representation space | O(V + E) | O(V²), plus vertex mapping |
| Edge lookup | Expected O(1) under normal hashing conditions | Expected O(1) with vertex-to-index mapping |
| Outgoing neighbor enumeration | Proportional to out-degree | Scan a row of V cells |
| Sparse workload | Candidate when storage and neighbor enumeration matter | Evaluate the V² storage cost |
| Dense workload | Evaluate dictionary overhead | Candidate when density and direct indexed access matter |

These are theoretical properties, not measured speedup claims. Construction, preprocessing, incoming queries, and degree calculations depend on the actual implementation and workload. Use the evidence in Sections 10 and 11 rather than assuming a universal winner.

## 8. Notebook Structure

| Section | Topic | Status |
|---|---|---|
| 00 | Learning Objectives | Present; detailed content duplicated here pending notebook documentation extraction |
| 01 | Business Problem Definition | Present; detailed content duplicated here pending notebook documentation extraction |
| 02 | Synthetic Transaction Dataset | Present |
| 03 | Graph Modeling & Design Decisions | Present |
| 04 | Adjacency List Implementation | Present |
| 05 | Adjacency Matrix Implementation | Present |
| 06 | Vertex Degree Analysis | Present |
| 07 | Graph Density Analysis | Present |
| 08 | Graph Visualization | Present |
| 09 | Correctness & Edge Case Testing | Present |
| 10 | Time & Space Complexity Analysis | Present |
| 11-A | Benchmark Infrastructure | Present |
| 11-B | Execution Time Benchmark | Present |
| 11-C | Memory Benchmark | Present |
| 11-D | Results & Hypothesis Evaluation | Present |
| 12 | Engineering Decision | Planned; not present |

### Running the notebook

From the repository root, with the project environment installed:

```text
uv sync
uv run jupyter lab labs/lab01/lab01_graph_fundamentals.ipynb
```

Run cells in order because later sections reuse earlier variables. Review the benchmark safety limits and available memory before executing the extended benchmark sections. Saved outputs are not proof of a successful fresh-kernel execution; timing and memory results depend on the execution environment.

## 9. Scope Constraints

### In Scope

- Synthetic bank accounts.
- Synthetic transaction records.
- Directed graph representation.
- Weighted graph representation.
- Adjacency list implementation.
- Adjacency matrix implementation.
- Graph relationship queries.
- Vertex degree analysis.
- Graph density analysis.
- Graph visualization.
- Correctness validation.
- Complexity analysis.
- Performance benchmarking.
- Engineering decision-making.

### Core Classroom Exercise

- Business problem analysis.
- Graph modeling.
- Adjacency list implementation.
- Adjacency matrix implementation.
- Vertex degree analysis.
- Graph density analysis.
- Basic visualization.
- Basic correctness validation.
- Graph representation selection.

### Extended Exercise

- Advanced edge case testing.
- NetworkX reference validation.
- Synthetic graph generation.
- Sparse and dense graph benchmarking.
- Execution time measurement.
- Memory allocation measurement.
- Scalability analysis.
- Independent student challenges.

## 10. Out of Scope

- Real-time transaction processing.
- Fraud detection algorithms.
- Anti-money laundering decisions.
- Database integration.
- Graph database implementation.
- Distributed graph processing.
- Dynamic programming.
- Graph traversal algorithms.
- Shortest path algorithms.
- Production banking integration.

These topics may be introduced in future laboratory
exercises.

## 11. Acceptance Criteria

### Functional Requirements

| ID | Requirement |
|---|---|
| FR-001 | Represent every valid bank account. |
| FR-002 | Represent directed transaction relationships. |
| FR-003 | Preserve transferred monetary amounts. |
| FR-004 | Construct an adjacency list. |
| FR-005 | Construct an adjacency matrix. |
| FR-006 | Calculate the number of vertices. |
| FR-007 | Calculate the number of edges. |
| FR-008 | Determine whether an edge exists. |
| FR-009 | Retrieve outgoing neighboring accounts. |
| FR-010 | Retrieve incoming neighboring accounts. |
| FR-011 | Retrieve edge weights. |
| FR-012 | Calculate in-degree and out-degree. |
| FR-013 | Identify isolated accounts. |
| FR-014 | Calculate graph density. |
| FR-015 | Visualize the transaction network. |
| FR-016 | Validate representation equivalence. |

### Non-Functional Requirements

#### Correctness

Both graph representations must preserve the same
accounts, directed relationships, and edge weights.

#### Performance

The solution should support efficient graph
construction, edge lookup, and neighbor queries.

Performance characteristics must be measured
and compared before making engineering decisions.

#### Scalability

The solution must evaluate how increasing vertex
and edge counts affect execution time and memory
requirements.

#### Maintainability

The implementation should use readable Python code,
descriptive identifiers, and clear responsibilities.

#### Reproducibility

The same synthetic input data must produce
semantically equivalent results across supported
execution environments.

#### Testability

Graph operations must support deterministic
correctness validation and relevant edge case testing.

#### Security and Privacy

The solution must use synthetic account and
transaction records only.

Real customer information and confidential banking
data must not be used.

### Success Criteria

The laboratory is successful when:

- Every valid account is represented.
- Transaction direction is preserved.
- Edge weight semantics are consistent.
- Both representations describe the same graph.
- Isolated accounts are preserved.
- Graph queries return correct results.
- Relevant edge cases are handled.
- Computational complexity is explained.
- Performance characteristics are evaluated.
- Representation selection is justified using
  engineering evidence.

### Verification Approach

Use the independently hand-calculated baseline, deterministic assertions, edge case tests, NetworkX reference validation, theoretical complexity analysis, and the benchmark evidence in Sections 02–11-D. The final representation selection remains an open item until the planned Section 12 is implemented. These criteria describe intended outcomes, not a claim that all cells have been executed during this documentation update.

## 12. Development Roadmap

| Stage | Description | Status |
|---|---|---|
| Stage 01 | Business Problem & Learning Objectives | Documented |
| Stage 02 | Synthetic Dataset & Graph Modeling | Present in notebook |
| Stage 03 | Adjacency List & Adjacency Matrix | Present in notebook |
| Stage 04 | Vertex Degree, Density & Visualization | Present in notebook |
| Stage 05 | Correctness & Complexity Analysis | Present in notebook |
| Stage 06 | Benchmark Infrastructure, Timing, Memory & Hypothesis Evaluation | Present in notebook |
| Stage 07 | Final Engineering Decision (Section 12) | Pending |

These stages are a documentation summary of the existing notebook structure, not a historical record of approved or completed development milestones. A separate validation run would be required to certify runtime correctness.

## 13. Expected Learning Outcomes

At the end of this laboratory, participants should
understand not only how to implement graph data
structures, but also why different representations
are suitable for different engineering workloads.

All datasets used in this laboratory are synthetic.
