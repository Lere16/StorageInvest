# StorageInvest

Battery dispatch and storage investment modeling. Dispatch optimization is built
with [linopy](https://linopy.readthedocs.io/) and solved with the open-source
[HiGHS](https://highs.dev/) solver; `main.py` runs the full pipeline (dispatch
cases, sensitivities, configuration sweep, hurdle rate, and the investment
frontier).

## Requirements

- Python **3.10–3.12** (the lock file is built against 3.10)
- [Poetry](https://python-poetry.org/docs/#installation) 2.x for dependency management

## Setup

Dependencies are pinned in `pyproject.toml` and locked in `poetry.lock`, so a
fresh checkout reproduces the exact same environment:

```bash
poetry install
```

This creates a virtual environment with every dependency, including the HiGHS
solver (`highspy`). No solver license is required.

> **Note:** `linopy 0.7.x` requires `numpy < 2`, so the environment pins
> `numpy 1.26.x`. This is handled automatically by the lock file.

## Running

```bash
poetry run python main.py
```

### Choosing a solver (optional)

By default the dispatch model uses HiGHS. To use a different solver that linopy
supports (e.g. a licensed Gurobi install), set:

```bash
# bash
LINOPY_SOLVER=gurobi poetry run python main.py
```

```powershell
# PowerShell
$env:LINOPY_SOLVER = "gurobi"; poetry run python main.py
```

## Project layout

| Path                 | Purpose                                              |
| -------------------- | ---------------------------------------------------- |
| `main.py`            | Entry point — runs the full dispatch + investment pipeline |
| `core.py`            | High-level orchestration functions                   |
| `storage_dispatch/`  | linopy dispatch model (`batterydispatch.py`)         |
| `investment/`        | Hurdle rate, NPV, and investment-frontier modules    |
| `results_analysis.py`| Plotting and results analysis                        |
| `data/`              | Input scenarios, load, and price data                |
| `results/`           | Generated outputs                                    |
