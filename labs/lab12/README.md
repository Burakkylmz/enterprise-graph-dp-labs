# LAB 12 — Enterprise Capstone Payment Routing

## 1. Overview

| Item | Value |
|---|---|
| Lab | 12 |
| Title | Enterprise Capstone Payment Routing |
| Session | Day 03 — Session 12 |
| Topic | Rule-Based Eligibility, Algorithm Selection, Constrained Optimization, and Explainable Routing Decisions |
| Language | Python 3.12 |
| Format | Jupyter Notebook, instructor-led |
| Notebook | `labs/lab12/lab12_enterprise_capstone_payment_routing.ipynb` |
| Target Hands-on Duration | ~30 minutes, with a 40-minute planning upper limit; an unverified planning target, not yet validated in a real classroom |
| Data | Fully synthetic |

This is the capstone of the three-day course. A bank receives **payment requests**, and for every request the
system must decide how, or whether, the payment can be routed through a small synthetic payment network.
Participants combine five ideas that earlier labs taught one at a time:

1. **Business-rule filtering.** A payment channel must be enabled, and its per-transaction maximum amount must
   cover the requested amount. Rules run **before** any routing algorithm.
2. **Baseline routing.** A binary-heap Dijkstra variant finds the globally best route under the lexicographic
   objective *(total cost, total hops, total risk)*.
3. **Algorithm selection.** If the baseline already satisfies the request's hop and risk budgets, it is
   accepted directly. Only otherwise does the engine run the more expensive constrained search.
4. **Constrained optimization.** An exact-hop, exact-risk dynamic program finds the cheapest route within both
   budgets.
5. **Decision explanation and independent validation.** Every request ends in one of four statuses with a
   deterministic explanation, and an independent exhaustive reference confirms the results.

The lab is **independent** of LAB 01 through LAB 11: the notebook imports nothing from earlier notebooks. It
is an educational routing and decision exercise, **not a production payment routing engine**.

### How LAB 12 differs from earlier labs

| Aspect | LAB 06 | LAB 08 | LAB 11 | **LAB 12** |
|---|---|---|---|---|
| Central question | Cheapest route per vertex | Cheapest route within a hop and a risk budget | How do implementations behave when measured? | Which routing decision does a payment request deserve, and why? |
| Input | One graph and one source | One graph, one budget pair | Six generated graphs | One network and **six different payment requests** |
| Business rules | None | None | None | Channel availability and per-edge maximum amount, evaluated per request |
| Algorithms | Dijkstra, Bellman-Ford | Exact-state DP only | BFS, Dijkstra, Bellman-Ford (benchmarked) | **Lexicographic Dijkstra and exact-state DP, selected by a documented policy** |
| Objective | Scalar cost | Cost, then hops, then risk inside the DP | Distances (correctness before timing) | Cost, then hops, then risk, for both algorithms |
| Output | Distances and a route | A route for one budget pair | Runtime and memory samples | A **decision record** with a status, route metrics, a constraint premium, and an explanation |
| Rejection | Unreachable target | Infeasible budget pair | Not applicable | Two distinct rejection statuses with different meanings |
| Validation | NetworkX reference | Bounded walk enumeration | NetworkX reference | Bounded walk enumeration and simple-path enumeration derived from raw data |
| Measurement | None | None | Runtime and memory | **None.** The lab reports algorithm-dispatch counts, not timings |

**LAB 12 is not LAB 08 on another dataset.** LAB 08 starts after the question "which budget pair?" has been
asked, and it always runs the dynamic program. LAB 12 adds what surrounds the algorithm in a real decision
flow: validated requests, business rules that change the graph for each request, a cheap baseline that decides
whether the expensive search is needed at all, two rejection reasons that must not be confused, and an
explanation that a reviewer can read. LAB 07 introduced the exact-hop state that LAB 08 extended with risk. LAB 11's measurement methodology is
**not repeated**. Its discipline is
reused: nothing is trusted before an independent reference agrees.

## 2. Business Problem

A bank routes interbank payments through correspondent banks, clearing banks, and settlement providers. Each
directed edge of the network is a **payment channel** with a synthetic integer routing cost, a synthetic
integer risk score, a **maximum transaction amount**, and an availability flag.

For every payment request, the bank must select a **minimum-cost route** that satisfies all of the following:

- **Payment channel availability.** Every edge of the route is enabled.
- **Maximum transaction amount.** The requested amount does not exceed the maximum amount of any edge of the
  route.
- **Maximum hop count.** The route uses at most `max_hops` edges.
- **Maximum cumulative risk.** The risk scores along the route add up to at most `max_risk`.

The first two conditions are **business rules** about single edges. They decide which edges exist for this
request. The last two are **route budgets**. They limit the whole route. All four are hard constraints.

The system must also **explain** why a request was accepted as it is, optimized under its budgets, or
rejected. A rejection is only useful when the reason is clear.

The lab answers the following questions:

- Which channels may carry this payment at all, and why were the others excluded?
- What is the cheapest route when the budgets are ignored, and does it already satisfy them?
- When must the engine run a constrained search, and when may it skip it?
- What does it cost, in routing cost, to satisfy the budgets (the **constraint premium**)?
- What is the difference between "no eligible route" and "no feasible route"?
- How does a reviewer know that the engine's answer is correct?

### Cost, risk, and amount model

All costs, risks, and amounts are **synthetic**. Costs are strictly positive integers. Risks are non-negative
integers. **Risk is an additive, non-negative teaching metric.** It is **not** a fraud probability, **not** a
financial risk model, and **not** a regulatory decision. A maximum amount is a per-transaction limit of one
channel, **not** an account balance or a liquidity position.

### The four possible outcomes

| Status | Meaning |
|---|---|
| `BASELINE_ACCEPTED` | The globally optimal eligible route already satisfies both budgets |
| `CONSTRAINED_ROUTE_FOUND` | The optimal eligible route violates a budget, and a more expensive route satisfies both |
| `NO_ELIGIBLE_ROUTE` | After business rules, the destination cannot be reached at all |
| `NO_FEASIBLE_ROUTE` | The destination is reachable, but no route satisfies both budgets |

### Assumptions

- The network, its edge attributes, and every request are fixed during one routing decision.
- Edge costs and risks are additive and independent of the amount.
- Each request is decided on its own. No capacity is consumed by an accepted payment.
- No payment is executed.

This is an **educational routing and decision exercise**, not a production payment system.

## 3. Learning Objectives

After this lab, participants can:

- Validate a payment request strictly, and explain why invalid requests raise `ValueError` before any routing.
- Apply business rules to build a request-specific eligible graph, preserve every vertex, and record a
  deterministic reason for every excluded edge.
- Explain why the amount rule keeps an edge whose maximum equals the requested amount.
- Implement Dijkstra with a binary heap over **lexicographic labels** `(cost, hops, risk)`, and explain why
  strictly positive costs make the label-setting argument valid.
- Explain why the baseline does not enforce the hop and risk budgets, and why accepting it when it satisfies
  both budgets is mathematically valid.
- Explain why scalar-cost Dijkstra alone is insufficient for a hop-and-risk-constrained optimum, and why the
  state must contain the hops used and the risk consumed.
- Fill an exact-hop, exact-risk dynamic programming table `dp[k][r][v]`, keep predecessor states, and select
  the destination state by cost, then hops, then risk.
- Apply the four-status decision policy, and explain the difference between `NO_ELIGIBLE_ROUTE` and
  `NO_FEASIBLE_ROUTE`.
- Calculate and interpret the constraint premium without comparing against a route that business rules
  excluded.
- Validate every decision against an independent exhaustive reference built from raw data.
- State the time and storage complexity of each phase, and explain why the dynamic program is
  pseudo-polynomial in the risk budget.
- Use algorithm-dispatch counts, not unmeasured speed claims, as engineering evidence.

## 4. Prerequisites

