
# Enterprise Graph DP Labs

Hands-on Graph Algorithms and Dynamic Programming
for Enterprise Banking Systems.

## Overview

Enterprise Graph DP Labs is a practical algorithm
engineering project focused on graph algorithms,
dynamic programming, and computational optimization.

The project introduces algorithmic concepts through
realistic enterprise banking and financial technology
scenarios.

Rather than memorizing algorithm implementations,
participants learn how to model business problems,
design solutions, validate correctness, evaluate
performance, and make engineering decisions.

All implementations use synthetic data and are
intended for educational purposes.

## Learning Objectives

By completing the laboratory exercises, participants
will develop the ability to:

- Model enterprise problems using graph structures.
- Understand graph representation techniques.
- Implement graph traversal algorithms.
- Analyze graph connectivity and dependencies.
- Select appropriate shortest path algorithms.
- Design dynamic programming states and transitions.
- Solve constrained optimization problems.
- Validate algorithm correctness.
- Identify algorithm-specific edge cases.
- Analyze time and space complexity.
- Measure execution time and memory allocations.
- Evaluate scalability limitations.
- Make evidence-based engineering decisions.

## Target Audience

The project is designed for:

- Software Engineers
- Core Banking Engineers
- Network Engineers
- Payment Systems Engineers
- Data Engineers
- DevOps Engineers
- Site Reliability Engineers
- Fraud Detection Engineers
- Enterprise Architects
- AI and Machine Learning Engineers

## Prerequisites

Participants should have basic knowledge of:

- Python programming
- Functions
- Lists, dictionaries, sets, and tuples
- Conditional statements
- Loops
- Recursion
- Basic data structures
- Fundamental algorithmic complexity

Advanced graph theory and dynamic programming
knowledge are not required.

## Engineering Methodology

Every laboratory follows an applied engineering
lifecycle:

```mermaid
flowchart TD
    A[Business Problem Definition]
    B[Graph Modeling]
    C[Algorithm Selection]
    D[State and Transition Design - If Applicable]
    E[Python Implementation]
    F[Correctness and Edge Case Testing]
    G[Complexity and Performance Analysis]
    H[Engineering Decision]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
```

The objective is to understand not only how an
algorithm works, but also:

- Why it is selected.
- Under which assumptions it is correct.
- How it behaves under different workloads.
- Where it fails.
- Whether it scales.
- Which alternatives should be considered.

## Technology Stack

| Technology     | Purpose                                 |
| -------------- | --------------------------------------- |
| Python 3.12    | Programming language                    |
| uv             | Package and environment management      |
| TOML           | Project configuration                   |
| Docker         | Containerized development               |
| Docker Compose | Container management                    |
| JupyterLab     | Interactive learning environment        |
| NetworkX       | Reference validation and graph modeling |
| Matplotlib     | Visualization                           |
| pytest         | Automated testing                       |
| Ruff           | Linting and formatting                  |
| Git            | Version control                         |

## Learning Path

The project is structured as a three-day training
program with 18 hours of net classroom time.

### Day 1 - Graph and Dynamic Programming Foundations

| Lab    | Title                               | Main Topics                           |
| ------ | ----------------------------------- | ------------------------------------- |
| LAB 01 | Banking Transaction Graph           | Graph representation, degree, density |
| LAB 02 | Suspicious Account Network Analysis | BFS, DFS, connectivity                |
| LAB 03 | Investment Budget Allocation        | Memoization, tabulation, knapsack     |
| LAB 04 | Banking Batch Job Dependency Engine | DAG, topological sort, DAG DP         |

### Day 2 - Graph Optimization and State Modeling

| Lab    | Title                                   | Main Topics                         |
| ------ | --------------------------------------- | ----------------------------------- |
| LAB 05 | Hierarchical Risk Aggregation           | Tree DP, subtree computation        |
| LAB 06 | Payment Routing Optimization            | Dijkstra, Bellman-Ford              |
| LAB 07 | Constrained Payment Routing             | State-based dynamic programming     |
| LAB 08 | Multi-Constraint Payment Routing Engine | Resource constraints, state pruning |

### Day 3 - Advanced Graph DP

