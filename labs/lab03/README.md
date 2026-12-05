# LAB 03 — Investment Budget Allocation

## 1. Overview

| Item | Value |
|---|---|
| Lab | 03 |
| Title | Investment Budget Allocation |
| Session | Day 01 — Session 03 |
| Topic | Dynamic Programming Fundamentals |
| Language | Python 3.12 |
| Format | Jupyter Notebook, instructor-led |
| Notebook | `labs/lab03/lab03_dynamic_programming.ipynb` |
| Target Hands-on Duration | ~30 minutes (inside a 90-minute session); not yet validated in a real classroom |
| Data | Fully synthetic |

This lab models a bank's technology investment selection as a 0/1 Knapsack problem and solves it
with Dynamic Programming (DP), using both top-down memoization and bottom-up tabulation.

The lab is independent of LAB 01 and LAB 02. It is a teaching exercise, not financial investment
advice, portfolio optimization, or a production investment management system.

## 2. Business Problem

A bank has a limited budget for technology investment projects. It wants to select the projects
that provide the maximum total strategic benefit without exceeding the total budget.

The lab answers the following questions:

- Which projects should be selected under a limited budget?
- What is the maximum achievable benefit?
- How much budget is consumed?
- How much budget remains unused?
- How does the optimal project selection change when the budget changes?
- Why may a locally attractive investment decision fail to produce a globally optimal result?
- How can memoization and tabulation solve the same optimization problem?

Benefit scores are treated as additive and comparable utility values.

## 3. Learning Objectives

After this lab, participants can:

- Explain overlapping subproblems and optimal substructure.
- Define a DP state, base cases, and a state transition.
- Implement top-down memoization (`functools.lru_cache`).
- Implement bottom-up tabulation with a two-dimensional table.
- Model and solve the 0/1 Knapsack problem.
- Reconstruct the selected projects from the DP table.
- State time and space complexity, including the pseudo-polynomial nature of O(nB).
- Choose between DP approaches and explain why a greedy heuristic can fail.

## 4. Prerequisites

- Python basics: functions, lists, dictionaries, tuples, recursion.
- Basic recursion and caching ideas.
- Environment: Python 3.12 and JupyterLab, already defined in `pyproject.toml`.
- No dependency changes are required.

## 5. Synthetic Dataset Contract

Initial budget capacity: **10** budget units.

| Project ID | Project Name | Cost | Benefit |
|---|---|---:|---:|
| P01 | Fraud Detection System | 4 | 7 |
| P02 | Digital Banking Platform | 6 | 10 |
| P03 | Cybersecurity Infrastructure | 5 | 8 |
| P04 | Regulatory Reporting Automation | 3 | 5 |
| P05 | Customer Analytics Platform | 2 | 4 |
| P06 | Data Warehouse Modernization | 7 | 11 |

Project record fields: `project_id`, `project_name`, `cost`, `benefit`.

Data constraints:

- Project identifiers are unique.
- Costs are strictly positive integers.
- Benefits are non-negative integers.
- The budget capacity is a non-negative integer.
- Boolean values are not accepted as integer costs, benefits, or budget values.
- Monetary costs are simplified into discrete budget units.
- Each project is selected at most once and cannot be selected partially.
- Projects are independent, benefits are additive, and there are no mandatory projects or
  dependencies.
- Project identifiers and names are non-empty, non-whitespace strings; identifiers are case-sensitive. Extra record fields are ignored, and `projects` must be a list.
- Invalid input raises `ValueError`.
- Projects are processed in the dataset order shown above.

## 6. Mathematical Model

**Objective:** maximize the total benefit of the selected projects, subject to the available budget.

**Decision variable:** each project has a binary decision: selected or not selected.

**Budget constraint:** the total cost of the selected projects must not exceed the budget.

**State:** `DP(i, b)` is the maximum benefit achievable using the first `i` projects with budget
capacity `b`.

**Base cases:**

- `DP(0, b) = 0` (no projects).
- `DP(i, 0) = 0` (no budget; valid because every cost is strictly positive).

**Transition** for project `i` with cost `c_i` and benefit `v_i`:

- If `c_i > b`: `DP(i, b) = DP(i-1, b)` (the project is excluded).
- Otherwise: `DP(i, b) = max( DP(i-1, b), v_i + DP(i-1, b - c_i) )`.