- Python basics: functions, lists, dictionaries, tuples, sets, and sorting.
- Dijkstra's algorithm with `heapq` and stale-entry skipping from LAB 06 and LAB 11.
- Exact-hop dynamic programming from LAB 07, and the hop-and-risk state `(k, r, v)` from LAB 08.
- Independent verification before measurement or interpretation, from LAB 11.
- Environment: Python 3.12, JupyterLab, and Matplotlib, already defined in `pyproject.toml`.
- Standard library modules: `copy`, `heapq`, `itertools`, and `math`.
- No dependency changes are required.

NetworkX is **not** needed. The independent reference is an exhaustive enumeration written directly over the
raw edge records. The notebook does not import any earlier notebook.

## 5. Synthetic Dataset Contract

### Vertices

Six vertices with unique identifiers, in canonical (sorted) order:

`A`, `B`, `C`, `D`, `E`, `F`

All vertices are synthetic institutions. They carry no names and no real-world meaning.

### Directed edge records

Exactly twelve directed edges. Each record is a payment channel.

| Source | Target | Cost | Risk | Max Amount | Enabled |
|---|---|---:|---:|---:|---|
| A | B | 2 | 3 | 10000 | True |
| B | C | 2 | 3 | 10000 | True |
| C | F | 2 | 3 | 10000 | True |
| A | D | 4 | 1 | 5000 | True |
| D | F | 5 | 1 | 5000 | True |
| A | E | 3 | 1 | 20000 | True |
| E | F | 9 | 1 | 20000 | True |
| B | F | 7 | 1 | 10000 | True |
| A | F | 1 | 0 | 50000 | False |
| C | D | 2 | 1 | 10000 | True |
| E | D | 2 | 1 | 20000 | True |
| D | B | 2 | 1 | 10000 | True |

Raw data representations:

- `vertices: list[str]`.
- `edges: list[dict]` with the required fields `source`, `target`, `cost`, `risk`, `max_amount`, and
  `enabled`.

Unknown additional fields may be ignored. Original datasets must remain unchanged by every operation. The edge
field `target` is the head of a channel. It is not the same concept as the request field `destination`, which
is the final vertex of the payment.

### Expected network structure

| Property | Value |
|---|---|
| Vertices | 6 |
| Directed edges | 12 |
| Enabled edges | 11 |
| Disabled edges | 1 (`A → F`, the cheapest channel in the network) |
| Total edge cost | 41 |
| Total edge risk | 17 |
| Vertex with no incoming edge | `A` |
| Vertex with no outgoing edge | `F` |
| Edges that enter `F` | 5 |

The network contains a directed cycle: `B → C → D → B` (cost 6, risk 5). Cycles are allowed. Because every
cost is strictly positive, a cycle can never improve a route.

### Payment request records

A request is a dictionary with exactly the **required** fields below. Unknown additional fields may be
ignored.

| Field | Type | Meaning |
|---|---|---|
| `request_id` | `str` | Unique, non-blank identifier |
| `source` | `str` | Origin vertex |
| `destination` | `str` | Final vertex, different from `source` |
| `amount` | `int` | Requested amount, strictly positive |
| `max_hops` | `int` | Maximum number of edges, from 1 to 5 |
| `max_risk` | `int` | Maximum cumulative risk, from 0 to 12 |

The baseline source is `A` and the baseline destination is `F`. The six requests:

| Request | Source | Destination | Amount | Max Hops | Max Risk |
|---|---|---|---:|---:|---:|
| PAY-001 | A | F | 1000 | 3 | 9 |
| PAY-002 | A | F | 1000 | 2 | 4 |
| PAY-003 | A | F | 8000 | 2 | 2 |
| PAY-004 | A | F | 15000 | 2 | 2 |
| PAY-005 | A | F | 1000 | 1 | 10 |
| PAY-006 | A | F | 25000 | 3 | 10 |

### Input validation contract

Invalid inputs raise `ValueError`, and the original datasets remain unchanged.

| Input | Rule |
|---|---|
| Vertex list | Non-empty list of non-blank strings, unique and case-sensitive |
| Edge records | List of dictionaries with all six required fields |
| Edge endpoints | Non-blank strings that reference existing vertices |
| Duplicate directed edges | Rejected (a repeated `(source, target)` pair) |
| Self-loops | Rejected |
| Opposite-direction edges | Allowed |
| `cost` | `type(value) is int` and `value > 0` |
| `risk` | `type(value) is int` and `value >= 0` |
| `max_amount` | `type(value) is int` and `value > 0` |
| `enabled` | `type(value) is bool` |
| `request_id` | Non-blank string; unique within a batch of requests |
| `source`, `destination` | Strings that identify existing vertices, and **not identical** |
| `amount` | `type(value) is int` and `value > 0` |
| `max_hops` | `type(value) is int` and `1 <= value <= 5` |
| `max_risk` | `type(value) is int` and `0 <= value <= 12` |

`bool`, `float`, string, and `None` values are rejected for every numeric field.

**Deliberate classroom resource limits.** The ranges `max_hops` from 1 to 5 and `max_risk` from 0 to 12 exist
so that the dense dynamic program stays small enough to read: at most `(5 + 1)(12 + 1) × 6 = 468` states per
request. They are **not banking policy**. The network has six vertices, so a simple route has at most five
edges, and the largest risk of any simple route from `A` to `F` (for the amount 1000) is 9.

### Independent ground truth (checked outside the repository)

Before this contract was written, three separate computations were run in a scratchpad and compared:

1. A **bounded exhaustive walk enumeration** that derives edge eligibility inline from the raw records.
2. An **exhaustive simple-path enumeration** for the unconstrained baseline.
3. A scratch implementation of the planned lexicographic Dijkstra and the dense dynamic program.

The three agree on all six requests. In addition, the dynamic program and the walk enumeration agree on all
780 combinations of twelve amounts (1000, 5000, 5001, 8000, 10000, 10001, 15000, 20000, 20001, 25000, 50000,
and 50001), every `max_hops` from 1 to 5, and every `max_risk` from 0 to 12.

These were **one-off external scratchpad computations** and are **not** part of the repository. The notebook does
**not** rerun the 780-combination experiment. The notebook re-verifies only its own, smaller set of cases: six
baseline requests, nine focused routing fixtures, five additional boundary requests, and the amount boundaries
of the dataset contract. See the evidence classes in Section 11.

**Eligible simple routes from `A` to `F` for an amount of 1000.** Every enabled edge is eligible, and ten simple
routes exist. They are sorted by the objective `(cost, hops, risk)`.

| Route | Cost | Hops | Risk |
|---|---:|---:|---:|
| `A → B → C → F` | 6 | 3 | 9 |
| `A → D → F` | 9 | 2 | 2 |
| `A → B → F` | 9 | 2 | 4 |
| `A → E → D → F` | 10 | 3 | 3 |
| `A → D → B → C → F` | 10 | 4 | 8 |
| `A → B → C → D → F` | 11 | 4 | 8 |
| `A → E → D → B → C → F` | 11 | 5 | 9 |
| `A → E → F` | 12 | 2 | 2 |
| `A → D → B → F` | 13 | 3 | 3 |
| `A → E → D → B → F` | 14 | 4 | 4 |

- The disabled edge `A → F` (cost 1, risk 0) would be the cheapest route by far. It must never appear.
- Costs 9, 10, and 11 each have **two** routes. The two routes of cost 9 have equal hops and different risks.
  The routes of cost 10 and cost 11 have different hop counts.
- No two eligible simple routes share the same full objective `(cost, hops, risk)` in this dataset. A fixture
  for several equally optimal routes therefore needs a compact synthetic graph.

**Eligible edges for the six requests.**

| Request | Amount | Eligible edges | Excluded edges and reasons |
|---|---:|---:|---|
| PAY-001, PAY-002, PAY-005 | 1000 | 11 | `A → F` (`DISABLED`) |
| PAY-003 | 8000 | 9 | `A → D` and `D → F` (`AMOUNT_EXCEEDS_MAX`), `A → F` (`DISABLED`) |
| PAY-004 | 15000 | 3 | Eight edges (`AMOUNT_EXCEEDS_MAX`) and `A → F` (`DISABLED`). The eligible edges are `A → E`, `E → D`, and `E → F` |
| PAY-006 | 25000 | 0 | Eleven edges (`AMOUNT_EXCEEDS_MAX`) and `A → F` (`DISABLED`) |