| Lab    | Title                                     | Main Topics                           |
| ------ | ----------------------------------------- | ------------------------------------- |
| LAB 09 | ATM Cash Replenishment Route Optimization | Bitmask DP, TSP                       |
| LAB 10 | Circular Transaction Network Analysis     | SCC, graph condensation               |
| LAB 11 | Graph Algorithm Performance Benchmark     | Complexity, scalability, optimization |
| LAB 12 | Enterprise Capstone Project               | Integrated algorithm engineering      |

The learning path represents the planned curriculum.

Classroom coverage may vary depending on participant
readiness and available training time.

## Laboratory Status

| Lab    | Status  |
| ------ | ------- |
| LAB 01 | Planned |
| LAB 02 | Planned |
| LAB 03 | Planned |
| LAB 04 | Planned |
| LAB 05 | Planned |
| LAB 06 | Planned |
| LAB 07 | Planned |
| LAB 08 | Planned |
| LAB 09 | Planned |
| LAB 10 | Planned |
| LAB 11 | Planned |
| LAB 12 | Planned |

Laboratories will be implemented and validated
incrementally.

## Target Repository Structure

```text
enterprise-graph-dp-labs/
|
|-- docs/
|   |-- project-context.md
|   |-- decisions.md
|   |-- architecture.md
|   |-- tasks.md
|
|-- labs/
|   |-- lab01/
|   |-- lab02/
|   |-- ...
|
|-- data/
|   |-- synthetic/
|
|-- src/
|   |-- graph_dp/
|
|-- tests/
|   |-- fixtures/
|   |-- lab01/
|
|-- Dockerfile
|-- docker-compose.yaml
|-- .dockerignore
|-- .gitignore
|-- .python-version
|-- pyproject.toml
|-- uv.lock
|-- README.md
|-- CHANGELOG.md
```

This structure represents the target architecture.

Directories and modules are introduced incrementally
when required.

## Getting Started

Two development environments are supported:

- Local development with uv
- Containerized development with Docker

Docker is optional.

Both environments are designed to support the same
laboratory exercises and locked Python dependencies.

Run the following commands from the repository root.

## Option 1 - Local Development

### Requirements

- Git
- uv
- Python 3.12, managed by uv if necessary

### Step 1 - Verify Required Tools

```bash
git --version
uv --version
```

### Step 2 - Install Python

```bash
uv python install 3.12
```

### Step 3 - Install Project Dependencies

```bash
uv sync --locked
```

### Step 4 - Verify Python Environment

```bash
uv run python --version
```

### Step 5 - Verify Dependency Lock

```bash
uv lock --check
```

### Step 6 - Launch JupyterLab

```bash
uv run jupyter lab
```

Open the local URL displayed in the terminal.

## Option 2 - Docker Development

### Requirements

- Docker Engine
- Docker Compose

### Step 1 - Verify Docker

```bash
docker --version
docker compose version
docker info
```

### Step 2 - Validate Compose Configuration

```bash
docker compose config --quiet
```

### Step 3 - Build Docker Image

```bash
docker compose build
```

### Step 4 - Start Container

```bash
docker compose up -d
```

### Step 5 - Verify Container Status

```bash
docker compose ps
```

### Step 6 - Retrieve Jupyter Server Information

```bash
docker compose exec graph-lab jupyter server list
```

Open the following address:

http://localhost:8888

Use the authentication token displayed in the
terminal.

Never share or commit authentication tokens.

### Step 7 - Verify Container Environment

```bash
docker compose exec graph-lab python --version
```

```bash
docker compose exec graph-lab python -c "import networkx; import matplotlib; print('Dependencies OK')"
```

### Step 8 - Stop Container

```bash
docker compose down
```

Notebook files are preserved in the local repository
through the configured bind mount.

## Docker Architecture

```mermaid
flowchart LR
    A[Local Repository]
    B[Docker Compose]
    C[Python 3.12 Slim]
    D[uv Environment]
    E[JupyterLab]
    F[Browser - localhost:8888]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F

    A <-->|Bind Mount| E
```

The container uses:

- Repository directory: `/workspace`
- Virtual environment: `/opt/venv`
- Container user: `labuser`
- Published port: `127.0.0.1:8888`

The container virtual environment is isolated from
the local virtual environment.

The Docker image is intended for educational
development, not production deployment.

## Running Laboratories

Once a laboratory has been implemented, open the
corresponding notebook through JupyterLab.

