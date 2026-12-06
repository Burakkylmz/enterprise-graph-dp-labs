# LAB 09 — ATM Cash Replenishment Route Optimization

## 1. Overview

| Item | Value |
|---|---|
| Lab | 09 |
| Title | ATM Cash Replenishment Route Optimization |
| Session | Day 03 — Session 09 |
| Topic | The Travelling Salesman Problem with Bitmask Dynamic Programming (Held-Karp) |
| Language | Python 3.12 |
| Format | Jupyter Notebook, instructor-led |
| Notebook | `labs/lab09/lab09_atm_cash_replenishment.ipynb` |
| Target Hands-on Duration | ~30 minutes, with a 40-minute planning upper limit; an unverified planning target, not yet validated in a real classroom |
| Data | Fully synthetic |

This lab finds the cheapest tour for one vehicle that leaves a central depot, visits **every ATM exactly
once**, and returns to the depot. Participants represent a set of visited ATMs as a **bitmask**, fill a
dense table `dp[mask][j]` for every subset and every last ATM, select the best final ATM, rebuild the tour
through predecessor indices, and compare the result with a nearest-neighbor tour and with an independent
exhaustive enumeration of all visit orders.

The lab is **independent** of LAB 01 through LAB 08: the notebook imports nothing from earlier notebooks.
It is a mathematical optimization exercise on a small synthetic instance, not a production routing
system.

## 2. Business Problem

A cash-in-transit team starts at a **central cash distribution depot** and must refill six ATMs. The
vehicle visits every ATM once and returns to the depot. Every pair of locations has a synthetic integer
**transportation cost**. The objective is to find the tour of **minimum total transportation cost**.

This is a simplified model: the **Travelling Salesman Problem (TSP)** with one depot.

- One depot and six ATMs (seven locations).
- A **complete graph**: every pair of locations has a direct cost.
- **Symmetric** costs: the cost from `X` to `Y` equals the cost from `Y` to `X`.
- Costs are **non-negative integers** and stay fixed during the optimization.
- One vehicle. Every ATM needs exactly one visit.
- The **triangle inequality is not assumed.** In the dataset, going from the depot to `C` directly costs
  9, while going through `A` costs `2 + 6 = 8`.

All costs are **synthetic educational transportation scores**, not real distances, travel times, fuel
costs, or operational data.

**Why this is only a simplified model.** Real ATM replenishment operations often need a **Vehicle Routing
Problem (VRP)** model, with vehicle capacity, cash demand per ATM, time windows, actual security routes,
and several vehicles. These are **outside this lab**.

### Why a greedy choice is not enough

The **nearest-neighbor** rule starts at the depot and always moves to the cheapest unvisited ATM. On the
baseline dataset it produces `DEPOT → A → B → C → D → E → F → DEPOT`:

| Step | Move | Cost |
|---|---|---:|
| 1 | `DEPOT → A` | 2 |
| 2 | `A → B` | 3 |
| 3 | `B → C` | 4 |
| 4 | `C → D` | 2 |
| 5 | `D → E` | 3 |
| 6 | `E → F` | 2 |
| 7 | `F → DEPOT` | 15 |
| | **Total** | **31** |

The optimal tour costs **25**, so the greedy tour is `(31 − 25) / 31 × 100 ≈ 19.35%` more expensive than
it needs to be. Every local choice was the cheapest one, but the greedy tour ends at `F`, which has the
most expensive way back (15). A locally cheap edge says nothing about the cost of returning. The lab
discusses this comparison conceptually and does **not** implement a separate greedy algorithm.

### Assumptions

- Costs are additive, symmetric, and independent of the order of the tour.
- The cost matrix is fixed during an optimization run.
- The depot is fixed, and the vehicle starts and ends there.
- No capacity, demand, time window, or security constraint exists, and no cash is transported.

This is a **mathematical optimization problem**, not a production cash logistics system.

## 3. Learning Objectives

After this lab, participants can:

- Formulate a minimum-cost tour problem and explain why a greedy choice can fail.
- Represent a subset of ATMs as a bitmask, and test, add, and remove an ATM with bit operations.
- Define the state `dp[mask][j]` precisely and explain why it is a **partial path** cost, not a tour
  cost.
- Fill the table bottom up from the singleton base states, in a deterministic order.
- Select the best final ATM by adding the **return-to-depot cost**.
- Store predecessor indices and rebuild the tour by removing exactly one ATM bit per step.
- Handle the depot-only and single-ATM inputs consistently.
- Verify the table with an independent permutation enumeration, including the unreachable states.
- State the time and space complexity, and contrast the `2^n` bitmask growth with the `n!` growth of
  exhaustive enumeration.

## 4. Prerequisites

- Python basics: functions, lists, dictionaries, sets, tuples, and integer operators.
- Bit operations: shifts (`<<`, `>>`), and (`&`), or (`|`), and xor (`^`).
- Dynamic Programming vocabulary from LAB 03 through LAB 05 and LAB 07 through LAB 08 (state, base case,
  transition, processing order, predecessor, reconstruction).