## 6. Graph Modeling Contract

A simple directed graph with strictly positive integer costs, non-negative integer risks, positive integer
maximum amounts, and Boolean availability flags: no self-loops and no duplicate directed edges.

The implementation uses the following representations. They replace the earlier planned tuple layouts.

| Representation | Type | Purpose |
|---|---|---|
| Vertex list | `list[str]` | Every vertex in sorted order, including vertices that lose all their edges for a request |
| Raw edge records | `list[dict]` | The six edge fields. Never mutated. The eligibility filter returns **copies** |
| Neighbor record | `tuple[str, int, int, int, bool]` | **Five** immutable fields: `(target, cost, risk, max_amount, enabled)` |
| Adjacency | `dict[str, tuple[Neighbor, ...]]` | Every vertex is a key, and each tuple holds its outgoing neighbors in canonical order (by target) |
| Eligible edge records | `list[dict]` | Per request: copies of the eligible edge records in canonical order. Used by the dynamic program and, through the same builder, to derive the eligible adjacency used by Dijkstra |
| Excluded edge evidence | `list[tuple[str, str, int, int, int, bool, tuple[str, ...]]]` | Per request: the six edge fields and the tuple of reason codes, in canonical order |
| Route | `tuple[str, ...]` | A route is a **tuple of vertices**, never a list of edges |

Requirements:

- Vertices are sorted lexicographically, and canonical edges are sorted by source, then target.
- The eligible graph keeps **every** original vertex, including isolated vertices and sinks. For `PAY-006`
  all six vertices remain, and no edge does.
- The eligible edge list and the eligible adjacency describe **the same** eligible edge set.
- Directed edge semantics are preserved.
- The original vertex list, edge records, and request records are never mutated.
- **Validation and construction are separate functions.** `validate_payment_network` checks the raw records, and
  `build_adjacency` assumes valid input and does not check it. The same builder is reused for each request's
  eligible edge records, so no second construction function exists. The complete structural validation
  infrastructure of earlier labs is not reproduced.
- Per-request eligible structures are derived data. They are not stored beyond the stored result collections.

## 7. Algorithm Selection

### Why two algorithms

A scalar shortest path is cheap, and a constrained search is expensive. The decision engine runs the cheap
algorithm first, and runs the expensive one only when the cheap answer is not good enough.

| Algorithm | Role | When it runs |
|---|---|---|
| Lexicographic Dijkstra | Baseline: the globally best eligible route under the objective | For every valid request |
| Exact-hop, exact-risk dynamic program | Constrained search within `max_hops` and `max_risk` | Only when a baseline route exists and violates a budget |

No other constrained-routing algorithm is part of this lab.

### Optimization objective

Routes are compared by **lexicographic minimization** of the vector:

1. Total cost.
2. Total hops.
3. Total cumulative risk.

Every selected route must also satisfy `hops <= max_hops` and `risk <= max_risk`. Risk is **not** a weighted
part of the cost. The notebook never trades cost against risk and never computes a combined score.

When several routes have the same full objective, a deterministic processing order and **strict improvement**
decide which one is returned. The notebook does **not** claim that the returned route is the lexicographically
smallest sequence of vertices. Correctness means a valid, reconstructable route whose objective equals the
optimal objective. **Identical paths are not required** when several equally optimal routes exist.

### Business-rule filtering contract

For each valid request, build an eligible directed graph before either algorithm runs.

An edge is **eligible** if and only if:

- `enabled` is `True`, and
- `request amount <= edge max_amount`.

An edge whose maximum equals the requested amount **remains eligible**.

| Reason code | Meaning |
|---|---|
| `DISABLED` | `enabled` is `False` |
| `AMOUNT_EXCEEDS_MAX` | The requested amount is larger than the edge's `max_amount` |

**Reason-reporting policy.** An excluded edge reports **every** reason that applies, in the fixed order
`DISABLED`, then `AMOUNT_EXCEEDS_MAX`. An edge that violates both conditions therefore carries two reasons.
Excluded edges are listed in canonical edge order. The reason of an excluded edge never depends on the other
edges or on the algorithm.

Other rules of this stage:

- All original vertices are preserved, including isolated vertices.
- The original data is not changed.
- Both algorithms and the independent oracle apply the **same eligibility policy**. The oracle derives
  eligibility from the **raw edge records**. It does not trust the filtered representations of the notebook.
- A disabled edge is never used, however cheap it is, and its cost is never used as a reference cost.

### Baseline routing: lexicographic Dijkstra

Selected: Dijkstra with a `heapq` binary heap on the eligible graph.

- A **label** is the triple `(total_cost, total_hops, total_risk)`. Labels are compared lexicographically.
- Heap entries are `(total_cost, total_hops, total_risk, vertex)`, so equal labels are ordered by vertex
  identifier.
- Adding an edge adds the vector `(cost, 1, risk)`. Eligible adjacency is processed in canonical order.
- A label replaces the stored one only on a **strict lexicographic improvement**. The predecessor vertex is
  stored at the same time.
- Duplicate heap entries are allowed. A popped entry that differs from the current label of its vertex is
  **stale** and is skipped.
- The search computes labels for every reachable vertex and the route is reconstructed from the predecessors.
- The baseline does **not** enforce `max_hops` or `max_risk` during optimization. The constraints are
  evaluated afterward.
- If the destination has no label, the decision is `NO_ELIGIBLE_ROUTE`, and the constrained dynamic program is
  **not** executed.

**Why label-setting is valid.** Labels add componentwise, and lexicographic order is compatible with addition:
if one label is smaller than another, it stays smaller after adding the same vector. Every edge vector
`(cost, 1, risk)` has a strictly positive first component, because costs are strictly positive. Extending a
route therefore always makes its label strictly larger, so the smallest tentative label in the heap can never
be improved later and is final. The non-negative hop and risk components also mean that no component ever
decreases along a route.

**Why the optimal baseline route is simple.** A route that repeats a vertex contains a cycle. Removing the
cycle strictly lowers the total cost, because every cost is strictly positive, and it does not raise hops or
risk. The lexicographic optimum therefore never contains a cycle, and an exhaustive enumeration of **simple
paths** is a valid independent reference for the baseline.

### Algorithm selection policy and the baseline shortcut

The shortcut is valid under the shared objective ordering. Let `F` be the set of eligible routes that satisfy
both budgets, and let `S` be the set of all eligible routes, so `F ⊆ S`. The baseline route `b` is the minimum
of `S` under the objective. If `b` itself belongs to `F`, then `b` is also the minimum of `F`, because `F` is a
subset of `S`. The constrained search could not find anything better, so it is **bypassed**.

If `b` violates a budget, then `b ∉ F`, and the constrained search must run. Any route of `F` has a strictly
larger objective than `b`, because a route with the same objective would have the same hops and risk and would
violate the same budget. `F` may also be empty.

### Constrained routing: exact-hop, exact-risk dynamic programming

The lab reuses the conceptual state model of LAB 08.

`dp[k][r][v]` is the minimum cumulative cost of reaching vertex `v` from the request source `s` using
**exactly** `k` edges and consuming **exactly** `r` risk units.

- Base case: `dp[0][0][s] = 0`, and every other state is `math.inf`.
- Transition, for `k = 1, ..., max_hops` and `r = 0, ..., max_risk`:

  ```text
  dp[k][r][v] = min over eligible edges (u, v) with risk(u, v) <= r
                and a finite dp[k - 1][r - risk(u, v)][u]
                of dp[k - 1][r - risk(u, v)][u] + cost(u, v)
  ```

Requirements:

- Allocate hop layers `0` through `max_hops` and risk rows `0` through `max_risk` for **every** vertex:
  `(K + 1)(R + 1)V` dense states, with `K = max_hops` and `R = max_risk`.