The planned location of LAB 01 is:

```text
labs/lab01/lab01_graph_fundamentals.ipynb
```

Each notebook should be executed sequentially from
a clean kernel.

Laboratories must not depend on the execution state
of other notebooks.

## Algorithm Implementation Strategy

Core algorithms are initially implemented using
Python Standard Library data structures.

Examples include:

- list
- dict
- set
- tuple
- collections.deque
- collections.defaultdict
- heapq

NetworkX is primarily used for:

- Reference implementations.
- Graph visualization.
- Correctness validation.
- Result comparison.

Library-based solutions must not replace the
fundamental learning objectives.

## Testing

Once automated tests are available, execute the
local test suite using:

```bash
uv run pytest
```

Execute tests inside Docker using:

```bash
docker compose exec graph-lab pytest
```

The project uses three validation approaches:

- Notebook-level assertions.
- Automated unit tests.
- Reference implementation comparisons.

Tests must follow the graph modeling contract
defined for each laboratory.

## Code Quality

Run Ruff linting checks:

```bash
uv run ruff check .
```

Check code formatting:

```bash
uv run ruff format --check .
```

Apply formatting when appropriate:

```bash
uv run ruff format .
```

Run linting inside Docker:

```bash
docker compose exec graph-lab ruff check .
```

## Performance Evaluation

Algorithm evaluation includes:

- Time complexity.
- Space complexity.
- Execution time.
- Peak traced Python memory.
- Vertex count.
- Edge count.
- Graph density.
- State space size, where applicable.

Performance measurements use:

- time.perf_counter
- tracemalloc

Benchmark measurements should be reproducible,
repeated, and based on equivalent inputs.

Correctness must be established before optimization.

Benchmark results are environment-dependent.

Local and Docker performance results should not
be expected to be identical.

## Classroom and Extended Exercises

Each laboratory contains two levels of exercises.

### Core Classroom Exercise

Essential learning objectives designed for
instructor-led training.

### Extended Exercise

Additional challenges covering:

- Advanced edge cases.
- Algorithm optimization.
- Performance benchmarking.
- Alternative implementations.
- Scalability analysis.
- Independent problem solving.

Extended exercises may be completed outside
the classroom.

## Engineering Principles

- Correctness before optimization.
- Simplicity before abstraction.
- Explicit modeling assumptions.
- Deterministic validation.
- Reproducible environments.
- Incremental development.
- Evidence-based engineering decisions.
- Security and privacy by design.

SOLID principles and design patterns are introduced
only when they provide meaningful engineering value.

## Data Privacy and Security

All datasets are synthetic.

This repository must never contain:

- Real customer information.
- Real banking transaction records.
- Personally identifiable information.
- Confidential financial data.
- Authentication credentials.
- Internal banking network configurations.

All banking scenarios are educational simulations.

The project is not intended to provide production
banking, payment, fraud detection, or risk management
solutions.

## Documentation

Additional project documentation:

| Document                                      | Description                                 |
| --------------------------------------------- | ------------------------------------------- |
| [Project Context](docs/project-context.md)    | Project objectives, scope, and constraints  |
| [Engineering Decisions](docs/decisions.md)    | Architecture Decision Records               |
| [Software Architecture](docs/architecture.md) | Architecture and implementation standards   |
| [Development Tasks](docs/tasks.md)            | Development roadmap and acceptance criteria |

## Contributing

Development follows an incremental workflow:

1. Define the business problem.
2. Define the graph modeling contract.
3. Design the algorithm.
4. Implement the solution.
5. Validate correctness.
6. Test relevant edge cases.
7. Analyze complexity.
8. Evaluate performance.
9. Update documentation.
10. Review changes before publishing.

New dependencies and architectural abstractions
must be justified by actual requirements.

## Project Status

The project is under active development.

The initial development infrastructure has been
established.

LAB 01 is the first planned implementation.

See the development roadmap for detailed progress
and outstanding validation tasks.

## Changelog

A project changelog will be maintained in
CHANGELOG.md.

## License

A software license has not yet been selected.

## Disclaimer

This repository is intended for educational and
professional development purposes.

The implementations demonstrate algorithmic concepts
through simplified enterprise scenarios.

They are not production-ready banking systems.

Production usage requires additional security,
reliability, compliance, performance, and operational
validation.
