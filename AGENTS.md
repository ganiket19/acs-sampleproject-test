# Agent instructions

<!-- Add reviewed, human-owned instructions outside the ACS block. -->

<!-- ACS:BEGIN -->
## Repository inventory (generated)

These are observed file-layout signals, not mandatory engineering policies.

- Configuration: GitHub Actions workflows, Python project configuration
- dbt-style model layers: none recognized
- SQL files present: no
- Test directories present: yes
- Scoped AGENTS.md present: no

### Architecture and repository layout

- Languages and formats observed: Python, YAML
- Top-level directories: `.github/`, `src/`, `tests/`

### Supporting components

| Directory | Typical responsibility |
|---|---|
| `src/` | application source |
| `tests/` | tests and verification |

### Orchestration, configuration and entry points

- `.github/workflows/agent-context-sync.yml`
- `pyproject.toml`

### Development and validation

- Consult `README.md` for project-specific setup or conventions.
- Tracked test directories are present. Inspect their runner/configuration before running targeted tests.
- Use the repository's documented test and build commands where available; never invent deployment commands.

### Change review and operational safeguards

- Review existing human-owned instructions and relevant scoped AGENTS.md files before editing.
- Review impacts to interfaces, dependencies, deployment configuration and data contracts; keep proposals narrowly scoped.
- Use approved secret references and environments. Do not include credentials or sensitive source values in documentation or logs.
- Obtain appropriate review before executing job deployments, production DDL/DML or infrastructure changes.
- Treat candidate architecture, typical responsibilities and review suggestions as guidance to verify, not established repository policies.
<!-- ACS:END -->

<!-- ACS:COPILOT:BEGIN -->
## Repository guidance (Copilot-generated; review before merge)

<!-- ACS:COPILOT:FORMAT:2 -->
Interpretations are suggestions grounded in static signals; verify repository-specific claims before merge.

### Project overview and technology stack

- Observed: this is a small Python project with application source under src/sample and tests under tests; treat those directories as the primary code and verification areas. (Evidence: `src/sample/simple.py`, `tests/test_simple.py`)
- Observed: the repository includes a README and Python project configuration; consult them for project intent and declared packaging or tooling details before changing behavior. (Evidence: `README.md`, `pyproject.toml`)

### Architecture and component responsibilities

- Observed: src/sample contains a package initializer, a Python module, and a data file; inferred: the module is the likely implementation layer and the data file may be package content, so verify how it is used before changing packaging or resource access. (Evidence: `src/sample/__init__.py`, `src/sample/simple.py`, `src/sample/package_data.dat`)
- Observed: GitHub workflow files include an agent-context sync workflow and upstream release and test workflows; their responsibilities and relationships should be confirmed from their definitions rather than assumed from their names. (Evidence: `.github/workflows/agent-context-sync.yml`, `.github/upstream-workflows/release.yml`, `.github/upstream-workflows/test.yml`)

### Data flow, interfaces and dependencies

- Observed: the inventory identifies no SQL files or model layers; no database or model-based flow is established by the available evidence. (Evidence: `src/sample/simple.py`)
- Candidate flow to verify: determine whether tests invoke functions in the sample module directly and whether those functions read the packaged data file; the file list alone does not establish either relationship. (Evidence: `src/sample/simple.py`, `src/sample/package_data.dat`, `tests/test_simple.py`)

### Implementation conventions and reusable patterns

- Observed: the Python package is rooted at src/sample, with simple.py as an implementation module; keep new package code aligned with this layout and check project configuration for packaging conventions first. (Evidence: `src/sample/__init__.py`, `src/sample/simple.py`, `pyproject.toml`)
- Observed: package_data.dat sits beside the Python package modules; before modifying it, verify whether it is consumed at runtime and whether packaging configuration includes it in distributions. (Evidence: `src/sample/package_data.dat`, `pyproject.toml`)
- Observed: noxfile.py is present and the inventory flags a possible test/assertion signal there; inspect its sessions and their relationship to project configuration before relying on them as validation paths. (Evidence: `noxfile.py`, `pyproject.toml`)

### Orchestration, configuration and deployment

- Observed: an agent-context sync workflow is under .github/workflows and is the only listed changed file; review its diff for scope, triggers, and generated-file effects before making related edits. (Evidence: `.github/workflows/agent-context-sync.yml`)
- Observed: upstream workflow files are separately located under .github/upstream-workflows; verify whether and how they are activated or synchronized before assuming they run as repository workflows. (Evidence: `.github/upstream-workflows/release.yml`, `.github/upstream-workflows/test.yml`, `.github/workflows/agent-context-sync.yml`)

### Testing, data quality and troubleshooting

- Observed: tests/test_simple.py is the listed focused test module; use its existing cases to understand expected behavior and add or adjust focused coverage when changing the sample implementation. (Evidence: `tests/test_simple.py`, `src/sample/simple.py`)
- Recommended: inspect the project configuration and nox sessions to identify supported formatting, lint, build, and test checks; the available file inventory does not establish exact commands or which checks succeed. (Evidence: `pyproject.toml`, `noxfile.py`)

### Security and change-review guidance

- The file inventory provides no evidence about secrets, external services, or security controls; when changing workflow or package behavior, review the actual definitions and data handling rather than inferring protections from filenames. (Evidence: `.github/workflows/agent-context-sync.yml`, `src/sample/simple.py`, `pyproject.toml`)

<!-- ACS:COPILOT:END -->