- Read transitions only from layer `k − 1`. Never relax within the same layer.
- Do **not** carry a previous-layer cost forward and do **not** merge different risk states.
- Give every state row its own independent dictionary.
- Use exact integer arithmetic. Only unreachable states hold `math.inf`.
- Use **strict improvement**, and process layers, risk values, and the canonical eligible edge list in
  increasing order, so the first predecessor that reaches the best value is kept on equal costs.
- Use only the eligible edge list of the request. A disabled or amount-ineligible edge never relaxes a state.
- Keep predecessors: for a successful transition into `(k, r, v)`, store `(previous vertex, previous risk)`.
  The predecessor state is `(k − 1, previous risk, previous vertex)`.

**Final selection.** Because the source differs from the destination, the route has at least one edge. Among all
states `(k, r, destination)` with `1 <= k <= K` and `0 <= r <= R` and a finite cost, select the state with:

1. The lowest total cost.
2. Among equal costs, the fewest hops.
3. Among equal costs and hops, the lowest risk.

Reconstruction follows the predecessors from the selected state, decreasing the hop layer by exactly one per
step until layer 0, and reverses the collected route once. If every allowed destination state is `math.inf`,
no feasible route exists. Exact-state walks may repeat vertices, but with strictly positive costs a selected
optimal route does not.

**Why scalar-cost Dijkstra alone is insufficient.** A vertex-only label holds one value per vertex. Whether a
partial route can still be extended depends on the hops it has used and the risk it has consumed, not on its
cost alone. A cheaper partial route can be unable to continue while a more expensive one can. In a
scratchpad search over the amounts 1000, 5000, 8000, and 15000 and every supported budget pair from `A` to `F`,
this network never loses an *intermediate* label, so a compact fixture shows the effect:

| Edge | Cost | Risk |
|---|---:|---:|
| `A → M` | 1 | 3 |
| `A → X` | 1 | 0 |
| `X → M` | 1 | 1 |
| `M → F` | 1 | 3 |

For `A → F` with `max_hops = 3` and `max_risk = 4`: scalar Dijkstra keeps the cost-1 label of `M` (reached
through `A → M`) and returns `A → M → F`, with cost 2 and risk 6, which breaks the risk budget. The only feasible
route is `A → X → M → F` with cost 3, 3 hops, and risk 4, and it runs through the partial route `A → X → M` that
the scalar label of `M` **discards**. The dynamic program keeps both states. This does not mean that every
constrained algorithm fails. A vertex-only state is insufficient, and an expanded state solves the problem.

### Routing decision engine

Four statuses:

| Status | Condition |
|---|---|
| `BASELINE_ACCEPTED` | A baseline route exists and satisfies `hops <= max_hops` and `risk <= max_risk` |
| `CONSTRAINED_ROUTE_FOUND` | The baseline violates a budget, and the dynamic program returns a route |
| `NO_ELIGIBLE_ROUTE` | The baseline finds no eligible route |
| `NO_FEASIBLE_ROUTE` | The baseline exists and violates a budget, and the dynamic program returns no route |

Decision policy, in order:

1. Validate the request. An invalid request raises `ValueError` **before routing**.
2. Apply business-rule filtering.
3. Compute the baseline route.
4. If no baseline route exists, return `NO_ELIGIBLE_ROUTE`.
5. If the baseline satisfies both constraints, return `BASELINE_ACCEPTED`.
6. Otherwise execute the constrained dynamic program.
7. If the dynamic program returns a valid route, return `CONSTRAINED_ROUTE_FOUND`.
8. Otherwise return `NO_FEASIBLE_ROUTE`.

**Decision-result contract.** A decision is a dictionary with the same keys for every status.

| Key | Content |
|---|---|
| `request_id` | The request identifier |
| `status` | One of the four statuses |
| `eligible_edges` | **Compact external evidence:** list of `(source, target)` pairs, in canonical order |
| `excluded_edges` | **Compact external evidence:** list of `(source, target, reasons)` with a tuple of reason codes, in canonical order |
| `baseline` | `None`, or a dictionary with `route` (a vertex tuple), `cost`, `hops`, and `risk` |
| `baseline_violations` | A tuple with `MAX_HOPS_EXCEEDED` and/or `MAX_RISK_EXCEEDED`, in this order. **An empty tuple does not mean that a baseline exists.** It is empty when the baseline satisfies both budgets **and** when no baseline exists. Only `baseline is None` identifies the missing baseline |
| `selected` | `None`, or a dictionary with `route` (a vertex tuple), `cost`, `hops`, and `risk` |
| `dp_invoked` | `True` when the constrained dynamic program ran |
| `constraint_premium` | `selected cost − baseline cost`, or `None` |
| `explanation` | A deterministic sentence built from the fields above |

- **Detailed internal evidence and compact external evidence.** The internal eligibility filter returns the full
  eligible edge records (with cost, risk, maximum amount, and flag) and the six edge fields plus the reasons for
  every excluded edge. The decision record keeps only the compact identities, `(source, target)` and
  `(source, target, reasons)`. The detailed records are verified in the notebook before they are compacted.
- **Constraint premium.** It equals the selected cost minus the cost of the **eligible** baseline route. It is
  `0` for `BASELINE_ACCEPTED`. It is `None` for both rejection statuses, which have no selected route. It is
  **never** computed against a disabled or amount-ineligible route.
- **Explanation.** A fixed template per status, filled only from the decision fields. Equal decisions give
  equal text. The templates name the status, the route and its metrics, the violated budgets, and the premium
  where they apply.
- `NO_ELIGIBLE_ROUTE` and `NO_FEASIBLE_ROUTE` are different. In the first, **business rules** remove every route.
  In the second, routes exist, but **the budgets** exclude them. The explanation must say which one happened.

### Expected business results

These outcomes were derived independently in a scratchpad (see Section 5).

| Request | Status | Selected Route | Cost | Hops | Risk | Premium |
|---|---|---|---:|---:|---:|---:|
| PAY-001 | `BASELINE_ACCEPTED` | `A → B → C → F` | 6 | 3 | 9 | 0 |
| PAY-002 | `CONSTRAINED_ROUTE_FOUND` | `A → D → F` | 9 | 2 | 2 | 3 |
| PAY-003 | `CONSTRAINED_ROUTE_FOUND` | `A → E → F` | 12 | 2 | 2 | 6 |
| PAY-004 | `BASELINE_ACCEPTED` | `A → E → F` | 12 | 2 | 2 | 0 |
| PAY-005 | `NO_FEASIBLE_ROUTE` | None | N/A | N/A | N/A | N/A |
| PAY-006 | `NO_ELIGIBLE_ROUTE` | None | N/A | N/A | N/A | N/A |

| Request | Eligible baseline | Baseline violations | DP invoked | Dense states `(K + 1)(R + 1)V` |
|---|---|---|---|---:|
| PAY-001 | `A → B → C → F`, 6, 3, 9 | None | No | 240 not constructed |
| PAY-002 | `A → B → C → F`, 6, 3, 9 | `MAX_HOPS_EXCEEDED`, `MAX_RISK_EXCEEDED` | Yes | 90 |
| PAY-003 | `A → B → C → F`, 6, 3, 9 | `MAX_HOPS_EXCEEDED`, `MAX_RISK_EXCEEDED` | Yes | 54 |
| PAY-004 | `A → E → F`, 12, 2, 2 | None | No | 54 not constructed |
| PAY-005 | `A → B → C → F`, 6, 3, 9 | `MAX_HOPS_EXCEEDED` | Yes | 132 |
| PAY-006 | None | None | No | 264 not constructed |

- **DP invocations: 3** (PAY-002, PAY-003, PAY-005). **DP bypasses: 3** (PAY-001, PAY-004, PAY-006).
- **Successful routes: 4. Rejected requests: 2.**
- The dense states constructed for the three invocations total 276. The tables that were **not** constructed
  would have held 558 states. These are structural counts of table sizes, **not** measured speedups or memory.
- The two routes of PAY-002 with cost 9 differ in risk (2 and 4). The tie-breaking order selects risk 2.
- PAY-003 excludes the channels `A → D` and `D → F` with the amount 8000, which removes the cost-9 route that
  PAY-002 accepts. The constraint premium rises from 3 to 6 for this business reason.