Both alternatives move to the first `i-1` projects, so a project can never be selected twice.

The answer for budget `B` is `DP(n, B)`.

## 7. Algorithm Selection

| Approach | Description |
|---|---|
| Top-down memoization | `knapsack_top_down(projects, budget, *, show_cache_info=False) -> int`. Recursive evaluation of `DP(i, b)`, cached with `functools.lru_cache` on a nested function (a new cache per call). Each state is evaluated once. Returns only the maximum benefit; the optional flag prints cache statistics. |
| Bottom-up tabulation | `knapsack_bottom_up(projects, budget) -> tuple[int, list[list[int]]]`. Iterative evaluation of a `(n + 1) × (budget + 1)` table with explicit base cases and a deterministic transition. Returns the maximum benefit and the table. |
| Solution reconstruction | `reconstruct_selected_projects(projects, budget, dp_table) -> list[str]`. Not a separate optimization algorithm: a procedure that walks the bottom-up table to recover the selected project identifiers. |
| Exhaustive reference | `exhaustive_knapsack_reference(projects, budget) -> tuple[int, list[str]]`. Integer-bitmask subset enumeration, used only as an independent validation oracle on the small dataset. |

**Reconstruction preconditions:** the projects and budget satisfy the input contract, and `dp_table`
was produced by `knapsack_bottom_up` for the same projects, order, and budget and has not been
modified. The function checks only the table shape (`ValueError` otherwise), not every recurrence
value.

**Reconstruction tie-breaking rule:** when including and excluding the current project produce the
same optimal benefit, prefer *excluding* the current project. Projects follow the dataset order.
This rule only makes the chosen solution deterministic. It does not guarantee minimum total cost or
minimum project count.

**Greedy limitation (teaching counterexample).** Selecting by benefit-to-cost ratio (descending) and
skipping projects that no longer fit chooses P05, P01, and P04 for budget 10: cost 9, benefit 16.
The DP optimum is 17. A locally attractive choice does not guarantee a globally optimal result.
Greedy is shown only as a counterexample, not as an implemented algorithm in the lab's core flow.

**Complexity contract.** Notation: `n` is the number of projects and `B` is the integer budget capacity.

| Component | Time | Space |
|---|---|---|
| Top-down memoization | O(nB) worst case (O(S) for the S states actually evaluated, at most (n + 1)(B + 1)) | O(nB) memo storage worst case, plus O(n) recursion stack |
| Bottom-up tabulation | O(nB) transitions; table initialization O((n + 1)(B + 1)) | O((n + 1)(B + 1)) table |
| Solution reconstruction | O(n), excluding the cost of building the DP table | O(n) selected-project output |
| Exhaustive reference | O(n · 2^n) | O(n) |

Input validation adds O(n) to each public call.

O(nB) is **pseudo-polynomial**: it depends on the numeric magnitude of `B`, not on its binary
encoding length, so it is not a polynomial-time guarantee in the input size.

## 8. Notebook Structure

| Section | Topic |
|---|---|
| 00 | Learning Objectives & Business Problem |
| 01 | Synthetic Investment Dataset |
| 02 | Dynamic Programming State & Transition |
| 03 | Top-Down Memoization |
| 04 | Bottom-Up Tabulation |
| 05 | Optimal Project Reconstruction |
| 06 | Correctness & Edge Case Testing |
| 07 | Complexity & Algorithm Comparison |
| 08 | Engineering Decision |

Target size: 25–35 cells in total, about 15–20 of them executable code cells. The final notebook
has 33 cells (16 Markdown, 17 code) and three short student exercises. Section 06 contains the
independent exhaustive reference check and the focused edge-case fixtures.

### Running the notebook

From the repository root, with the project environment installed (`uv sync`):

```text
uv run jupyter lab labs/lab03/lab03_dynamic_programming.ipynb
```

Run the cells from top to bottom ("Restart & Run All"); later cells reuse earlier variables.
For a headless run:

```text
uv run jupyter nbconvert --to notebook --execute labs/lab03/lab03_dynamic_programming.ipynb --output-dir <directory outside the repository>
```

The committed notebook keeps its outputs cleared.

### Expected ground truth (independent of the implementation)

For budget capacity 10:

- Maximum benefit: **17**; total selected cost: **10**; unused budget: **0**.
- At least two optimal combinations exist:
  - P01 + P02: cost 10, benefit 17.
  - P03 + P04 + P05: cost 10, benefit 17.
- With the tie-breaking rule and dataset order, the reconstructed solution is **P01 and P02**.
- Top-down and bottom-up must return the same optimal objective value. Different optimal
  combinations may exist, so a single expected combination is not assumed during optimality checks.

## 9. Scope Constraints

- ~30-minute guided implementation, led by the instructor (target duration only).
- Participants are not expected to write all code from scratch.
- Small, static, synthetic dataset (6 projects).
- Two or three short student exercises.
- Basic assertion-based correctness validation.
- Concise complexity analysis, with no benchmarking.
- Independent execution from a clean kernel.
- No new dependencies, and no new architecture, design patterns, or class hierarchies.

## 10. Out of Scope

- Fractional Knapsack
- Unbounded Knapsack
- Multi-dimensional Knapsack
- Project dependency optimization
- Portfolio risk modeling
- Real financial investment optimization
- Linear Programming
- Integer Linear Programming solvers
- Dynamic Programming framework development
- Comprehensive performance benchmarks
- Memory profiling
- Hypothesis evaluation frameworks
- Large-scale synthetic data generation
- Distributed optimization
- API development
- Database integration
- New dependencies
- Changes to Docker infrastructure
- One-dimensional space optimization (not part of the core implementation)

## 11. Acceptance Criteria

| # | Criterion | Validation method |
|---|---|---|
| AC-1 | Dataset validation rejects invalid project records and invalid budgets | Assert `ValueError` for duplicate IDs, non-positive or non-integer costs, negative benefits, negative budgets, and booleans |
| AC-2 | Top-down memoization returns the expected optimal benefit | Assert 17 for budget 10 |
| AC-3 | Bottom-up tabulation returns the expected optimal benefit | Assert 17 for budget 10 |
| AC-4 | Top-down and bottom-up results are equivalent across the tested budget capacities | Compare both on budgets 0–28 (29 capacities), including 0 and values above the total cost |
| AC-5 | Reconstructed projects do not exceed the available budget | Assert total cost ≤ budget |
| AC-6 | Reconstructed projects contain no duplicate identifiers | Assert no duplicates in the selected IDs |
| AC-7 | Total reconstructed benefit equals the optimal DP objective value | Assert benefit of the selection equals `DP(n, B)` |
| AC-8 | Reconstruction follows the approved deterministic tie-breaking rule | Assert the budget-10 selection is P01 and P02 |
| AC-9 | Zero budget, empty dataset, unaffordable projects, and other basic edge cases are handled correctly | Small fixtures with hand-computed results |
| AC-10 | Optimal objective values match an independent exhaustive subset enumeration for the small dataset | Compare DP values with brute-force enumeration on budgets 0–28 |
| AC-11 | Notebook executes successfully from a clean kernel without running LAB 01 or LAB 02 | Clean-kernel execution with `jupyter nbconvert --execute` |
| AC-12 | Notebook remains within the approved classroom scope | Cell counts within the Section 8 targets; no Section 10 items present |

## 12. Development Roadmap

| Stage | Description | Status |
|---|---|---|
| Stage 01 | Business Problem & Scope | Completed |
| Stage 02 | Synthetic Dataset & State Modeling | Completed |
| Stage 03 | Top-Down Memoization | Completed |
| Stage 04 | Bottom-Up Tabulation & Solution Reconstruction | Completed |
| Stage 05 | Correctness Testing & Complexity | Completed |
| Stage 06 | Engineering Decision & Validation | Completed |

Each stage requires approval before the next begins.

## 13. Expected Learning Outcomes

Participants will be able to:

- Identify overlapping subproblems and optimal substructure in a budget allocation problem.
- Define a DP state, base cases, and a transition for 0/1 Knapsack.
- Implement and compare top-down memoization and bottom-up tabulation.
- Reconstruct the selected projects deterministically from the DP table.
- Validate DP results against an independent exhaustive reference.
- Explain why a greedy ratio heuristic can miss the optimum.
- State O(nB) time and space and explain why it is pseudo-polynomial.
- Choose between top-down memoization and bottom-up tabulation based on the workload.
- Treat the result as a teaching model, not as investment advice.
