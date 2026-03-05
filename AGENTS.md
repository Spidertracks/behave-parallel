# AGENTS.md — behave-parallel

## OVERVIEW
Fork of [behave](https://github.com/behave/behave) (Python BDD test runner) adding multiprocessing parallel execution.
Adds two CLI flags: `--processes N` and `--parallel-element (scenario|feature)`.
Master/worker architecture: master scans features → puts jobs into a `JoinableQueue` → worker processes poll and execute.
Upstream PR never merged: https://github.com/behave/behave/pull/616.
Python 2.7 + 3.x compatible (uses `six`).

## STRUCTURE
```
behave/              # Core behave package
  runner_mp.py       # *** KEY FILE: all multiprocessing code ***
  __main__.py        # Entry point — selects runner class based on --processes flag
  configuration.py   # CLI options incl. --processes / --parallel-element
  runner.py          # Base Runner (extended by MultiProcRunner)
  model.py           # Feature/Scenario/ScenarioOutline model objects
  parser.py          # Gherkin feature file parser
  formatter/         # Output formatters (pretty, json, progress, etc.)
  reporter/          # Summary + JUnit reporters
behave4cmd0/         # Step library for behave's own BDD self-tests
features/            # BDD tests for behave itself
  parallel_ability.feature  # Tests for --processes / --parallel-element
examples/
  parallel_resources/       # Example: sharing resources between workers via Queue
test/                # pytest unit tests
tests/               # Additional pytest tests (unit + issue regressions)
tox.ini              # Multi-env test matrix
setup.py             # Package config (name=behave, version=1.2.7.dev0)
```

## WHERE TO LOOK
- **Parallel logic**: `behave/runner_mp.py` — all three classes live here
- **CLI flags**: `behave/configuration.py` lines ~93–104 (`--processes`, `--parallel-element`)
- **Runner selection**: `behave/__main__.py` `main()` — picks `MultiProcRunner_Scenario` or `MultiProcRunner_Feature`
- **@serial tag handling**: `runner_mp.py` `MultiProcRunner_Scenario.scan_features()` — features tagged `@serial` are queued as a whole, not split
- **Parallel BDD tests**: `features/parallel_ability.feature`
- **Resource sharing example**: `examples/parallel_resources/` — shows `multiprocessing.Queue` pattern for worker-safe resource pools

## CONVENTIONS
- All parallel code isolated to `runner_mp.py`; upstream behave code minimally modified
- `@serial` tag on a Feature → entire feature runs in one worker process in scenario order
- Context is NOT shared across workers — only picklable objects survive inter-process transfer; complex objects (non-picklable) cause `__new__` errors
- Background runs once per scenario per worker (not shared)
- Workers report results back via `resultsq` (a `multiprocessing.Queue`); master aggregates and formats output
- `six` used throughout for Py2/Py3 compat; `import queue` abstracted via `six.PY2` check
- Tests follow upstream behave style: pytest for unit tests, behave self-tests for integration

## COMMANDS
```bash
# Run with parallel execution
behave --processes 4 --parallel-element scenario

# Run with feature-level parallelism
behave --processes 4 --parallel-element feature

# Default (no flag) — serial behave behaviour unchanged
behave

# Unit tests
pytest test tests

# BDD self-tests
behave --format=progress features/
behave --format=progress features/parallel_ability.feature

# Full tox matrix
tox -e py37

# Install (dev mode)
pip install -e .
```

## DEPENDENCIES
Runtime:
- `parse >= 1.8.2` — step parameter parsing
- `parse_type >= 0.4.2`
- `six >= 1.11.0` — Py2/Py3 compat
- `colorama` — ANSI color on Windows
- `traceback2` (Py2 only), `enum34` (< Py3.4)

Test:
- `pytest >= 3.0`, `mock >= 1.1`, `PyHamcrest >= 1.8`, `path.py >= 10.1`
- `nose >= 1.3` (legacy)

## NOTES
- `MultiProcRunner` (abstract): owns `jobsq` (JoinableQueue) + `resultsq`; calls `scan_features()` (subclass) then spawns N `MultiProcClientRunner` processes
- `MultiProcRunner_Feature`: one job per Feature; pre-computes `background_steps` before serialisation
- `MultiProcRunner_Scenario`: one job per Scenario/outline-row; `@serial`-tagged features queued whole
- `MultiProcClientRunner`: worker — calls `iter_queue()` (lazy generator), wraps lone scenarios in dummy Feature objects for upstream `run_model()`
- Master re-enables its own formatters/reporters after workers start (to avoid duplicate output)
- `jobs_map` dict (id → model object) is the shared state between master and workers (via fork, not serialisation)
- Load balancing is inherent: workers pull next job when free; no static pre-assignment
- Scenario outlines: sub-scenarios are pre-expanded before queuing so each row runs independently