- The unconstrained optimum of PAY-001 already satisfies its budgets, so its premium is 0.

### Independent correctness strategy

Nothing is trusted before an independent reference agrees. The reference is **not** a competitor and **not** a
production algorithm.

**One reference function, two enumeration modes.** The implementation is a single function,
`reference_search(raw_edges, request, constrained)`, that reads the raw edge records and the request. It derives
the usable edges inside the call, and it runs an iterative depth-first enumeration with an explicit stack of
`(vertex, walk, cost, risk)`. A walk stops at its first arrival at the destination.

- **Baseline mode** (`constrained=False`) enumerates **simple paths** without budgets, and forbids a repeated vertex.
- **Constrained mode** (`constrained=True`) enumerates **walks** of at most `max_hops` edges, and prunes a walk
  whose risk exceeds `max_risk`.

**Constrained oracle: bounded exhaustive walk enumeration.**

- Build the reference from the **raw edge records**. Do not call the custom graph builder, the custom
  eligibility filter, the custom Dijkstra, or the custom dynamic program.
- Derive eligibility inside the enumeration: an edge is usable when `enabled is True` and
  `amount <= max_amount`.
- Enumerate every eligible directed **walk** from the source up to `max_hops` edges, pruning a walk whose risk
  exceeds `max_risk` (valid, because risks are non-negative). Evaluate the cost, hops, and risk of each walk
  that ends at the destination independently.
- Select the minimum feasible objective `(cost, hops, risk)`.
- Compare the selected objective with the engine. Identical paths are **not** required.

**Baseline reference: exhaustive simple-path enumeration.**

- Enumerate all simple paths from the source to the destination over the eligible edges, derived from the raw
  records, with no hop or risk limit.
- Select the minimum objective. This is the reference for baseline reachability and optimality.
- Strictly positive costs allow the restriction to simple paths (see Section 7, baseline routing).

**Route validation.** Verify every reconstructed route independently: it starts at the source, ends at the
destination, every consecutive pair is an eligible edge, the route has no repeated vertex for the baseline, and
the independently summed cost, hops, and risk equal the reported metrics. For a selected route, `hops <=
max_hops` and `risk <= max_risk` also hold.

**Focused fixtures** (combined where they overlap). The notebook holds **nine focused routing fixtures** in the
collection `FIXTURES` (cell `cell-23`), and every one is compared with the oracle in both modes. The remaining
rows are checked on the accepted network, in the cells named below.

| Required fixture | Executable evidence in the notebook |
|---|---|
| Invalid request inputs | 68 validation cases (35 network, 33 request) in `cell-07`, plus a rejected `max_hops` in `route_payment` (`cell-20`) |
| Amount equal to edge capacity | Eligible counts 11 (1000), 11 (5000), 9 (5001) in `cell-23`, and the oracle comparison of the requests with the amounts 5000 and 5001 in `cell-29` |
| Disabled low-cost edge | `A → F` is never used (`assert_valid_route`, `cell-20`), and the oracle comparisons agree on the six requests |
| Both reasons | The amount 50001 gives `DISABLED`, `AMOUNT_EXCEEDS_MAX` for `A → F` (`cell-23`), plus an oracle comparison of that request (`cell-29`) |
| Unreachable destination in a non-empty graph | The request from `F` to `A` has 11 eligible edges and status `NO_ELIGIBLE_ROUTE` (`cell-23`), plus an oracle comparison (`cell-29`). The fixture `unreachable` covers a compact graph |
| Equal cost, different hops | The fixture `equal cost, hops` |
| Equal cost and hops, different risk | The fixture `equal cost and hops, risk` |
| Zero risk budget | The fixtures `zero risk, feasible` and `zero risk, infeasible`, and `max_risk = 0` on the accepted network, with an oracle comparison (`cell-29`) |
| Multiple equally optimal routes | The fixture `tied optima` |
| No feasible constrained route | PAY-005 and the fixture `reachable, infeasible` |
| Scalar-label failure | The fixture `partial states`, the `A`, `X`, `M`, `F` graph of this section |
| Previous-layer-only transition | A chain fixture in `cell-29`: no route for `K = 1`, and `A → B → F` with the objective `(2, 2, 0)` for `K = 2`, each compared with the oracle |
| Input and stored-state preservation | Deep-copy snapshots of the raw data and of the stored results (`cell-07`, `cell-20`, `cell-23`, `cell-29`) |

The exhaustive reference is for small-graph correctness. In constrained mode its work grows with the hop limit
by a factor of the out-degree for every added hop, and in baseline mode it grows **factorially** in the number
of vertices (see the complexity contract). It assumes structurally valid records. Both the engine and the reference read the same raw records, so shared
structural validation is not independently verified by the reference. The notebook states which components are
shared.

### Complexity contract

Notation: `V` is the number of vertices, `E_total` the number of channel records, `E` the number of eligible
directed edges of a request, `K` the
`max_hops` of the request, `R` its `max_risk`, `L` the number of edges of a reconstructed route (`L ≤ K`), and
`Δ` the maximum out-degree. The bounds assume constant-cost integer arithmetic and constant-cost tuple
comparison, because a label has three components.

| Component | Time | Space |
|---|---|---|
| Network validation | Expected O(V + E_total): one pass over the vertices and one over the edges, with set lookups | O(V + E_total) |
| Request validation, one request | O(V): the vertex check scans a list | O(1) |
| Batch validation | O(QV), plus expected O(Q) for the identifier check, for `Q` requests | O(Q) |
| Canonical sorting | O(V log V + E_total log E_total) | O(V + E_total) |
| Business-rule filtering | O(E_total) for the pass, plus O(E_total log E_total) for the canonical sort, once per request | O(E_total) for the result |
| Eligible adjacency construction | O(V log V + E log E), dominated by sorting. It is **not** linear | O(V + E) |
| Lexicographic Dijkstra | O((V + E) log V) for a simple graph, with constant-cost tuple comparison. The lazy heap holds at most E + 1 entries | O(V + E) |
| Constrained DP, including predecessors | O((K + 1)(R + 1)V + K(R + 1)E) | O((K + 1)(R + 1)V) |
| Route reconstruction | O(K), because the route has L ≤ K edges | O(K) |
| Independent reference, eligibility derivation | O(E_total) per call | O(E_total) for the usable list |
| Independent reference, baseline mode | O(E_total + W(E + ΔV)), where `W` is the number of **expanded** walks: the simple paths that start at the source and do not contain the destination. Every expanded walk scans all usable edges, and each candidate extension costs a vertex-membership check and a tuple copy of O(V) | At most 1 + (V − 1)(Δ − 1) stack entries, each a tuple of at most `V` vertices: O(V²Δ) |
| Independent reference, constrained mode | O(E_total + N(E + K)), where N ≤ Σ Δ^i for i = 0..K is the number of popped walks. Walks that have used `K` edges are scanned but not extended. Risk pruning removes walks without changing this bound | At most 1 + K(Δ − 1) stack entries, each a tuple of at most K + 1 vertices: O(K²Δ) |

**Baseline enumeration is factorial, not a fixed-base exponential.** For a complete directed graph with `V ≥ 3`
vertices and a fixed, distinct source and destination, the number of simple paths from source to destination is
`S = Σ P(V − 2, j)` for `j = 0..V − 2`, which equals `⌊e·(V − 2)!⌋`. The sequence grows faster than any
exponential `c^V`, so it must **not** be written as O(2^V). Examples: 65 paths for `V = 6`, and 1957 for `V = 8`.
In that graph the expanded walks number `S`, and the popped walks number `2S`, because every expanded walk has
exactly one extension that reaches the destination. A path count alone is **not** a complete runtime bound: each
expanded walk also scans `E` usable edges, checks vertex membership for each candidate extension, and copies the
extended walk. The stack arguments follow from the invariant that expanding one walk removes it and adds at most
`Δ` children, so after `d` expansion levels the stack holds at most `1 + d(Δ − 1)` entries. The earlier notebook
remark that the baseline growth is "exponential in the number of vertices", and that every popped walk scans the
usable edges, is imprecise. The appended notebook sections (`cell-27`) state the precise form, and the accepted
cell `cell-25` is unchanged.

