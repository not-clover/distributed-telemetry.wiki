
## 1. The repository at a glance

```
distributed-telemetry/
├── src/cellpulse/            ← the Python package: all project code lives here
│   ├── __init__.py           ← makes it a package; holds the version number
│   ├── py.typed              ← marker: "this package ships type hints"
│   ├── agent/                ← simulates cells and sends their KPIs
│   ├── collector/            ← receives KPIs over gRPC, exposes them to Prometheus
│   ├── detector/             ← the ML: reads Prometheus, flags anomalous cells
│   └── v1/                   ← generated gRPC/protobuf code (created by `make proto`)
├── tests/                    ← automated tests (pytest)
├── proto/cellpulse/v1/       ← the API contract (telemetry.proto)
├── deploy/                   ← running the whole system: Docker Compose, Prometheus, Grafana
├── edge-agent/               ← C++ agent (separate project, planned after v1.0)
├── docs/                     ← documentation templates
├── .github/                  ← GitHub automation: workflows, issue/PR templates, bots
├── pyproject.toml            ← Python project settings + settings for all Python tools
├── Makefile                  ← short commands for common tasks (make dev, make test, …)
├── Dockerfile                ← how to build the project's container image
├── .pre-commit-config.yaml   ← checks that run on every git commit
├── .gitignore / .dockerignore / .editorconfig
├── release-please-config.json / .release-please-manifest.json
└── README.md, CONTRIBUTING.md, CONTRIBUTORS.md, CODE_OF_CONDUCT.md, SECURITY.md, LICENSE
```

The repo is really **three projects in one**, sharing one contract:

| Project | Folder | Language | Built with |
|---|---|---|---|
| CellPulse (agent, collector, detector) | `src/`, `tests/` | Python | pip + hatchling |
| The API contract | `proto/` | Protocol Buffers | `protoc` (generates code) |
| Edge agent | `edge-agent/` | C++ | CMake |


## 2. Which tool reads which file

```
pyproject.toml ──► pip / hatchling   (install, build the wheel)
               ├─► ruff              (lint + format rules)
               ├─► mypy              (type-checking rules)
               ├─► pytest + coverage (test settings)
               └─► release-please    (updates the version number)

proto/…/telemetry.proto ──► protoc (`make proto`) ──► src/cellpulse/v1/*_pb2*.py

Makefile ──► runs pip, protoc, ruff, mypy, pytest, docker compose, cmake for you

.pre-commit-config.yaml ──► git (runs at every commit)
Dockerfile + .dockerignore ──► docker build ──► the cellpulse image
deploy/docker-compose.yml ──► docker compose (`make up`) ──► the running system
.github/workflows/*.yml ──► GitHub Actions (CI on every PR)
```

## 3. `src/cellpulse/`: the application code

### `__init__.py`
```python
"""CellPulse: distributed telemetry for simulated 5G radio cells."""

__version__ = "0.0.0"  # x-release-please-version
```
- The docstring describes the package.
- `__version__` is the version number other code can read (`cellpulse.__version__`).
- The comment `# x-release-please-version` is a **marker**: release-please searches for it and updates the number on each release.

### `py.typed`
An empty file. Its existence tells mypy and other tools that this package ships type hints (a standard called PEP 561).

### `agent/`, `collector/`, `detector/`
Each component is a subpackage with two files:
- `__init__.py`: a one-line docstring saying what the component does.
- `__main__.py`: the component's entry point. **Currently a stub**: it parses `--version`, logs "not implemented yet" and exits.

The stub code, line by line (all three are the same apart from names):
```python
from __future__ import annotations      # type hints aren't evaluated at runtime (modern habit)

import argparse                         # standard library: command-line arguments
import logging                          # standard library: log messages
import sys

from cellpulse import __version__       # read the version from the package

log = logging.getLogger("cellpulse.agent")   # a named logger; dots form a hierarchy


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(prog="cellpulse-agent", description=__doc__)
    parser.add_argument("--version", action="version", version=f"%(prog)s {__version__}")
    return parser


def main(argv: list[str] | None = None) -> int:
    build_parser().parse_args(argv)
    logging.basicConfig(level=logging.INFO, format="%(asctime)s %(name)s %(levelname)s %(message)s")
    log.warning("cellpulse-agent is not implemented yet")
    return 0                            # exit code: 0 means success


if __name__ == "__main__":              # only true when run directly, not when imported
    sys.exit(main())
```
Design choices worth knowing:
- **`main()` takes `argv` as a parameter** instead of reading `sys.argv` directly, so tests can call `main([])` without touching the real command line.
- **`main()` returns an exit code** instead of calling `sys.exit` itself, so tests can check the return value.
- **`build_parser()` is separate**, so new options can be added and tested in one place.

