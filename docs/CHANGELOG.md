
# Changelog

All notable changes to the Enterprise Graph DP Labs
project will be documented in this file.

The format is based on Keep a Changelog.

The project follows Semantic Versioning.

## [Unreleased]

### Added

#### Project Infrastructure

- Initialized the enterprise-graph-dp-labs repository.
- Introduced Python 3.12 as the target Python version.
- Introduced uv for dependency and environment management.
- Added pyproject.toml for centralized project configuration.
- Added uv.lock for reproducible dependency resolution.
- Created the local Python virtual environment.
- Initialized Git version control.

#### Dependency Management

- Added NetworkX for graph reference validation.
- Added Matplotlib for graph visualization.
- Added JupyterLab as the primary learning environment.
- Added IPykernel for notebook execution.
- Added pytest for automated testing.
- Added Ruff for linting and formatting.
- Introduced separate runtime and development
  dependency groups.

#### Docker Infrastructure

- Added Dockerfile for containerized development.
- Added docker-compose.yaml for container management.
- Introduced a Python 3.12 Slim base image.
- Configured uv-based dependency installation.
- Introduced an isolated container virtual environment.
- Configured repository bind mounting.
- Added non-root container execution.
- Configured localhost-only JupyterLab port mapping.
- Preserved JupyterLab authentication.
- Added .dockerignore.
- Added .gitignore.

#### Project Documentation

- Added docs/project-context.md.
- Added docs/decisions.md.
- Added docs/architecture.md.
- Added docs/tasks.md.
- Added root README.md.
- Added CHANGELOG.md.

#### Engineering Standards

- Introduced Notebook-Centered Modular Architecture.
- Defined the applied algorithm engineering lifecycle.
- Introduced Architecture Decision Records.
- Defined the synthetic data policy.
- Defined the algorithm implementation strategy.
- Defined the correctness validation strategy.
- Defined the performance measurement strategy.
- Defined notebook reproducibility requirements.
- Defined local and Docker execution requirements.
- Introduced core classroom and extended exercise
  classifications.
- Defined the initial laboratory development roadmap.
- Defined the laboratory acceptance criteria.
- Defined the project risk register.
- Defined the laboratory Definition of Done.

### Changed

- Restricted the supported Python version to
  Python 3.12.x.
- Configured project-wide Ruff rules.
- Configured project-wide pytest settings.

### Security

- Established a synthetic-data-only policy.
- Prohibited the inclusion of real banking records.
- Prohibited the inclusion of customer information.
- Prohibited the inclusion of authentication credentials.
- Configured non-root container execution.
- Restricted JupyterLab port exposure to localhost.
- Preserved notebook server authentication.

---

## Planned Initial Release

Target version: 0.1.0

The initial release is expected to include:

- Validated project infrastructure.
- Complete repository documentation.
- LAB 01 - Banking Transaction Graph.
- Adjacency List implementation.
- Adjacency Matrix implementation.
- Vertex degree analysis.
- Graph density analysis.
- Graph visualization.
- Correctness and edge case validation.
- NetworkX reference validation.
- Time and space complexity analysis.
- Performance benchmarks.
- Engineering recommendations.
- Local and Docker execution validation.

The release will be created only after all applicable
acceptance criteria have been satisfied.

---

## Versioning Policy

The project uses the following version format:

    MAJOR.MINOR.PATCH

### MAJOR

Breaking changes to established public interfaces
or architectural contracts.

### MINOR

Backward-compatible additions, including new laboratory
exercises and significant educational capabilities.

### PATCH

Backward-compatible corrections and improvements,
including:

- Algorithm bug fixes.
- Documentation corrections.
- Test improvements.
- Minor configuration fixes.
- Visualization corrections.

---

## Changelog Categories

Future changes should use the following categories
when applicable:

| Category   | Description                       |
| ---------- | --------------------------------- |
| Added      | New features and capabilities     |
| Changed    | Changes to existing functionality |
| Deprecated | Features scheduled for removal    |
| Removed    | Removed functionality             |
| Fixed      | Bug fixes and corrections         |
| Security   | Security-related improvements     |

---

## Release Policy

A release must satisfy the applicable requirements:

- Laboratory acceptance criteria are satisfied.
- Notebook execution is validated.
- Automated tests pass where applicable.
- Dependency lock validation succeeds.
- Code quality checks pass.
- Documentation is up to date.
- Security requirements are satisfied.
- Release notes are reviewed.
- Publishing is explicitly approved.

No release should be created solely because an
implementation has been written.

Correctness, reproducibility, and engineering quality
must be established before publishing.