Notes:

- **Storage of the DP.** The cost table holds `K + 1` layers of `R + 1` rows of `V` states, and the predecessor
  table has the same shape. The implementation stores both, so the actual storage is about twice the cost
  table, which is still `O((K + 1)(R + 1)V)`.
- **Do not simplify `R + 1` to `R`.** With `R = 0` there is still one risk row per layer, and only edges with
  risk 0 can be used.
- **Pseudo-polynomial.** The bounds are polynomial in the numeric values of `K` and `R`, not in the length of
  their encoding, which is only `O(log K + log R)` bits. The risk dimension is why a large numeric risk budget
  makes the table large. The classroom limits of Section 5 keep it small.
- **Why baseline acceptance helps.** When the baseline satisfies both budgets, the engine never builds the
  `(K + 1)(R + 1)V` states, and it avoids the transition work `K(R + 1)E`. The lab shows this by counting the
  actual dispatch decisions (3 invocations and 3 bypasses) and the sizes of the tables that were or were not
  constructed. **It does not claim an empirical speedup**, because the lab takes no runtime measurement.
- The state count is a theoretical count, **not** a measured memory value. No performance benchmark is part of
  this lab, and LAB 11's runtime and memory benchmarks are not repeated.
- The reference enumeration, the notebook assertions, and the figure are not part of the routing bounds.

## 8. Notebook Structure

| Section | Topic | Planned stage |
|---|---|---|
| 00 | Learning Objectives & Business Problem | 02 |
| 01 | Synthetic Payment Network & Requests | 02 |
| 02 | Graph and Request Modeling | 02 |
| 03 | Business Rule Evaluation | 03 |
| 04 | Baseline Payment Routing | 03 |
| 05 | Constrained Dynamic Programming | 04 |
| 06 | Routing Decision Engine | 04 |
| 07 | Independent Validation & Business Results | 05 |
| 08 | Engineering Decision | 06 |

Notebook path: `labs/lab12/lab12_enterprise_capstone_payment_routing.ipynb`.

**Final structure (30 cells, 15 Markdown and 15 code).** Section 08 holds the three Markdown cells `cell-26`
(Engineering Decision), `cell-27` (Production Limitations & Trade-offs), and `cell-28` (Learning Outcomes &
Capstone Conclusion), followed by the code cell `cell-29` (Final Executable Checkpoint).

Target size: 30 cells in total, 15 Markdown and 15 code cells, with **35 cells as the maximum**. The notebook
contains three short Markdown-only student exercises and **one static figure with two coordinated panels**:

| Exercise | Section | Task |
|---|---|---|
| 1 | 03 | Decide which channels an amount of 8000 may use, state the reason for each excluded channel, and explain the rule for an amount that equals a channel maximum |
| 2 | 05 | **Based on the request PAY-002.** Explain why the baseline is infeasible, which dimensions a state needs, how one predecessor transition works, which feasible routes exist, and why one cost label per vertex can lose an alternative. The `A`, `X`, `M`, `F` fixture supplies the scalar-label argument in the section text and in the fixture collection |
| 3 | 07 | Pick one request from the decision table, explain its status and its constraint premium, and explain why `NO_ELIGIBLE_ROUTE` differs from `NO_FEASIBLE_ROUTE` |

| Panel | Content |
|---|---|
| A | The original payment network, including the disabled edge |
| B | The eligible network of PAY-003 with the selected route |

**Visualization plan.** The two panels use the **same fixed vertex positions**, which are chosen by hand and not
by a layout algorithm, so a reader compares the panels directly.

- Every vertex has a readable label, and every drawn edge shows its cost and risk as the label `cost/risk`, for
  example `2/3`.
- Panel A draws all twelve edges. The disabled edge `A → F` is distinguished.
- Panel B draws the twelve edges of the same network and distinguishes **three** kinds: **disabled** (`A → F`),
  **amount-ineligible** (`A → D` and `D → F` for the amount 8000), and the **selected route** (`A → E → F`).
  The eligible but unselected edges form a fourth, neutral style.
- Each kind differs by **line style and weight, not by color alone**, and a legend names every kind. The
  colors were chosen for color-vision deficiency, but **no palette validation was run**: palette, browser,
  LaTeX, and accessibility checks are **NOT VERIFIED**.