- Basic combinatorics: permutations and subsets.
- Environment: Python 3.12, JupyterLab, and Matplotlib, already defined in `pyproject.toml`.
- No dependency changes are required.

LAB 09 does not use a graph library for the algorithm, and it does not import any earlier notebook.

## 5. Synthetic Dataset Contract

### Location records

| Index | Location ID | Name |
|---:|---|---|
| 0 | DEPOT | Central Cash Distribution Depot |
| 1 | A | ATM A |
| 2 | B | ATM B |
| 3 | C | ATM C |
| 4 | D | ATM D |
| 5 | E | ATM E |
| 6 | F | ATM F |

The approved order of the location IDs is `["DEPOT", "A", "B", "C", "D", "E", "F"]`. The names are display
labels and are not part of the validated algorithm input.

### Transportation cost matrix

| From / To | DEPOT | A | B | C | D | E | F |
|---|---:|---:|---:|---:|---:|---:|---:|
| DEPOT | 0 | 2 | 6 | 9 | 8 | 7 | 15 |
| A | 2 | 0 | 3 | 6 | 7 | 8 | 6 |
| B | 6 | 3 | 0 | 4 | 5 | 7 | 8 |
| C | 9 | 6 | 4 | 0 | 2 | 5 | 7 |
| D | 8 | 7 | 5 | 2 | 0 | 3 | 6 |
| E | 7 | 8 | 7 | 5 | 3 | 0 | 2 |
| F | 15 | 6 | 8 | 7 | 6 | 2 | 0 |

Raw data representations:

- `location_ids: list[str]`
- `cost_matrix: list[list[int]]`, where `cost_matrix[x][y]` is the cost between the locations with the
  indices `x` and `y`.

All records are synthetic. The dataset is defined inside the LAB 09 notebook.

### Expected structure

| Property | Value |
|---|---|
| Locations | 7 |
| ATM locations | 6 |
| Depots | 1 |
| Cost matrix | 7 × 7 |
| Undirected connections | 21 |
| Off-diagonal directed entries | 42 |
| Sum of the unique undirected edge costs | 126 |
| Sum of all matrix entries | 252 |
| Zero-cost off-diagonal connections | none (zero-cost connections are valid in fixtures) |

### Input validation contract

| Input | Rule |
|---|---|
| Location list | Must be a non-empty list; the first location must be `DEPOT` |
| Location IDs | Unique, non-blank strings; case-sensitive; never silently normalized |
| Cost matrix | A list of lists with as many rows and columns as there are locations |
| Matrix entries | Each satisfies `type(value) is int` and `value >= 0`; `bool`, `float`, negative, and non-numeric values are rejected; zero is valid |
| Diagonal | Every diagonal entry equals zero |
| Symmetry | `cost_matrix[x][y] == cost_matrix[y][x]` for every pair |
| Zero-cost off-diagonal entries | Valid |

Invalid inputs raise `ValueError`, and original inputs remain unchanged.

### Independent ground truth (baseline dataset)

The values below were derived in a scratchpad script by **two separate calculations that agree on all 384
dense states**: an exhaustive enumeration of ordered ATM prefixes with `itertools.permutations`, and a
bitmask recurrence.

**State space and enumeration counts.**

| Measure | Value |
|---|---:|
| ATMs `n` | 6 |
| Full mask | 63 |
| Subsets (masks `0` through `63`) | 64 |
| Allocated distance states `64 × 6` | 384 |
| Allocated predecessor entries | 384 |
| Reachable distance states | 192 |
| Unreachable distance states | 192 |
| Reachable states per subset size `s = 1..6` | `[6, 30, 60, 60, 30, 6]` |
| Full visit permutations `6!` | 720 |
| Non-empty ordered prefixes, lengths 1 through 6 | 1,956 |
| Eligible predecessor transitions (a theoretical count) | 480 |
| Optimal complete tour cost | 25 |
| Optimal full visit permutations | 2 |

**Optimal tours.** Both cost 25. The second is the first one reversed.

- `DEPOT → B → C → D → E → F → A → DEPOT`
- `DEPOT → A → F → E → D → C → B → DEPOT`

**Final endpoint costs for the full mask 63.** A partial cost `dp[63][j]` excludes the way back.

| Final ATM | Partial DP cost | Return cost | Total tour cost |
|---|---:|---:|---:|
| A | 23 | 2 | 25 |
| B | 19 | 6 | 25 |
| C | 20 | 9 | 29 |
| D | 21 | 8 | 29 |
| E | 19 | 7 | 26 |
| F | 16 | 15 | 31 |

`A` and `B` tie at 25. The final selection takes the lowest ATM index, `A`, so the **deterministic
selected tour** is `DEPOT → B → C → D → E → F → A → DEPOT`. The tie-breaking policies guarantee a
deterministic result. They do not necessarily produce the lexicographically smallest complete route.

**Selected exact states.** `dp[mask][j]` is the cost of the cheapest path that starts at the depot, visits
exactly the ATMs of `mask`, and ends at ATM `j`. It does not include the return cost.

