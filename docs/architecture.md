
# Software Architecture

## 1. Purpose

This document defines the architectural structure,
component responsibilities, development standards,
and execution model of the Enterprise Graph DP Labs
project.

The architecture supports applied algorithm engineering
while maintaining simplicity, reproducibility,
testability, and educational clarity.

## 2. Architecture Style

The project follows a Notebook-Centered Modular
Architecture.

Jupyter Notebooks serve as the primary learning
interface.

Reusable Python modules are introduced when they
provide clear engineering or educational value.

The project does not require a complex enterprise
application architecture.

Architectural complexity must be justified by actual
requirements.

## 3. Architecture Principles

- Correctness before optimization.
- Simplicity before abstraction.
- Explicit graph modeling contracts.
- Separation of implementation and evaluation.
- Reproducible execution environments.
- Deterministic validation scenarios.
- Incremental development.
- Independent laboratory exercises.
- Evidence-based engineering decisions.

## 4. Logical Architecture

The architecture consists of five logical layers.

### 4.1 Learning Interface Layer

Responsibilities:

- Explain business problems.
- Present theoretical concepts.
- Demonstrate algorithm design.
- Provide interactive Python examples.
- Visualize graph structures.
- Present evaluation results.
- Support student exercises.

Primary technology:

- Jupyter Notebook
- Markdown
- Matplotlib

Location:

    labs/

### 4.2 Algorithm Implementation Layer

Responsibilities:

- Graph representation.
- Graph traversal.
- Dynamic programming.
- State and transition modeling.
- Shortest path algorithms.
- Graph optimization.
- Path reconstruction.
- Algorithm-specific validation.

Primary technology:

- Python Standard Library

Locations:

    labs/
    src/graph_dp/

Initial implementations may remain inside notebooks.

Reusable implementations may be extracted into
Python modules when required.

### 4.3 Data Layer

Responsibilities:

- Provide synthetic datasets.
- Define deterministic graph structures.
- Support edge case scenarios.
- Provide benchmark input datasets.
- Generate configurable synthetic graphs.

Locations:

    data/synthetic/
    tests/fixtures/

Small educational datasets may be defined directly
inside notebooks.

Larger or reusable datasets may be stored externally.

Real banking and customer data must never be used.

### 4.4 Evaluation Layer

Responsibilities:

- Validate algorithm correctness.
- Test graph modeling assumptions.
- Evaluate edge cases.
- Compare algorithm implementations.
- Analyze computational complexity.
- Measure execution time.
- Measure Python memory allocations.
- Evaluate scalability limitations.

Primary technologies:

- pytest
- NetworkX
- time.perf_counter
- tracemalloc

Locations:

    tests/
    labs/

### 4.5 Infrastructure Layer

Responsibilities:

- Manage Python versions.
- Resolve dependencies.
- Maintain dependency lock files.
- Configure development environments.
- Support containerized execution.
- Enforce code quality standards.

Primary technologies:

- Python 3.12
- uv
- TOML
- Docker
- Docker Compose
- Ruff
- Git

Configuration files:

    pyproject.toml
    uv.lock
    .python-version
    Dockerfile
    docker-compose.yaml
    .dockerignore
    .gitignore

## 5. Target Repository Structure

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
    |   |   |-- README.md
    |   |   |-- lab01_graph_fundamentals.ipynb
    |   |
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

This structure represents the target architecture.

Directories and modules must be introduced
incrementally when required.

## 6. Laboratory Architecture

Each laboratory exercise represents an independent
engineering problem.

A laboratory may contain:

- Business scenario.
- Learning objectives.
- Synthetic datasets.
- Graph modeling contracts.
- Algorithm implementations.
- Visualization.
- Correctness validation.
- Complexity analysis.
- Performance benchmarks.
- Engineering discussion.
- Student challenges.

Laboratories must not depend on the execution state
of other notebooks.

Shared Python modules may be used when justified.

## 7. Notebook Structure

The recommended notebook structure is:

- Section 00: Learning Objectives
- Section 01: Business Problem Definition
- Section 02: Dataset Definition
- Section 03: Graph Modeling
- Section 04: Algorithm Design
- Section 05: Python Implementation
- Section 06: Visualization
- Section 07: Correctness Validation
- Section 08: Edge Case Testing
- Section 09: Complexity Analysis
- Section 10: Performance Benchmark
- Section 11: Engineering Decision
- Section 12: Student Challenge
- Section 13: Summary and Key Takeaways

This structure is a reference template.

Sections may be added, removed, or reordered
according to laboratory requirements.

Each notebook must remain consistent with its
learning objectives.

## 8. Engineering Workflow

Each laboratory follows this engineering workflow:

    Business Problem Definition
                |
                v
         Graph Modeling
                |
                v
        Algorithm Selection
                |
                v
    State and Transition Design
          (if applicable)
                |
                v
       Python Implementation
                |
                v
       Correctness Validation
                |
                v
      Complexity and Benchmark
                |
                v
       Engineering Decision

An engineering decision must consider correctness,
performance, maintainability, scalability,
and business constraints.

## 9. Graph Modeling Contracts

Each laboratory should define its graph modeling
contract before implementation.

The contract may include:

- Vertex identity.
- Edge semantics.
- Edge direction.
- Edge weight semantics.
- Graph type.
- Self-loop policy.
- Duplicate edge policy.
- Isolated vertex handling.
- Invalid input handling.
- Business constraints.

Graph modeling contracts must be specific to
the business problem.

Different laboratory exercises may use different
graph types and policies.

## 10. Algorithm Implementation Strategy

Core algorithms should initially be implemented
using Python Standard Library data structures.

Recommended data structures include:

- list
- dict
- set
- tuple
- collections.deque
- collections.defaultdict
- heapq

Object-oriented design may be introduced when it
improves the solution.

Design patterns must not be introduced solely
to increase architectural complexity.

## 11. NetworkX Integration

NetworkX acts primarily as a reference implementation
and evaluation tool.

A typical validation workflow is:

1. Define a synthetic graph.
2. Implement the algorithm independently.
3. Execute the custom implementation.
4. Construct an equivalent NetworkX graph.
5. Execute the NetworkX reference implementation.
6. Compare semantically equivalent results.
7. Investigate unexpected differences.

NetworkX must not replace the core educational
algorithm implementation.

NetworkX results are not a substitute for
independent correctness tests.

## 12. Testing Architecture

Testing is divided into three levels.

### 12.1 Notebook-Level Validation

Use assertions and deterministic examples to
validate intermediate and final results.

### 12.2 Unit Testing

Use pytest for reusable Python implementations.

Tests should cover relevant scenarios such as:

- Expected behavior.
- Empty graphs.
- Isolated vertices.
- Invalid vertices.
- Duplicate edges.
- Self-loops.
- Disconnected graphs.
- Boundary conditions.

Expected behavior must follow the laboratory's
graph modeling contract.

### 12.3 Reference Validation

Compare custom implementations against trusted
reference implementations when applicable.

Equivalent results may have different ordering
or multiple valid solutions.

Validation must account for these differences.

## 13. Performance Evaluation Architecture

Performance evaluation separates:

- Dataset generation.
- Graph construction.
- Algorithm execution.
- Result validation.
- Memory allocation measurement.

Recommended measurements:

- Vertex count.
- Edge count.
- Graph density.
- Execution time.
- Peak traced memory.
- State count.
- Number of transitions.

Measurements must be repeated under controlled
conditions.

Correctness must be validated before benchmarking.

Memory tracing and execution time measurements
should be performed separately.

Benchmark results must include environment context.

## 14. Execution Architecture

### 14.1 Local Environment

    Windows Host
         |
         v
    uv Environment
         |
         v
    Local Virtual Environment
         |
         v
    Python 3.12
         |
         v
    JupyterLab

Dependencies are managed through pyproject.toml
and uv.lock.

### 14.2 Docker Environment

    Docker Compose
         |
         v
    Python 3.12 Slim Image
         |
         v
    uv Environment
         |
         v
    /opt/venv
         |
         v
    JupyterLab

Repository location:

    /workspace

Virtual environment location:

    /opt/venv

Published port:

    127.0.0.1:8888

Container user:

    labuser

The local repository is mounted into the container.

The local and container virtual environments
must remain isolated.

## 15. Cross-Environment Compatibility

Local and Docker environments should produce
semantically equivalent algorithm results.

Validation should include:

- Algorithm outputs.
- Graph construction.
- Notebook execution.
- Unit test results.

Execution time and memory measurements are not
expected to be identical across environments.

Operating system, hardware, Python patch versions,
and container overhead may affect measurements.

## 16. Notebook Reproducibility

Each completed notebook must execute successfully
from a clean kernel.

Notebook requirements:

- Explicit imports.
- Ordered execution dependencies.
- Deterministic datasets.
- Fixed random seeds where applicable.
- No hidden execution state.
- No machine-specific absolute paths.
- No authentication credentials.
- No dependency installation inside notebook cells.

Dependencies must be managed through uv.

## 17. Classroom and Extended Exercises

Each laboratory should distinguish between:

### Core Classroom Exercise

Contains essential concepts and implementation
steps required during the training session.

### Extended Exercise

Contains additional benchmarks, advanced edge
cases, optimization tasks, and independent
student challenges.

Classroom exercises must remain achievable
within the allocated training time.

## 18. Security Boundaries

The project is intended for local educational use.

Security requirements:

- Synthetic datasets only.
- No confidential banking information.
- No real network configurations.
- No authentication credentials in source control.
- Jupyter authentication enabled.
- Localhost-only published notebook port.
- Non-root container execution.

The current Docker configuration is not intended
for public or production deployment.

## 19. Code Quality Standards

Source code must follow:

- Descriptive English identifiers.
- Consistent formatting.
- Explicit algorithm assumptions.
- Appropriate type hints.
- Clear function responsibilities.
- Minimal unnecessary abstraction.
- Meaningful validation and error handling.

Ruff is used for linting and formatting.

pytest is used for automated testing.

## 20. Architecture Evolution

The architecture may evolve as new laboratory
requirements emerge.

Possible future additions include:

- Shared graph data structures.
- Synthetic graph generators.
- Reusable benchmark utilities.
- Algorithm comparison modules.
- Shared validation utilities.
- Automated notebook execution.
- Continuous integration.

New components must be introduced only when
justified by actual project requirements.
