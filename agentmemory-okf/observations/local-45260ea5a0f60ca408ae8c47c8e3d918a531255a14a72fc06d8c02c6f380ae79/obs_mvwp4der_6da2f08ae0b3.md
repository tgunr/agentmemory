---
type: FileRead
title: Read home IO guard test and canonical test runner
description: Inspecting tests/home_io_guard.py and scripts/run_tests.sh in hermes-agent
resource: agentmemory://observation/obs_mvwp4der_6da2f08ae0b3
tags: ["HomeIOGuard", "interpreter prefix resolution", "os.path.normcase", "pytest subprocess isolation", "run_tests_parallel.py", "HERMES_HOME", "PM venv generations", "fileread"]
timestamp: 2026-10-31T17:49:34.553153+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 3
confidence: 1
---
# Summary

Read the home IO guard test and canonical test runner to understand how Hermes avoids treating interpreter/venv paths as Hermes state and how test execution is isolated per file. This informs correct test runs in PM-activated or default-install setups.

## Facts
- _INTERPRETER_PREFIXES unions resolved sys.prefix, sys.base_prefix, sys.exec_prefix, sys.base_exec_prefix, site-packages/dist-packages entries from sys.path, PM generation dirs from *_pm_generation_dirs((sys.prefix, sys.exec_prefix)), and the repo root Path(__file__).resolve().parent.parent so default installs inside HERMES_HOME don't trip the guard.
- _normcase = os.path.normcase; _INTERPRETER_PREFIX_STRS precomputes normalized string prefixes for a check() fast path, since PurePath comparison folds case on Windows.
- _within(path, prefix) implements Path.is_relative_to semantics for normalized case-folded absolute strings, with equality handled and prefix + os.sep used for non-root prefixes.
- _contains(path, prefix) checks ancestry: path is prefix or one of its ancestors (is_relative_to reversed).
- HomeIOGuard.__init__(self, roots, installed_apps=lambda: ()), with packaged_gui_app_paths() supplying the machine-installed desktop app paths before any test ran.
- scripts/run_tests.sh is the canonical test runner: per-file isolation via scripts/run_tests_parallel.py, each file in a fresh python -m pytest subprocess with no xdist or shared workers; sets TZ=UTC, LANG=C.UTF-8, PYTHONHASHSEED=0, blanked env vars, and optionally uses scripts/run-in-hermes-env.
- Usage: full suite, -j 4 to cap parallelism, multiple roots, single file, bare pytest flags pass through, -k patterns, and an explicit -- separator still works.

## Concepts
- HomeIOGuard
- interpreter prefix resolution
- os.path.normcase
- pytest subprocess isolation
- run_tests_parallel.py
- HERMES_HOME
- PM venv generations

## Files
- `~/.hermes/hermes-agent/tests/home_io_guard.py`
- `~/.hermes/hermes-agent/scripts/run_tests.sh`

_Importance: 3 · Confidence: 1_