| State | Mask bits | Cost | Visit order |
|---|---|---:|---|
| `dp[1][0]` | `A` | 2 | `DEPOT → A` |
| `dp[2][1]` | `B` | 6 | `DEPOT → B` |
| `dp[3][0]` | `A, B` | 9 | `DEPOT → B → A` |
| `dp[3][1]` | `A, B` | 5 | `DEPOT → A → B` |
| `dp[7][0]` | `A, B, C` | 16 | `DEPOT → B → C → A` or `DEPOT → C → B → A` (tie) |
| `dp[7][1]` | `A, B, C` | 12 | `DEPOT → A → C → B` |
| `dp[7][2]` | `A, B, C` | 9 | `DEPOT → A → B → C` |
| `dp[15][3]` | `A, B, C, D` | 11 | `DEPOT → A → B → C → D` |

The state `dp[7][0]` has two equally cheap visit orders. Scanning the predecessors in ascending index
order and replacing only on a strict improvement keeps the predecessor `B` (index 1), so the stored
route is `DEPOT → C → B → A`.

The notebook verifies all 384 states. The README lists only these eight. Original inputs and stored
baseline tables must remain unchanged by every operation.

## 6. Graph Modeling Contract

A **complete, undirected** graph with a symmetric, non-negative integer cost matrix: no missing
connections, no infinite costs, and no disconnected graph. The matrix is stored as given, and no
adjacency mapping is built.

| Representation | Type | Purpose |
|---|---|---|
| Location IDs | `list[str]` | Index zero is the depot; the ATMs follow in the approved order |
| Cost matrix | `list[list[int]]` | Direct lookup of the cost between two locations |

Index mapping:

- Location index `0` is the **depot**. It is not an ATM and does **not** consume a bit.
- ATM index `j` (`0 ≤ j < n`) is the location with the matrix index `j + 1`. ATM `A` has `j = 0` and the
  matrix index 1.
- The cost between the ATMs `i` and `j` is `cost_matrix[i + 1][j + 1]`. The cost between the depot and the
  ATM `j` is `cost_matrix[0][j + 1]`.

Requirements:

- Support the depot-only input (`n = 0`), a single ATM (`n = 1`), and several ATMs.
- Do not impose an arbitrary ATM count limit in the mathematical implementation. The execution uses only
  small educational instances, and the notebook has **no production resource guards**. The table grows
  exponentially with `n`.
- Do not mutate the inputs.
- Use no graph library for the core algorithm.
- Keep the validation compact. The complete validation infrastructure of the earlier labs is not
  reproduced.

## 7. Algorithm Selection

### Why bitmask Dynamic Programming

Visiting every ATM once means the order matters, and there are `n!` orders. A tour that ends at ATM `j`
after visiting a set `S` of ATMs can be extended in the same way regardless of the order inside `S`. So
the state needs only the **set** `S` and the **last ATM** `j`, which collapses `n!` orders into
`n · 2^(n−1)` reachable states. This is the **Held-Karp** algorithm.

### Bitmask representation

One bit per ATM; the depot has no bit.

| ATM | Index `j` | Binary mask | Decimal |
|---|---:|---|---:|
| A | 0 | `000001` | 1 |
| B | 1 | `000010` | 2 |
| C | 2 | `000100` | 4 |
| D | 3 | `001000` | 8 |
| E | 4 | `010000` | 16 |
| F | 5 | `100000` | 32 |

| Operation | Expression |
|---|---|
| Bit of ATM `j` (shifting) | `1 << j` |
| Membership test | `(mask >> j) & 1`, or `mask & (1 << j) != 0` |
| Add an ATM (bitwise OR) | `mask \| (1 << j)` |
| Remove a known set bit | `mask ^ (1 << j)` |
| Full mask for `n` ATMs | `(1 << n) − 1`, which is 63 for `n = 6` |
| Empty subset | `0` |

Removing a bit with `^` is valid only when the bit is known to be set.

### Held-Karp contract

`dp[mask][j]` is the minimum transportation cost of **starting at the depot, visiting exactly the ATMs
of `mask`, and ending at ATM `j`**, where `j` belongs to `mask`. Every ATM of `mask` is visited exactly
once. It is a **partial path cost**. It does not include the return to the depot and is not a complete
tour cost.

- Allocate `2^n` rows with `n` endpoint columns: `n · 2^n` dense states. Initialize every cost to
  `math.inf` and every predecessor to `None`. Give every row its own independent list.
- **Base case:** `dp[1 << j][j] = cost_matrix[0][j + 1]`. A state whose endpoint `j` is not in `mask` stays
  unreachable. The empty mask has no endpoint.
- **Transition,** for every `mask` with at least two ATMs and every endpoint `j` in `mask`:

  ```text
  previous_mask = mask ^ (1 << j)
  dp[mask][j] = min over i in previous_mask, with a finite dp[previous_mask][i],
                of dp[previous_mask][i] + cost_matrix[i + 1][j + 1]
  ```

- Each transition reads a **smaller** subset (one bit fewer), so the table can be filled in ascending
  mask order.
