---
type: FileRead
title: Read _module_hermes_argv logic in kanban_db_dispatch.py
description: Lines 2465-2514 of 3030 in hermes_cli/kanban_db_dispatch.py
resource: agentmemory://observation/obs_mun5d7gc_e1f3a58371f6
tags: ["CLI invocation resolution", "importlib.util.find_spec", "Python module subprocess launch", "launcher fallback策略", "bootstrap sys.path insertion", "log rotation", "fileread"]
timestamp: 2026-09-29T20:46:56.499502+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

This read captures the CLI argv resolution helper that handles source installs launched via .hermes/bin/hermes, where a fresh `-m` child would fail with ModuleNotFoundError. It matters for subprocess dispatch correctness across editable installs, zipapps, and frozen environments.

## Facts
- _module_hermes_argv builds the interpreter-bound Hermes CLI argv, targeting hermes_cli.main (console-script target; no top-level hermes package)
- Uses importlib.util.find_spec("hermes_cli"); returns [sys.executable, "-m", "hermes_cli.main"] when spec is None or spec.origin is a real file
- When resolved via a non-file finder (repo-root sys.path insert, zipapp, frozen), runs subprocess probe: [sys.executable, "-I", "-c", "import hermes_cli"] with 30s timeout
- If probe fails, falls back to hermes_cli._launchers.runtime_command(install_root) where install_root = Path(__file__).resolve().parents[1]
- Final fallback on exception is [sys.executable, "-m", "hermes_cli.main"]
- Log rotation helper uses log_path.rename(_rotated_log_path(log_path, 1)) wrapped in try/except OSError

## Concepts
- CLI invocation resolution
- importlib.util.find_spec
- Python module subprocess launch
- launcher fallback策略
- bootstrap sys.path insertion
- log rotation

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 5 · Confidence: 1_