| Component | Command | Will do |
|---|---|---|
| `agent/` | `cellpulse-agent` | simulate N cells at one site, inject faults, write ground truth, stream KPI batches over gRPC |
| `collector/` | `cellpulse-collector` | receive KPI batches over gRPC (port 50051), expose them as Prometheus metrics (port 9100) |
| `detector/` | `cellpulse-detector` | read KPI history from Prometheus, score each cell, expose anomaly scores (port 9101) |

### `v1/`: generated code
- `__init__.py` is committed and only contains a docstring: "Generated gRPC/protobuf code … do not edit".
- `make proto` generates three more files here, which are **not committed** (they're in `.gitignore`):

| File | Contains |
|---|---|
| `telemetry_pb2.py` | Python classes for each message: `CellKpi`, `KpiBatch`, … |
| `telemetry_pb2.pyi` | type stubs so mypy and VS Code know what fields those classes have |
| `telemetry_pb2_grpc.py` | gRPC client stub (for the agent) and server base class (for the collector) |

**Why not commit generated code?** The `.proto` file is the single source of truth. If both the source and its output were committed, they could drift apart. The cost: after every fresh clone you must run `make proto` (which `make dev` does) before the tests can run.

The folder is called `v1` because the proto package is `cellpulse.v1`. A breaking change to the API would create `cellpulse.v2` alongside it.

## 4. `tests/`

### `test_smoke.py`
**Smoke tests** are quick checks that the basics work at all ("does it turn on without smoke coming out?"). There are 5:

| Test | Checks |
|---|---|
| `test_version_is_semver` | `__version__` has the form X.Y.Z with numbers |
| `test_entry_point_runs[agent]` | the agent's `main([])` runs and returns 0 |
| `test_entry_point_runs[collector]` | same for the collector |
| `test_entry_point_runs[detector]` | same for the detector |
| `test_kpi_batch_round_trip` | build a `KpiBatch`, convert it to bytes, decode it back, check the values survived |

Things to notice:
- **`@pytest.mark.parametrize("component", COMPONENTS)`** turns one test function into one test per item in the list. That's why there are 3 entry-point tests.
- **`importlib.import_module(f"cellpulse.{component}.__main__")`** imports a module from a string, so the same test can load each component.
- **`pytest.approx(42.5)`** compares decimals safely, because floating-point numbers can differ by tiny rounding errors.
- **`telemetry_pb2` is imported at the top of the file.** If `make proto` hasn't run, the import fails and *every* test in the file fails, not just the proto one.

pytest finds tests automatically: files named `test_*.py` in `tests/` (set by `testpaths` in `pyproject.toml`), and functions named `test_*`.

## 5. `pyproject.toml`: project and tool settings

One file configures the project *and* all the Python tools.

| Section | What it configures |
|---|---|
| `[build-system]` | which tool builds the package: hatchling |
| `[project]` | name, version, description, Python version (3.12+), runtime dependencies |
| `[project.optional-dependencies]` | the `dev` extras: grpcio-tools, pytest (+ asyncio and coverage plugins), ruff, mypy, pre-commit |
| `[project.scripts]` | the three terminal commands |
| `[tool.hatch.build.targets.wheel]` | what goes into the wheel; force-includes the generated proto files, because hatchling skips git-ignored files by default |
| `[tool.ruff]` / `[tool.ruff.lint]` | 100-character lines, Python 3.12 syntax, which lint rule sets are on; generated code excluded |
| `[tool.mypy]` | strict type checking; generated code and `grpc` (which has no type hints) are exempted in `[[tool.mypy.overrides]]` |
| `[tool.pytest.ini_options]` | where tests live, async test support, always measure coverage |
| `[tool.coverage.run]` | don't count generated code in coverage |

**Runtime dependencies:**

| Package | Used for |
|---|---|
| `grpcio` | gRPC: agent ↔ collector communication |
| `protobuf` | encoding and decoding the messages |
| `prometheus-client` | exposing metrics on `/metrics` for Prometheus to scrape |
| `httpx` | HTTP client: the detector will query Prometheus's API |

**Ruff rule sets** (`select = [...]`):

| Code | Checks |
|---|---|
| `E`, `W` | style errors and warnings (pycodestyle) |
| `F` | real errors: unused imports, undefined names (pyflakes) |
| `I` | import ordering |
| `B` | common bug patterns (e.g. a mutable default argument `def f(x=[])`) |
| `UP` | use modern Python syntax (`list[int]`, not `List[int]`) |
| `SIM` | code that can be simplified |
| `N` | naming conventions (`snake_case` functions, `PascalCase` classes) |
| `RUF` | ruff's own extra rules |

## 6. `Makefile`: short commands for common tasks

`make <target>` runs a named recipe. Plain `make` shows the list.

| Target | Does |
|---|---|
| `make dev` | create `.venv` (only if missing), install the project + dev tools, generate proto code, install the git hooks |
| `make proto` | generate the Python code in `src/cellpulse/v1/` from `proto/` |
| `make lint` | check: ruff lint + ruff format check + mypy (changes nothing) |
| `make fmt` | fix: ruff auto-fix + ruff format |
| `make test` | run pytest with coverage |
| `make up` | build and start the whole system in Docker, in the background |
| `make down` | stop the system and delete its stored data |
| `make logs` | follow the live logs of all containers |
| `make cpp` | configure, build and test the C++ edge agent |

How it works:
- **Variables:** `PY ?= python3` (`?=` sets a default you can override: `make dev PY=python3.13`), `BIN := .venv/bin`. Every command uses `$(BIN)/pip`, `$(BIN)/pytest` etc., so tools always run from the venv, even if you forgot to activate it.
- **File targets:** `dev` depends on `.venv/bin/activate`. If that file exists, make skips creating the venv. This "only do work if the output is missing" behaviour is what make was invented for.
- **`.PHONY`:** marks targets that aren't files, so they always run.
- **The help menu:** `make help` greps the Makefile for `## description` comments and prints them.
- **Recipes must be indented with a real tab**, not spaces (hence the `[Makefile]` rule in `.editorconfig`).
- **CI reuses the Makefile:** CI has no `.venv`, so it runs `make proto BIN="$(dirname "$(which python)")"`, overriding `BIN` to point at the runner's Python.

## 7. Code-quality and editor configuration

### `.pre-commit-config.yaml`
Checks that run **automatically at every `git commit`** (installed into `.git/hooks/` by `make dev`). Each hook has a pinned `rev` (version), so everyone runs identical checks.

| Hook | Does |
|---|---|
| `trailing-whitespace` | removes spaces at line ends |
| `end-of-file-fixer` | every file ends with exactly one newline |
| `check-yaml`, `check-json` | rejects invalid YAML/JSON |
| `check-added-large-files` | blocks accidentally committing big files |
| `detect-private-key` | blocks committing secret keys |
| `ruff` (`--fix`), `ruff-format` | lint and format Python, same as `make fmt` |

If a hook *changes* a file, the commit stops; run `git add -A` and commit again.

### `.editorconfig`
Tells editors how to save files: UTF-8, **LF** line endings, final newline, no trailing spaces, 4-space indents (2 for YAML/JSON/proto/Markdown, a tab for the Makefile). VS Code needs the "EditorConfig" extension to follow it.

### `.gitignore`
Files Git never tracks: Python caches (`__pycache__/`, `.mypy_cache/`, …), the venv (`.venv/`), build output, test and coverage output (`.coverage`, `coverage.xml`), **generated proto code**, editor folders (`.vscode/`, `.idea/`), `.env` files, and C++ build folders.

### `.dockerignore`
Files Docker should not send into an image build: `.git`, `.venv`, caches, `docs`, `deploy`, `tests`, `edge-agent`, and all Markdown **except** `README.md` (which `pyproject.toml` needs, because `readme = "README.md"`). This keeps builds fast and images small.

## 8. `proto/`: the API contract

`proto/cellpulse/v1/telemetry.proto` defines the messages the agent and collector exchange (`CellKpi`, `KpiBatch`, `StreamSummary`, `HealthRequest`, `HealthResponse`) and the service (`TelemetryService` with `StreamKpis` and `Health`). It's language-neutral: the same file generates Python code now and C++ code for the edge agent later. Status: **PROPOSED**. Details are on the API contract page.

## 9. Running the system: `Dockerfile` and `deploy/`

### `Dockerfile`
Builds **one image with three commands** (agent, collector, detector) in two stages:
1. **build stage:** installs grpcio-tools, copies the source, generates the proto code, builds a wheel.
2. **runtime stage:** a fresh slim Python image that only installs the wheel, so no build tools end up in the final image. It runs as a non-root user (`cellpulse`), exposes ports 50051 (collector gRPC), 9100 (collector metrics) and 9101 (detector metrics), and starts the collector by default.

### `deploy/`

| File | Purpose |
|---|---|
| `docker-compose.yml` | defines the whole system: 1 collector, 3 agents (sites a, b, c), the detector, Prometheus (port 9090) and Grafana (port 3000) |
| `prometheus/prometheus.yml` | Prometheus settings: scrape every 5 s; find collectors through DNS (port 9100) and the detector at `detector:9101` |
| `grafana/provisioning/datasources/prometheus.yml` | connects Grafana to Prometheus automatically |
| `grafana/provisioning/dashboards/cellpulse.yml` | tells Grafana to load dashboards from the dashboards folder |
| `grafana/dashboards/README.md` | placeholder: exported dashboard JSON files go here |

Details are on the Running the stack and Architecture pages.

## 10. `.github/`: GitHub automation

| Path | Purpose |
|---|---|
| `workflows/ci.yml` | on every PR and push to main: lint + types, tests on Python 3.12 and 3.13, Docker build |
| `workflows/pr-hygiene.yml` | PR title format, linked issue, auto-labels |
| `workflows/codeql.yml` | security scanning (on PRs, pushes and weekly) |
| `workflows/edge-agent.yml` | C++ build and tests on Linux and Windows, formatting check; only when `edge-agent/` changes |
| `workflows/docker-publish.yml` | on push to main and version tags: publish the image to GitHub's container registry (GHCR) |
| `workflows/release-please.yml` | on push to main: maintain the release PR (version + changelog) |
| `dependabot.yml` | weekly (Saturday) dependency-update PRs for pip, GitHub Actions and Docker |
| `labeler.yml` | folder → `component:*` label mapping |
| `CODEOWNERS` | automatic review requests per path |
| `pull_request_template.md` | the PR description template |
| `ISSUE_TEMPLATE/` | the four issue forms and `config.yml` |
| `DISCUSSION_TEMPLATE/standups.yml` | async stand-up form for Discussions |

Details are on the Contributing & Git workflow and CI/CD pages.

## 11. `edge-agent/`: the C++ agent

A separate C++20 project, owned by @AnvikaVihaan, planned after v1.0. It will speak the same protocol as the Python agent.

| Path | Purpose |
|---|---|
| `CMakeLists.txt` | build instructions: a core library (all logic, testable), a thin `edge-agent` executable, unit tests with GoogleTest (downloaded automatically), strict compiler warnings |
| `include/edge_agent/version.hpp` | header: declares `version()` |
| `src/version.cpp` | implementation: returns the version set in CMakeLists.txt |
| `src/main.cpp` | the program: prints its version and "not implemented yet" |
| `tests/test_version.cpp` | 2 GoogleTest tests: the version isn't empty and has three parts |
| `.clang-format` | C++ formatting rules (Google style, 4-space indents, 100 columns) |
| `README.md` | build instructions and layout |

Build and test it with `make cpp`.

## 12. Root documentation files

| File | Purpose |
|---|---|
| `README.md` | the project's front page on GitHub |
| `CONTRIBUTING.md` | short version of the contribution workflow |
| `CONTRIBUTORS.md` | who works on the project and their roles |
| `CODE_OF_CONDUCT.md` | behaviour expectations (Contributor Covenant 2.1) |
| `SECURITY.md` | how to report vulnerabilities privately; notes that agent↔collector traffic isn't encrypted yet |
| `LICENSE` | MIT: anyone may use, copy and modify the code, with attribution |
| `docs/0000-template.md` | template for writing Architecture Decision Records |

### Release files
| File | Purpose |
|---|---|
| `release-please-config.json` | release-please settings: Python project, `v` prefix on tags, also update the version in `src/cellpulse/__init__.py` |
| `.release-please-manifest.json` | the current released version (`0.0.0` until the first release) |

## 13. Files that appear locally (not in Git)

After `make dev` and `make test` you'll also see these. They're all ignored by Git:

| Path | Created by | What it is |
|---|---|---|
| `.venv/` | `make dev` | the virtual environment |
| `src/cellpulse/v1/telemetry_pb2*.py(i)` | `make proto` | generated proto code |
| `__pycache__/` | Python | compiled bytecode cache |
| `.pytest_cache/`, `.mypy_cache/`, `.ruff_cache/` | the tools | caches to make reruns faster |
| `.coverage`, `coverage.xml` | pytest-cov | coverage data (`coverage.xml` is read by CI) |
| `edge-agent/build/` | `make cpp` | C++ build output |

## 14. Where new code goes

- **Component code** goes in its component's folder, split into modules by responsibility, e.g. `src/cellpulse/agent/simulator.py`, `src/cellpulse/agent/faults.py`. `__main__.py` stays thin: it parses arguments and calls into those modules.
- **Code shared by several components** goes in a module directly under `src/cellpulse/`.
- **Tests** go in `tests/`, one file per module: `tests/test_simulator.py` tests `agent/simulator.py`.
- **New dependencies** go in `pyproject.toml`: runtime ones in `dependencies`, development-only ones in `dev`.
- **Generated data** (simulated datasets, model files) never goes in Git. Add the folder (e.g. `data/`) to `.gitignore` first.
- **Never edit** `src/cellpulse/v1/*_pb2*` files. Change the `.proto` and run `make proto`.