- Process the states in this deterministic order: **mask ascending, then endpoint `j` ascending, then
  predecessor `i` ascending**. Process only valid states, and skip unreachable predecessor costs.
- Use **strict improvement:** an equal candidate does not replace the stored value, so the first
  predecessor in this order is kept.
- Use exact integer arithmetic. Do not convert finite costs to `float`, and do not call `math.isinf` on
  arbitrary finite integers. Only unreachable states hold `math.inf`.
- Do not merge different subsets, and do not add the return-to-depot cost to a partial state.
- Retain the complete table.
- The depot-only input has no ATM and an empty table. It is handled as a separate case.

### Final selection

For the full mask, minimize the complete tour cost over the final ATM `j`:

```text
tour_cost(j) = dp[full_mask][j] + cost_matrix[j + 1][0]
```

Select the lowest total cost. Among equal total costs, select the **lowest final ATM index**.

### Reconstruction contract

- Store `predecessors[mask][j]`: the index `i` of the ATM visited just before `j`. The predecessor
  **state** is `(mask ^ (1 << j), i)`.
- Singleton base states and unreachable states have the predecessor `None`.
- Reconstruction starts at the selected final ATM of the full mask. It follows the stored predecessor,
  removes **exactly one** ATM bit per step, and stops at a singleton state. The collected ATMs are
  reversed once into forward order, and the depot is added at the beginning and at the end.
- Defensive checks reject a malformed chain: an invalid mask or endpoint argument, a missing or
  non-integer predecessor, a predecessor outside the remaining subset, a predecessor state that is
  unreachable, a singleton state that has a predecessor, and a reachable state whose endpoint is outside
  its mask. An ATM cannot appear twice, because every step removes one bit and the predecessor must
  belong to the remaining subset. That every ATM appears exactly once is verified separately by
  `check_tour` and by the independent verification.
- The checks do not prove optimality. The route cost is verified independently from the raw cost matrix.

Function responsibilities in the notebook:

| Function | Responsibility |
|---|---|
| `validate_tsp_inputs` | Raises `ValueError` for an invalid location list or cost matrix |
| `compute_held_karp_dp` | Returns the dense `dp` and `predecessors` tables |
| `select_best_endpoint` | Returns `(total_cost, endpoint_index)` from the full-mask row, adding the return cost |
| `reconstruct_partial_path` | Returns the path of one exact state, or `[]` for an unreachable state |
| `reconstruct_tour` | Returns the closed tour for a final endpoint |
| `enumerate_reference_costs`, `direct_cost`, `verify_scenario` | The independent enumeration, a raw-matrix route cost, and the comparison |

| Input | `select_best_endpoint` | `reconstruct_tour` |
|---|---|---|
| Several ATMs | The minimum tour cost and its endpoint, here `(25, 0)` | The route, here `["DEPOT", "B", "C", "D", "E", "F", "A", "DEPOT"]` |
| One ATM | `(outbound_cost + return_cost, 0)` | `["DEPOT", ATM, "DEPOT"]` |
| Depot only | `(0, None)` | `["DEPOT"]` |

### Edge case strategy

Compact, reusable fixtures cover the following:

- The depot-only input, one ATM, and two ATMs.
- Zero-cost connections, a matrix in which all costs are equal, and several optimal tours.
- Invalid identifiers, a non-square matrix, a matrix whose size does not match the locations, a non-zero
  diagonal, an asymmetric matrix, and negative, boolean, floating-point, and non-numeric costs.
- Independent mutable table rows and predecessor rows.
- The empty-mask behavior, and an endpoint that is not included in the mask.
- Invalid predecessor chains.
- The inclusion of the return-to-depot cost.
- Deterministic tie-breaking in the transitions and in the final selection.
- Input and stored-table mutation protection.

Representative fixture data is reused. The complete validation suites of earlier labs are not reproduced.

### Independent reference validation strategy

An exhaustive enumeration of visit orders validates the dense table on small inputs.

- For every length from 1 through `n`, enumerate the ordered ATM prefixes with `itertools.permutations`.
- Compute the cost of each prefix directly from the raw cost matrix, derive its mask and its last ATM, and
  record the **minimum cost of every exact (mask, last ATM) state**.
- For the full-length permutations, add the return-to-depot cost, find the global optimum, and count the
  optimal permutations.
- The oracle must not call the custom table, selection, or reconstruction functions.
- Compare the **complete** dense table, including the unreachable states.
- Verify each reconstructed tour independently: it starts and ends at the depot, every ATM appears exactly
  once, and the cost summed from the raw matrix equals the reported cost.
- Identical routes are **not** required when several optimal tours exist, except where the deterministic
  contract of the implementation is tested on purpose.

For the baseline this means 720 full permutations and 1,956 non-empty ordered prefixes. The enumeration is
a small-input oracle, not a production algorithm. It appears in Section 06, after the algorithm itself.

### Complexity contract

Notation: `n` is the number of ATMs, excluding the depot. The bounds assume constant-cost integer
arithmetic, constant-time list indexing, and constant-cost bit operations on small masks.