- **Panel A** shows the original network (12 channels, with the disabled channel in the legend as "Disabled
  channel"), and **Panel B** shows the decision of **PAY-003**: nine eligible channels, three excluded
  channels, and the two selected channels `A → E` and `E → F`.
- The figure shows the dataset and a decision only. It contains **no measured data**. The notebook contains no
  other figure.
- The notebook reads as a completed classroom deliverable and does **not** contain development-stage language.

**Guided coding focus.** The classroom time goes to **business rules, algorithm selection, decision
explanation, and result interpretation**. The participants do not rewrite Dijkstra or the dynamic program live.
Validation, the two algorithms (taught in earlier labs), the independent reference, the fixtures, and the
figure code are **prepared classroom demonstrations**.

**Code budget history.** Lines are **physical source lines**, and comments and blank lines are counted. The
per-stage actuals and the final total below are exact counts of the notebook sources. The category allocations
that accompanied the budget approvals were **approximate** and could overlap, so the physical count is the
authoritative measurement.

| Stage | Content | New cells | Original plan | Approved limit (history) | Actual |
|---|---|---:|---:|---|---:|
| 02 | Sections 00 to 02: dataset, requests, validation, modeling | 9 | 165 | 245 (exception) | 245 |
| 03 | Sections 03 and 04: business rules, baseline routing | 6 | 145 | 191 (exception) | 191 |
| 04 | Sections 05 and 06: constrained DP, decision engine | 6 | 155 | 181 (exception) | 181 |
| 05 | Section 07: independent validation, business results, figure | 5 | 125 | 110 (interim), then 163 (exception) | 163 |
| 06 | Section 08: engineering decision and checkpoint | 4 | 35 | 23, then 50, then 70 (exception) | 68 |
| **Total** | | **30** | **625** | | **848** |

- **The original code-volume target of 550–650 lines was not achieved.** The original projection was 625 lines.
  The actual total is **848** lines: 223 lines above the projection, 198 lines above the top of the target, and
  98 lines above the general upper limit of 750.
- **Limit history.** The general planning upper limit was 750 lines. The approved LAB 12-specific upper limit
  was raised to 803 (Stage 05), to 830 (Stage 06 revision), and finally to **850**. The actual total of 848 is
  within the final limit, with **2 lines of remaining capacity**. The limit was raised by explicit approval each
  time, and none of the approvals changed an acceptance criterion.
- **Long-cell exceptions.** The code cells above 60 physical lines are `cell-07` (93), `cell-13` (111),
  `cell-20` (85), `cell-23` (77), and `cell-29` (68). Those above 80 lines are `cell-07`, `cell-13`, and
  `cell-20`. They were reported and approved with the budgets of their stages. They hold the validation
  fixtures, the independent expectations, and the end-to-end checks, and are **prepared classroom
  demonstrations**, not code that participants write live.
- Readability took priority over meeting a line limit. Compressed formatting was not used to reach a budget, and
  no validation was weakened to save lines.
- **Budget gate.** Before a stage modified the notebook, its candidate code was prepared outside the repository
  and its physical lines were counted. When the allocation was exceeded, the stage stopped before modifying the
  repository and requested approval.

The planned duration is about 30 minutes of guided practice, with a 40-minute upper limit. **The actual
classroom duration is NOT VERIFIED.** The notebook is not meant to be written from scratch in 30 to 40 minutes.

### Running the notebook

After the notebook exists, run it from the repository root with the **locked** project environment, which is
the environment that `pyproject.toml` and `uv.lock` define:

```text
uv run --locked jupyter lab labs/lab12/lab12_enterprise_capstone_payment_routing.ipynb
```

Run the cells from top to bottom ("Restart & Run All"); later cells reuse earlier variables. The committed
notebook keeps its outputs cleared.

To execute the whole notebook from a clean kernel without touching the repository, write the executed copy
**outside** the repository, and use the locked environment without re-syncing it:

```text
uv lock --check
uv run --locked --no-sync jupyter nbconvert --to notebook --execute labs/lab12/lab12_enterprise_capstone_payment_routing.ipynb --output-dir <directory outside the repository> --output executed.ipynb
```

If the environment variable `MPLBACKEND` is set to a non-inline backend, unset it before the run, so the figure is
captured as an inline PNG. The kernel interpreter must be the interpreter of the locked project environment.

## 9. Scope Constraints

- ~30-minute guided implementation, led by the instructor, with a 40-minute planning upper limit (target
  durations only; not verified).
- Participants are not expected to write all code from scratch.
- One small synthetic network (6 vertices, 12 directed edges) and six payment requests, plus tiny fixtures.
- Two routing algorithms: lexicographic Dijkstra and the exact-hop, exact-risk dynamic program.
- Three short Markdown-only student exercises and one static figure with two coordinated panels.
- Assertion-based correctness validation against an independent exhaustive reference.
- Independent execution from a clean kernel; no dependency on previous LABs.
- No new dependencies, and no new architecture, design patterns, service framework, or class hierarchies.
  Simple typed functions with dictionaries and tuples are used.
- Hard constraints only: channel availability, maximum amount, maximum hops, and maximum risk.
- No runtime or memory measurement.

## 10. Out of Scope

- Real banking or customer data
- Actual payment execution, settlement, or account balances
- Fraud probability, financial risk models, or regulatory decisions
- Liquidity management and capacity that is consumed by earlier payments
- Currency conversion and real fee schedules
- Negative or zero costs, and negative risks
- Weighted combinations of cost and risk, and Pareto-frontier algorithms
- Additional constrained-routing algorithms, including dominance pruning, sparse DP, and k-shortest paths
- Performance, runtime, and memory benchmarks
- Dynamic routing updates and concurrent requests
- APIs, databases, microservices, and service frameworks
- Class hierarchies and design patterns
- Mutation testing or fault injection
- Production-scale load testing and production service-level claims
- Additional dependencies

## 11. Acceptance Criteria

Finite integer values are compared exactly. When several equally optimal routes exist, the objective is
compared and identical paths are not required. **No criterion is marked as passed before the implementation and
its validation exist.** The statuses below were recorded after the final validation of the notebook. The criteria
and their validation methods are unchanged.

**Evidence classes.** The *Evidence* column names the class of every proof:

- **N** is a notebook assertion, which runs in the notebook itself (cells named as `cell-NN`).
- **X** is external execution: a clean-kernel run in the locked environment, with the executed copy and the PNG
  stored outside the repository.
- **S** is source inspection (reading or AST inspection of the implementation).
- **T** is read-only internal-state inspection with `sys.settrace` in a scratchpad, outside the repository. It
  changes no variable, no input, no output, and no function, and it restores the previous trace configuration in
  a `finally` block. It is **not** notebook evidence.

**Status values.** `PASS`, `PASS WITH APPROVED BUDGET EXCEPTION`, and `EVIDENCE-LOCATION EXCEPTION`. The last one
means that the property was **technically verified** through external evidence, but that the criterion names the
evidence as part of the notebook. **All five evidence-location exceptions (AC-2, AC-4, AC-7, AC-8, and AC-13) are
approved**, and they are not unconditional `PASS` results. They are not implementation defects. Classroom duration, browser rendering, accessibility, palette, and LaTeX rendering are
**NOT VERIFIED**, and they are not part of the mandatory criteria.

| # | Criterion | Validation method | Status | Evidence |
|---|---|---|---|---|
| AC-1 | Payment network contract and exact structural ground truth | Assert 6 unique vertices and 12 edge records with the six required fields, unique directed pairs, no self-loops, endpoints among the vertices, costs that are positive integers, risks that are non-negative integers, positive integer maximum amounts, Boolean flags, exactly one disabled edge (`A → F`), total cost 41, total risk 17, and canonical order; assert the six request records exactly as specified | PASS | N: `cell-02` (counts, totals, order), `cell-04` and `cell-07` (field and type rules), and `cell-29` (the six request records and the twelve edge records compared with literal ground truth, in the approved order) |
| AC-2 | Payment request input validation | Assert `ValueError` for a non-dictionary request, a missing field, a blank or non-string `request_id`, a duplicate `request_id` in a batch, an unknown source or destination, identical source and destination, a boolean, floating-point, string, zero, or negative `amount`, `max_hops` of 0 or 6 or a non-integer, `max_risk` of −1 or 13 or a non-integer, and invalid edge records; assert that `max_hops` 1 and 5 and `max_risk` 0 and 12 are accepted, and that no routing runs for an invalid request | EVIDENCE-LOCATION EXCEPTION (one clause) | N: 68 validation cases in `cell-07`, valid boundaries 1/5 and 0/12, and a rejected request in `route_payment` (`cell-20`). The clause *no routing runs* is verified by S (the call order of `route_payment` starts with `validate_payment_request`) and by T (a read-only call observation on the final notebook functions): all 24 invalid single-request fixtures raised `ValueError`, with **0** calls to `filter_eligible_edges`, `build_adjacency`, `find_baseline_route`, and `find_constrained_route`. The positive controls PAY-002 and PAY-006 gave 1, 1, 1, 1 and 1, 1, 1, 0 calls. It is not a notebook assertion |
| AC-3 | Business-rule eligibility and rejection explanations | Assert the eligible edge counts 11 (amount 1000), 11 (5000), 9 (5001), 9 (8000), 3 (15000), and 0 (25000); assert that an amount equal to a channel maximum stays eligible; assert the reason codes and their order, including one edge with both reasons; assert all six vertices are preserved | PASS | N: counts 11, 11, 9, 9, 3, 0, the equality case, the reasons including both for `A → F` at 50001, and the six preserved vertices (`cell-13`, `cell-23`) |
| AC-4 | Equivalent eligible graph representations | For each of the six requests, derive the edge set from the eligible edge list and from the eligible adjacency, and assert equality with each other and with the edge set that the independent oracle derives from the raw records | EVIDENCE-LOCATION EXCEPTION | N: `cell-29` derives the eligible edge set from the raw records and the amount, without the filter or the builder, and compares it with the decision's eligible edges and the eligible adjacency for all six requests. T: the oracle's actual local `usable` collection was observed for 16 requests in both modes and equals the custom eligible records, identities, and adjacency (all six attributes). The notebook does not expose the oracle's own set, because `reference_search` returns only an objective |
| AC-5 | Baseline routing optimality | Compare the baseline objective `(cost, hops, risk)` with the exhaustive simple-path reference for the six requests and the fixtures, including `None` for an unreachable destination, and assert that the disabled edge is never used | PASS | N: baseline objectives equal the simple-path reference for the six requests and all nine fixtures, including `None` (`cell-23`); the disabled edge is never used (`cell-20`) |
| AC-6 | Baseline route reconstruction and metric consistency | Assert for every baseline route: the start and end vertices, eligible consecutive edges, no repeated vertex, and independently summed cost, hops, and risk equal to the reported metrics | PASS | N: `assert_valid_route` re-sums the metrics from the raw records, checks endpoints, eligible edges, and no repeated vertex (`cell-20`) |
| AC-7 | Constrained DP correctness | Assert the base state and the table dimensions `(K + 1)`, `(R + 1)`, and `V` with independent rows, the previous-layer-only transition on a chain fixture, and that the selected objective equals the exhaustive walk oracle for the three dynamic-programming requests and the fixtures, including the scalar-label fixture | EVIDENCE-LOCATION EXCEPTION | N: selected objectives equal the walk oracle for the three dynamic-programming requests and all fixtures, including `partial states`, and the chain fixture (`K = 1` gives `None`, `K = 2` gives `(2, 2, 0)`) in `cell-29`. T: in 11 representative cases the real tables had the dimensions `(K + 1)`, `(R + 1)`, `V` for both the cost and the predecessor table, independent rows and layers, `cost[0][0][source] = 0`, every other state `inf`, and empty predecessors. The base state and the table dimensions are not accessible from the notebook, because the function returns only the route |
| AC-8 | Constrained route feasibility and reconstruction | Assert for every selected route: eligible consecutive edges, hop count equal to the selected hops, hops at most `max_hops`, independently summed risk equal to the selected risk and at most `max_risk`, and independently summed cost equal to the table value | EVIDENCE-LOCATION EXCEPTION | N: eligible edges, hop count, risk, and the re-summed cost of every selected route (`cell-20`). T: the returned cost equals the selected destination table value, the predecessor chain rebuilds the route, and the re-summed route cost is equal, in 11 cases, including unreachable destinations. The table value is not accessible from the notebook |
| AC-9 | Correct algorithm-selection and DP-bypass policy | Assert from recorded dispatch evidence that the dynamic program ran for exactly PAY-002, PAY-003, and PAY-005 and was bypassed for PAY-001, PAY-004, and PAY-006, that no dynamic program ran when no eligible route exists, and the counts 3 and 3 | PASS | N: `dp_invoked` is `True` for PAY-002, PAY-003, and PAY-005, and `False` for the other three, with the counts 3 and 3 (`cell-20`, `cell-29`); `False` for PAY-006, the request without an eligible route. X/S: an external wrapper observed exactly three dynamic-programming calls (not part of the repository) |
| AC-10 | Six expected business decisions and constraint premiums | Assert the status, selected route, cost, hops, and risk of Section 7 for all six requests, the premiums 0, 3, 6, and 0, `None` metrics and `None` premium for both rejected requests, 4 successful routes, and 2 rejected requests | PASS | N: statuses, routes, metrics, premiums 0, 3, 6, 0, `None` for both rejections, 4 successes, and 2 rejections (`cell-20`, `cell-29`) |
| AC-11 | Independent reference and focused fixture agreement | Assert agreement between the engine and the walk oracle and the simple-path reference on the six requests and on every fixture of Section 7, with an oracle that uses raw data only | PASS | N: the six requests (both modes), the nine focused fixtures (both modes), and five boundary requests (amounts 5000, 5001, and 50001, the zero risk budget on the accepted network, and the request from `F` to `A`) are compared with the oracle (`cell-23`, `cell-29`). S: the oracle reads only raw records. T: its eligible collection was observed externally |
| AC-12 | Input and stored-state mutation protection | Compare deep copies of the vertices, edge records, requests, and stored decisions taken before and after every operation | PASS | N: deep-copy snapshots of vertices, edges, requests, adjacency, and the stored results compared after every operation (`cell-07`, `cell-20`, `cell-23`, `cell-29`) |
| AC-13 | Explainable decisions, visualization, and engineering interpretation | Assert that every decision holds all contract keys and a deterministic explanation that names the status, the violated budgets, and the premium where they apply; assert one two-panel figure (verified as a PNG) with distinguished disabled, amount-ineligible, and selected edges; assert an interpretation that cites no measured speedup and states that risk is not a fraud probability | EVIDENCE-LOCATION EXCEPTION (one clause) | N: every decision has the contract keys; explanations name the status, the routes, the violated budgets, and the premium, for all four statuses, and repeated requests give equal decisions (`cell-20`, `cell-29`); the figure has two panels and 12 drawn edges per panel (`cell-24`); the engineering text cites no measured speedup and states that risk is not a fraud probability (`cell-25` to `cell-28`, by reading). X: the PNG bytes (signature, 1115 × 515 pixels, one image) were verified on the executed copy, outside the notebook |
| AC-14 | Clean-kernel execution | Clean-kernel execution with `jupyter nbconvert --execute` through the locked environment, without imports of earlier notebooks | PASS | X: clean-kernel `jupyter nbconvert --execute` through `uv run --locked --no-sync`, with the interpreter of the locked environment, no error, and no import of an earlier notebook; `uv lock --check` passes |
| AC-15 | Instructional scope and approved code budget | Cell counts within the Section 8 targets (30 cells, 15 Markdown and 15 code, at most 35), three Markdown-only exercises, one two-panel figure, code lines within the approved stage budgets and the 750-line upper limit, and no Section 10 items present | PASS WITH APPROVED BUDGET EXCEPTION | N/S: 30 cells (15 Markdown, 15 code), three Markdown-only exercises, one two-panel figure, and no Section 10 item. The code total is **848** lines against the original target of 550–650 and the general limit of 750, which were **not met**. The approved stage budgets (245, 191, 181, 163, 68) and the approved LAB 12-specific limit of **850** were met. See the budget history in Section 8 |

### Acceptance summary

**Closure status: LAB 12 is accepted with documented exceptions.**

- **Nine unconditional `PASS` criteria:** AC-1, AC-3, AC-5, AC-6, AC-9, AC-10, AC-11, AC-12, and AC-14.
- **Five approved evidence-location exceptions:** AC-4, AC-7, and AC-8 (one oracle-internal eligible-edge set and
  two dynamic-programming table facts), and, at clause level only, AC-2 (*no routing runs for an invalid
  request*) and AC-13 (*verified as a PNG*). The property is technically verified externally, and the criterion
  names the notebook as the evidence location.
- **One approved budget exception:** AC-15. The actual code volume is **848** physical lines. The approved
  LAB 12-specific upper limit is **850** lines, so the remaining capacity is **2** lines. The original target of
  550–650 lines was **not achieved**.

No universal algorithm correctness is claimed, because the evidence covers one network, six requests, nine
fixtures, and five boundary requests. No performance improvement is claimed, because nothing was measured.

**NOT VERIFIED:** the classroom duration, browser rendering, accessibility, color-palette validation, LaTeX
rendering, runtime branch coverage, and every statement about performance, because the lab takes no
measurement.

## 12. Development Roadmap

| Stage | Description | Status |
|---|---|---|
| Stage 01 | Business Problem & Scope | Completed |
| Stage 02 | Payment Network & Request Modeling | Completed |
| Stage 03 | Business Rules & Baseline Routing | Completed |
| Stage 04 | Constrained DP & Decision Engine | Completed |
| Stage 05 | Independent Validation & Visualization | Completed |
| Stage 06 | Engineering Decision & Final Acceptance | Completed |

Each stage requires approval before the next begins.

**LAB 12 status: accepted with documented exceptions** (nine `PASS`, five approved evidence-location exceptions,
and one approved budget exception).

## 13. Expected Learning Outcomes

Participants will be able to:

- Explain how a payment-routing decision combines request validation, business rules, algorithm selection,
  constrained optimization, an explanation, and independent validation.
- Apply the channel-availability and maximum-amount rules to build an eligible graph, and explain every
  excluded edge with its reason code.
- Explain why the baseline uses lexicographic labels, why strictly positive costs make the label-setting
  argument valid, and why the optimal baseline route is simple.
- Explain why a baseline route that satisfies both budgets can be accepted without a constrained search.
- Explain why scalar-cost Dijkstra alone cannot solve the hop-and-risk-constrained problem, and why the state
  must contain the hops used and the risk consumed.
- Write and trace the recurrence for `dp[k][r][v]` with predecessors, and select the destination state by
  cost, then hops, then risk.
- Apply the four-status decision policy, and distinguish `NO_ELIGIBLE_ROUTE` from `NO_FEASIBLE_ROUTE`.
- Calculate and interpret the constraint premium, and explain why a disabled or amount-ineligible route is
  never a reference.
- Validate a routing engine against an independent exhaustive reference derived from raw data, with focused
  fixtures, and explain why identical paths are not required.
- State the complexity of each phase, including the `O((K + 1)(R + 1)V)` storage, and explain why the dynamic
  program is pseudo-polynomial in the risk budget.
- Use algorithm-dispatch counts as engineering evidence, and explain why they do not prove a speedup.
- Treat the results as synthetic educational values, not real fees, a fraud probability, or a regulatory
  decision.
