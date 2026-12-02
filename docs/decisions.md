
# Engineering Decision Records

## 1. Purpose

This document records the engineering and architectural
decisions made throughout the project.

Each decision includes its context, rationale,
alternatives, and consequences.

Decisions may be revised when new technical requirements
or evidence become available.

---

## ADR-001: Python Version

Status: Accepted

### Context

The project requires a stable and supported Python
version across local and container environments.

### Decision

Use Python 3.12 with the following version constraint:

    >=3.12,<3.13

### Rationale

- Stable Python ecosystem.
- Compatibility with scientific libraries.
- Consistent minor version across environments.
- Reduced compatibility risks.

### Consequences

- Python 3.13 and later are not currently supported.
- Patch version differences are permitted.
- Future Python upgrades require validation.

---

## ADR-002: Dependency Management

Status: Accepted

### Decision

Use uv as the package and environment manager.

Use pyproject.toml for project configuration and
uv.lock for dependency resolution.

### Alternatives

- pip and requirements.txt
- Poetry
- Conda

### Rationale

- Fast dependency resolution.
- Integrated virtual environment management.
- Lock file support.
- Consistent local and Docker workflows.

### Consequences

- Contributors must install uv.
- The lock file must be committed to version control.
- Dependency changes require lock file validation.

---

## ADR-003: Dependency Separation

Status: Accepted

### Decision

Separate runtime dependencies from development
dependencies.

Runtime dependencies:

- NetworkX
- Matplotlib

Development dependencies:

- JupyterLab
- IPykernel
- pytest
- Ruff

### Rationale

- Explicit dependency responsibilities.
- Reduced unnecessary runtime dependencies.
- Improved maintainability.
- Support for future runtime-only Docker images.

### Consequences

The current educational Docker image includes both
runtime and development dependencies.

---

## ADR-004: Containerized Development

Status: Accepted

### Decision

Support both local and Docker-based development.

Use Docker Compose to manage the containerized
development environment.

### Rationale

- Environment isolation.
- Simplified training setup.
- Consistent dependency installation.
- Reduced operating system compatibility issues.

### Consequences

- Docker introduces additional resource requirements.
- Docker availability depends on enterprise policies.
- Local execution remains a supported alternative.

---

## ADR-005: Container Virtual Environment Isolation

Status: Accepted

### Decision

Store the container virtual environment in:

    /opt/venv

Store the mounted project repository in:

    /workspace

### Rationale

Windows and Linux virtual environments are not
interchangeable.

Separating the container environment prevents the
repository bind mount from replacing Linux dependencies
with Windows-specific files.

### Consequences

Local and container virtual environments are maintained
independently.

---

## ADR-006: Container Security

Status: Accepted

### Decision

- Run JupyterLab as a non-root user.
- Bind the exposed port to localhost.
- Keep Jupyter authentication enabled.
- Exclude credentials from version control.

### Rationale

- Apply the principle of least privilege.
- Reduce unintended network exposure.
- Prevent unauthenticated notebook access.

### Consequences

The development environment is intended for local
educational use, not public production deployment.

---

## ADR-007: Notebook-Centered Learning

Status: Accepted

### Decision

Use Jupyter Notebooks as the primary educational
interface for laboratory exercises.

### Alternatives

- Standalone Python scripts.
- Console applications.
- Web applications.

### Rationale

- Combine theory and implementation.
- Support incremental execution.
- Visualize graph structures.
- Display performance measurements.
- Improve instructor-led demonstrations.

### Consequences

- Notebook cells must remain logically ordered.
- Hidden execution dependencies must be avoided.
- Notebooks should execute successfully from a clean
  kernel.
- Reusable implementations may be extracted into
  Python modules when justified.

---

## ADR-008: Algorithm Implementation Strategy

Status: Accepted

### Decision

Implement core graph algorithms and dynamic programming
solutions using Python fundamentals before introducing
library-based solutions.

### Rationale

Participants must understand:

- Algorithm behavior.
- Internal data structures.
- State transitions.
- Computational complexity.
- Failure modes.
- Scalability limitations.

### Consequences

Educational implementations may be less optimized than
established production libraries.

Educational implementations must not automatically be
considered production-ready.

---

## ADR-009: NetworkX Usage

Status: Accepted

### Decision

Use NetworkX primarily for:

- Reference implementations.
- Graph visualization.
- Correctness validation.
- Algorithm result comparison.

### Rationale

Using high-level graph libraries too early can hide
important algorithmic concepts.

### Consequences

Core learning objectives must not depend exclusively
on NetworkX implementations.

---

## ADR-010: Synthetic Data Policy

Status: Accepted

### Decision

Use only synthetic datasets throughout the project.

### Rationale

- Protect customer privacy.
- Avoid exposure of confidential banking information.
- Support deterministic testing.
- Enable reproducible educational scenarios.

### Consequences

Synthetic datasets may not fully represent the
distribution and complexity of production banking data.

---

## ADR-011: Engineering Lifecycle

Status: Accepted

### Decision

Each laboratory exercise follows the engineering
lifecycle:

1. Business Problem Definition
2. Graph Modeling
3. Algorithm Selection
4. State and Transition Design, where applicable
5. Python Implementation
6. Correctness and Edge Case Testing
7. Complexity and Performance Analysis
8. Engineering Decision

### Rationale

Algorithm engineering requires more than implementing
an algorithm that returns an expected result.

Participants must understand why the solution is
correct, when it should be used, and where it fails.

### Consequences

Laboratory exercises require additional design,
validation, and evaluation activities.

---

## ADR-012: Testing Strategy

Status: Accepted

### Decision

Use pytest for automated testing of reusable
algorithm implementations.

Include notebook-level validation for instructional
examples.

Test scenarios should cover:

- Expected behavior.
- Empty graphs.
- Isolated vertices.
- Invalid input.
- Disconnected graphs.
- Boundary conditions.
- Algorithm-specific failure cases.

### Rationale

Correctness must be established before optimization.

### Consequences

Not every algorithm requires every edge case.

Test coverage must reflect the algorithm contract
and graph modeling assumptions.

---

## ADR-013: Performance Measurement

Status: Accepted

### Decision

Evaluate algorithm performance using:

- Theoretical time complexity.
- Theoretical space complexity.
- Execution time.
- Python allocation measurements.
- Input size.
- Graph density.
- State space size, where applicable.

Use Python standard library tools:

- time.perf_counter
- tracemalloc

### Rationale

Theoretical complexity alone does not fully describe
observed runtime behavior.

### Consequences

- Benchmarks must use controlled input datasets.
- Measurements should be repeated.
- Setup time should be separated from execution time.
- Local and Docker results must be interpreted separately.
- tracemalloc does not measure total process memory.
- Benchmark results are environment-dependent.

---

## ADR-014: Classroom Scope Management

Status: Accepted

### Decision

Separate each laboratory exercise into two levels:

### Core Classroom Exercise

Essential learning objectives that can be completed
within the allocated training session.

### Extended Exercise

Additional implementation, optimization, testing,
and research activities.

### Rationale

The participant profile is unknown and the training
duration is limited.

### Consequences

Not every notebook section must be completed during
the live training session.

Extended exercises may be completed independently.

---

## ADR-015: Architecture Simplicity

Status: Accepted

### Decision

Introduce architectural abstractions only when they
provide measurable educational or engineering value.

Apply SOLID principles and design patterns where
appropriate, not as mandatory requirements.

### Rationale

Excessive abstraction can hide algorithmic concepts
and increase cognitive load.

### Consequences

- Initial implementations may use functions and
  standard Python data structures.
- Reusable components may later be moved into modules.
- Classes and design patterns require justification.

---

## ADR-016: Code Quality

Status: Accepted

### Decision

Use Ruff for linting and formatting.

Use descriptive English identifiers and maintain
consistent Python coding conventions.

### Rationale

Algorithm implementations should be readable,
maintainable, and understandable.

### Consequences

Code quality checks should be completed before
publishing laboratory exercises.

---

## ADR-017: Incremental Development

Status: Accepted

### Decision

Develop the project incrementally.

Complete and validate each development stage before
starting the next stage.

### Rationale

- Reduce integration risks.
- Improve traceability.
- Simplify troubleshooting.
- Prevent unnecessary implementation complexity.

### Consequences

Future laboratory directories and abstractions should
not be implemented before they are needed.

---

## ADR-018: Graph Modeling Contracts

Status: Proposed

### Decision

Define an explicit graph modeling contract for each lab.

The contract should specify:

- Directed or undirected graph.
- Weighted or unweighted graph.
- Simple graph or multigraph.
- Self-loop policy.
- Duplicate edge policy.
- Vertex identity.
- Weight semantics.
- Invalid input handling.

### Rationale

Algorithm correctness depends on the underlying
graph representation and modeling assumptions.

### Consequences

Each laboratory exercise must define its graph contract
before implementing algorithms.

---

## Decision Summary

| ADR     | Decision                      | Status   |
| ------- | ----------------------------- | -------- |
| ADR-001 | Python 3.12                   | Accepted |
| ADR-002 | uv Dependency Management      | Accepted |
| ADR-003 | Dependency Separation         | Accepted |
| ADR-004 | Containerized Development     | Accepted |
| ADR-005 | Virtual Environment Isolation | Accepted |
| ADR-006 | Container Security            | Accepted |
| ADR-007 | Notebook-Centered Learning    | Accepted |
| ADR-008 | Algorithm Implementation      | Accepted |
| ADR-009 | NetworkX Usage                | Accepted |
| ADR-010 | Synthetic Data Policy         | Accepted |
| ADR-011 | Engineering Lifecycle         | Accepted |
| ADR-012 | Testing Strategy              | Accepted |
| ADR-013 | Performance Measurement       | Accepted |
| ADR-014 | Classroom Scope Management    | Accepted |
| ADR-015 | Architecture Simplicity       | Accepted |
| ADR-016 | Code Quality                  | Accepted |
| ADR-017 | Incremental Development       | Accepted |
| ADR-018 | Graph Modeling Contracts      | Proposed |