| Component | Time | Space |
|---|---|---|
| Input validation | O((n + 1)²) | O(1) extra |
| Dense table initialization | O(n · 2^n) | O(n · 2^n) |
| Transitions | O(n² · 2^n) | — |
| Complete Held-Karp, including predecessors | O(n² · 2^n) | O(n · 2^n) for distances and predecessors |
| Final endpoint selection | O(n) | O(1) |
| Partial path reconstruction, `L` ATMs | O(L + 1) | O(L + 1) output |
| Complete tour reconstruction | O(n + 1) | O(n + 1) output |
| Route cost with an identifier-to-index mapping (`tour_cost` builds a new mapping per call) | O(n + 1) | O(n + 1) for the mapping |
| `check_tour`, `n ≥ 2` | O(n log n), because of two sorts | O(n): a mapping and two sorted copies |
| Independent verification of one instance (`verify_scenario`) | O(n² · 2^n) for the reachable partial paths, plus O(n² log n) for the endpoint tours | O(n · 2^n) for the snapshot |
| Exhaustive enumeration of full visit orders | `n!` orders, O(n · n!) with direct cost evaluation | O(n) per order |
| Independent prefix enumeration | Σₖ P(n, k) prefixes, O(k) each, so Σₖ k · P(n, k) = O(n · n!) | Dense reference table O(n · 2^n), plus O(n) iterator and prefix storage (the prefixes are streamed) |

Notes:

- The table has `2^n` rows and `n` columns, so the storage is `O(n · 2^n)`, not `O(n)`.
- A state with `s` ATMs in the mask has `s − 1` eligible predecessors, so the eligible transitions number
  `n(n − 1)·2^(n − 2)` in total, which is 480 for `n = 6`. The loops as written test all `n` predecessor
  indices of each valid non-singleton state: 186 states times 6 indices, which is 1,116 index tests for
  `n = 6`. Both are counts that follow from the code, not measured iteration counts.
- For a complete graph with finite costs, the reachable states equal `n · 2^(n − 1)` for `n ≥ 1`,
  because each of the `2^(n − 1)` subsets that contain `j` is reachable at `j`. For `n = 6` this is 192
  of 384. The depot-only input has no ATM state and is a separate edge case.
- **Exponential growth.** Every added ATM doubles the number of subsets. The values `n · 2^n` are 384 for
  `n = 6`, 10,240 for `n = 10`, and 20,971,520 for `n = 20`. Exhaustive enumeration grows faster: `n!`
  is 720 for `n = 6` and 3,628,800 for `n = 10`.
- **Exponential, not pseudo-polynomial.** The growth comes from the number of ATMs. No numeric budget
  appears in the bound, and the integer cost values only affect the size of the numbers that are added.
  This differs from the budget-driven growth of LAB 07 and LAB 08.
- The state count is a theoretical count of allocated entries. It is **not** a measured memory
  consumption value, because the size of Python objects is not part of the model. No empirical
  performance or memory benchmark is performed.
- The oracle, the notebook assertions, and the chart are not part of the algorithm bounds.

## 8. Notebook Structure

| Section | Topic |
|---|---|
| 00 | Learning Objectives & Business Problem |
| 01 | Synthetic ATM Transportation Dataset |
| 02 | Bitmask State Modeling |
| 03 | Held-Karp Dynamic Programming |
| 04 | Optimal Tour Selection & Reconstruction |
| 05 | Tour Interpretation & Visualization |
| 06 | Independent Correctness Validation |
| 07 | Complexity & Exponential State Space Growth |
| 08 | Engineering Decision |

Notebook path: `labs/lab09/lab09_atm_cash_replenishment.ipynb`.

Target size: 30 cells in total, about 15 Markdown and 15 code cells, with **35 cells as the maximum**.
The notebook contains three short Markdown-only student exercises and one static visualization of the
optimized tour. The costs violate the triangle inequality, so they are not map distances, and the chart is a
schematic layout, not a map. The notebook must read as a completed classroom deliverable and must **not**
contain development-stage language.

**Code budget (original planning targets, not measurements).** The actual budget history and the final
line count are documented in "Final notebook and code budget" below. Lines are physical source lines, and
comments and blank lines are counted. The core algorithm and the oracle are budgeted apart from the
supporting validation code.

| Stage | Core / oracle | Support & validation | Total |
|---|---:|---:|---:|
| 02 | 55 | 165 | 220 |
| 03 | 40 | 85 | 125 |
| 04 | 70 | 70 | 140 |
| 05 | 35 | 75 | 110 |
| 06 | 0 | 35 | 35 |
| **Planned total** | 200 | 430 | **630** |

- The original code target is 550–650 lines. The planned total is 630 lines.
- The general planning upper limit is 750 lines, so **120 lines are reserved**. Reserved capacity is not
  used automatically.
- Prefer code cells under 60 lines, and report any code cell above 80 lines.
- Keep the core algorithm compact. The fixture and validation infrastructure is a prepared classroom
  demonstration.
- Readability takes priority over meeting a line limit. Compressed formatting is not an acceptable way to
  reach the budget.
- **Budget gate.** Before a stage modifies the notebook, its candidate code is prepared outside the
  repository and its physical lines are counted. If the stage budget is exceeded, the stage stops before
  modifying the repository and requests approval.

### Final notebook and code budget

The completed notebook has **30 cells**: 15 Markdown cells and 15 code cells, within the maximum of 35.
It contains three Markdown-only student exercises (Sections 03, 04, and 05) and one static schematic
visualization (Section 05).

**The original code target of 550–650 lines was not achieved.** The notebook has **684 physical code
lines**, including comments and blank lines. Stages 04 and 05 stopped before modifying the notebook, reported
the required exception, and continued only after approval. The approved exceptions are listed below. They do
not meet the original target. They document the actual budget, which stays within the planning upper limit
of 750 lines.

| Stage | Description | Planned | Approved | Actual | Core / oracle | Support |
|---|---|---:|---:|---:|---:|---:|
| 02 | Dataset, validation, bitmask modeling | 220 | 220 | 220 | 40 | 180 |
| 03 | Held-Karp dynamic programming | 125 | 125 | 112 | 31 | 81 |
| 04 | Selection, reconstruction, visualization | 140 | 186 | 185 | 73 | 112 |
| 05 | Independent validation | 110 | 133 | 133 | 33 | 100 |
| 06 | Final checkpoint | 35 | 35 | 34 | 0 | 34 |
| **Total** | | **630** | | **684** | **177** | **507** |

- The original target was 550–650 lines, the original projected allocation was 630 lines, and the general
  planning upper limit was 750 lines, which left **120 lines** of reserved capacity. The actual total
  uses 54 of them. **66 lines** remain unallocated. Reserved capacity was never used automatically.
- The actual physical code lines per code cell, in notebook order, are 26, 35, 27, 72, 60, 31, 41, 40, 73,
  82, 30, 33, 76, 24, and 34.
- Only Cell 17 (baseline results, fixtures, and defensive checks) exceeds 80 lines, with 82 lines. It is an
  approved instructional density exception and a prepared demonstration, not a live-coding component. The
  cells with 72 (ground truth), 73 (selection and reconstruction), and 76 lines (independent verification)
  exceed the preferred 60 lines.

### Running the notebook

Run the notebook from the repository root with the project environment installed
(`uv sync`):

```text
uv run jupyter lab labs/lab09/lab09_atm_cash_replenishment.ipynb
```

To execute it from a clean kernel without changing the repository, check that the lock file is current and
write the executed copy outside the repository:

```text
uv lock --check
uv run --locked --no-sync jupyter nbconvert --to notebook --execute labs/lab09/lab09_atm_cash_replenishment.ipynb --output lab09_final_verified.ipynb --output-dir <a temporary directory outside the repository>
```

Run the cells from top to bottom ("Restart & Run All"); later cells reuse earlier variables. The
committed notebook keeps its outputs cleared.

## 9. Scope Constraints

- ~30-minute guided implementation, led by the instructor, with a 40-minute planning upper limit (target
  durations only; not verified).
- Participants are not expected to write all code from scratch.
- Small static synthetic dataset (one depot, six ATMs), plus tiny fixtures for edge cases.
- Three short Markdown-only student exercises and one static visualization.
- Basic assertion-based correctness validation and concise complexity analysis.
- Independent execution from a clean kernel; no dependency on previous LABs.
- No new dependencies, and no new architecture, design patterns, or class hierarchies.
- One vehicle, one depot, and one visit per ATM.

### Instructional design review

The 30-minute and 40-minute durations are planning targets. **No classroom duration has been measured.**

- **Largest code cells:** Cell 17 (82 lines, approved exception), Cell 23 (76), Cell 16 (73), and Cell 7
  (72). These four exceed 60 lines. They are prepared material or contain several functions.
- **Live or guided coding.** Bitmask membership and subset removal (Cell 5), `compute_held_karp_dp`
  (Cell 10, 31 lines), `select_best_endpoint` (the first function of Cell 16), and the predecessor
  traversal at the core of `reconstruct_partial_path`.
- **Prepared demonstrations.** Input validation, the ground truth constants, the fixture infrastructure, the
  defensive reconstruction checks, `check_tour`, the schematic visualization, the independent permutation
  oracle, the independent verification, and the final checkpoint.
- **Classroom bottlenecks.** Cell 16 holds three functions. Cell 17 and Cell 23 are dense and should be
  shown, not typed. The state definition and the recurrence of Sections 02 and 03 carry the most new ideas.
- **Cognitive load.** Participants who are new to bitmasks meet shifts, membership tests, OR, XOR, and
  AND-NOT at once, and XOR toggles a bit while AND-NOT only clears it. The mask table of Section 02 and
  Exercise 1 are the support for this.
- **Why separate algorithm from validation.** The learning goal is the recurrence and the reconstruction.
  The validation infrastructure builds trust in the result, but typing it would consume the time that the
  algorithm needs. The notebook therefore keeps the algorithm cells short and presents the infrastructure
  as prepared material.

## 10. Out of Scope

- Real ATM data or locations
- Actual cash replenishment operations
- Vehicle Routing Problem implementation
- Multiple vehicles or depots
- Vehicle capacity
- Cash demand optimization
- Time windows
- Actual security constraints
- Asymmetric transportation costs
- Missing connections
- Negative costs
- Greedy algorithm implementation
- Genetic algorithms
- Ant colony optimization
- Branch and bound
- Approximation algorithms
- External routing APIs
- Real maps
- Production benchmarking
- Additional dependencies

## 11. Acceptance Criteria

Finite integer costs are compared exactly. Unreachable states use `math.inf` consistently. The criteria
were evaluated against the completed notebook. The results are listed after the table.

| # | Criterion | Validation method |
|---|---|---|
| AC-1 | Invalid identifiers and matrix inputs raise `ValueError` | Assert `ValueError` for an empty or non-list location list, a first location other than `DEPOT`, blank, duplicate, or non-string identifiers, a non-list or non-square matrix, a matrix size that does not match the locations, a non-zero diagonal, an asymmetric matrix, and negative, boolean, floating-point, or non-numeric costs |
| AC-2 | The structural dataset ground truth matches the approved values | Assert 7 locations, 6 ATMs, one depot, a 7 × 7 matrix, 21 undirected connections, 42 off-diagonal entries, a unique edge cost sum of 126, and a matrix sum of 252 |
| AC-3 | The ATM index and bitmask mappings are deterministic | Assert the masks 1, 2, 4, 8, 16, 32, the full mask 63, ATM index `j` at matrix index `j + 1`, and that the depot has no bit |
| AC-4 | Dense table initialization, the singleton base states, and the mutable-row independence are correct | Assert 64 rows of 6 columns, `math.inf` and `None` outside the base states, the base costs `cost_matrix[0][j + 1]`, an empty mask without an endpoint, and no list shared between rows |
| AC-5 | Every transition removes exactly one endpoint bit and reads a valid smaller subset | Assert for every filled state that the stored predecessor belongs to `mask ^ (1 << j)`, that the predecessor state is reachable, and the fixtures for the empty mask and an endpoint outside the mask |
| AC-6 | All baseline exact subset-and-endpoint state costs match the independent oracle | Exact comparison of all 384 states (192 reachable, 192 unreachable, per subset size `[6, 30, 60, 60, 30, 6]`), including the eight listed states |
| AC-7 | The final endpoint costs and the optimal tour cost match the ground truth | Exact comparison of the six partial costs, the six return costs, the six totals, and the optimum 25 |
| AC-8 | Reconstructed tours start and finish at `DEPOT`, visit each ATM exactly once, and match independent costs | Assert the end points, that every ATM appears once, and a cost summed from the raw matrix equal to the reported cost, for the baseline and the fixtures |
| AC-9 | The depot-only and single-ATM edge cases are correct | Assert `(0, ["DEPOT"])` and `(outbound + return, ["DEPOT", ATM, "DEPOT"])` |
| AC-10 | Equal-cost transitions and the final endpoint selection are deterministic | Assert the predecessor `B` of `dp[7][0]`, the selected endpoint `A` for the tie between `A` and `B`, and the selected tour `DEPOT → B → C → D → E → F → A → DEPOT` |
| AC-11 | Zero-cost edges and multiple optimal tours are handled correctly | Assert fixtures with zero-cost connections, with all costs equal, and with several optimal tours, and the two optimal permutations of the baseline |
| AC-12 | Independent permutation enumeration validates the exact states and the complete optimum | Compare the complete dense table with the enumeration on the baseline and on the fixtures (720 permutations and 1,956 prefixes on the baseline), the optimum 25, and the count of 2 optimal permutations |
| AC-13 | Raw inputs and stored baseline tables remain unchanged | Compare deep copies before and after every operation |
| AC-14 | The notebook executes independently from a clean kernel | Clean-kernel execution with `jupyter nbconvert --execute`, without imports of earlier notebooks |
| AC-15 | The notebook satisfies the approved instructional scope, cell count, and code budget | Cell counts within the Section 8 targets, three exercises, one visualization, code lines within the approved budget of Section 8, and no Section 10 items present |

### Final validation results

Every criterion was evaluated against the completed notebook with Restart & Run All equivalents (a clean
namespace and a clean kernel). The evidence names the notebook cell that provides it (cells are numbered
from 0).

| # | Status | Evidence |
|---|---|---|
| AC-1 | PASS | Cells 8 and 13: 19 invalid inputs raised `ValueError` with the expected message, and 5 of them were also rejected by `compute_held_karp_dp` |
| AC-2 | PASS | Cells 7 and 29: 7 locations, 6 ATMs, a 7 × 7 matrix, 21 connections, 42 entries, sums 126 and 252 |
| AC-3 | PASS | Cell 5: masks 1, 2, 4, 8, 16, 32, full mask 63, and the ATM-to-index mapping, with no bit for the depot |
| AC-4 | PASS | Cells 12 and 13: 64 rows of 6 entries, an all-`math.inf` and all-`None` empty mask, base costs, unreachable states, and no list shared between rows |
| AC-5 | PASS | Cells 12 and 17: every reachable predecessor belongs to `mask ^ (1 << j)` and realizes the cost, plus the empty-mask and absent-endpoint states and the rejected malformed chains |
| AC-6 | PASS | Cell 23: all 384 states equal the enumeration (192 reachable, 192 unreachable, per size `[6, 30, 60, 60, 30, 6]`), including the eight listed states |
| AC-7 | PASS | Cells 17, 23, and 29: the six partial, return, and total costs, and the optimum 25 |
| AC-8 | PASS | Cells 17 and 23: endpoints, each ATM once, and costs summed independently from the raw matrix, for the baseline and the fixtures |
| AC-9 | PASS | Cells 17 and 24: depot only gives `(0, None)` and `["DEPOT"]`, and a single ATM gives cost 8 and `["DEPOT", "A", "DEPOT"]` |
| AC-10 | PASS | Cells 12, 17, and 23: predecessor `B` of `dp[7][0]`, endpoint `A` for the tie, and the selected tour |
| AC-11 | PASS | Cells 13, 17, 24, and 29: zero-cost fixtures, the all-equal fixture with 6 optimal permutations, and the 2 optimal permutations of the baseline |
| AC-12 | PASS | Cells 22 to 24: 8 enumeration runs, 442 exact-state comparisons, and the baseline counts 1,956 and 720 |
| AC-13 | PASS | Cells 8, 12, 13, 17, 23, 24, and 29: deep-copy snapshots of the inputs, the baseline tables, and the fixtures, taken before the checks |
| AC-14 | PASS | `jupyter nbconvert --execute` from a clean kernel, directly and through `uv run --locked --no-sync`, with no earlier-notebook imports |
| AC-15 | PASS with approved exceptions | 30 cells (15 Markdown, 15 code), three exercises, one schematic visualization, no Section 10 items implemented. The code budget is 684 lines. The original 550–650 target was not achieved |

**Independent validation metrics.** These are different counts and must not be added into one test total.

| Metric | Baseline | Fixtures | Combined |
|---|---:|---:|---:|
| Oracle executions | 1 | 7 | 8 |
| Dense exact-state comparisons | 384 | 58 | 442 |
| Reachable states | 192 | 29 | 221 |
| Unreachable states | 192 | 29 | 221 |
| Independently validated partial paths | 192 | 29 | 221 |
| ATM endpoint tour comparisons | 6 | 12 | 18 |
| Enumerated ordered prefixes | 1,956 | 32 | 1,988 |
| Enumerated complete permutations | 720 | 16 | 736 |
| Final optimum comparisons | 1 | 7 | 8 |

The validated partial paths equal the reachable states because every reachable state is checked. The
complete permutations are the full-length prefixes, so the two enumeration counts overlap. The depot-only
fixture has no endpoint state, but it has one complete permutation (the empty visit sequence).

AC-15 is documented separately: the code budget exceeds the original plan through approved stage
exceptions, listed under "Final notebook and code budget" in Section 8. The schematic figure was inspected
as a PNG. The rendering of the notebook in JupyterLab or in the exported HTML, and the appearance of the
mathematical notation, were **not** inspected.

## 12. Development Roadmap

| Stage | Description | Status |
|---|---|---|
| Stage 01 | Business Problem & Scope | Completed |
| Stage 02 | Synthetic Dataset & Bitmask Modeling | Completed |
| Stage 03 | Held-Karp Dynamic Programming | Completed |
| Stage 04 | Optimal Tour Selection, Reconstruction & Visualization | Completed |
| Stage 05 | Independent Correctness Validation & Complexity | Completed |
| Stage 06 | Engineering Decision & Final Validation | Completed |

Each stage requires approval before the next begins.

## 13. Expected Learning Outcomes

Participants will be able to:

- Explain why the nearest-neighbor rule can miss the minimum-cost tour, using the baseline comparison of
  31 against 25.
- Represent a set of ATMs as a bitmask and use shifts, membership tests, OR, and bit removal correctly.
- Define `dp[mask][j]` as a partial path cost and explain why the depot does not consume a bit.
- Write and trace the Held-Karp recurrence, including its base case, its smaller-subset reads, and strict
  improvement.
- Add the return-to-depot cost during the final selection, and explain why it is not part of a partial
  state.
- Rebuild a tour through predecessor indices by removing one bit per step, and verify that every ATM
  appears exactly once.
- Explain the deterministic tie-breaking of the transitions and of the final endpoint selection, and why
  it does not guarantee the lexicographically smallest route.
- Handle the depot-only and single-ATM inputs.
- Verify a dense table with an independent permutation enumeration, including the unreachable states.
- State the complexity of each phase, including the `O(n² · 2^n)` time and `O(n · 2^n)` storage, and
  contrast it with the `n!` growth of exhaustive enumeration.
- Explain why this model is a simplified TSP and which real VRP constraints are outside it.
- Treat the results as synthetic educational values, not real transportation costs.
