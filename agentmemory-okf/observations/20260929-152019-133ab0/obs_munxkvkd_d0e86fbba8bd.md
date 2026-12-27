---
type: FileRead
title: Read _module_hermes_argv function in kanban_db_dispatch.py
description: Lines 2485-2530 of hermes_cli/kanban_db_dispatch.py in /tmp/hermes-fixcheck
resource: agentmemory://observation/obs_munxkvkd_d0e86fbba8bd
tags: ["Python module import resolution", "CLI launcher sys.path bootstrap", "interpreter-bound subprocess invocation", "fileread"]
timestamp: 2026-09-30T09:56:43.594437+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 4
confidence: 1
---
# Summary

Read the _module_hermes_argv function which determines the correct argv for invoking Hermes CLI in a subprocess. It probes whether hermes_cli is importable from the default interpreter path; if not, it falls back to the installation-bound launcher command. This matters for correctly spawning Hermes CLI subprocesses across different installation modes.

## Facts
- Function _module_hermes_argv() returns list[str] for interpreter-bound Hermes CLI invocation
- hermes_cli.main is the console-script target; there is no top-level hermes package
- python -m hermes_cli.main only works when hermes_cli is on the interpreter's default path (site-packages/editable install)
- Source installs via .hermes/bin/hermes launcher use sys.path.insert + hermes_bootstrap; fresh -m children fail with ModuleNotFoundError
- Fallback uses hermes_cli._launchers.runtime_command(install_root) which re-applies path insert + bootstrap
- Decision uses default-path import probe cached per process (_module_hermes_argv_cache); find_spec alone cannot distinguish site-packages from launcher runtime sys.path
- Probe runs [sys.executable, "-I", "-c", "import hermes_cli"] with 60s timeout

## Concepts
- Python module import resolution
- CLI launcher sys.path bootstrap
- interpreter-bound subprocess invocation

## Files
- `hermes_cli/kanban_db_dispatch.py`

_Importance: 4 · Confidence: 1_
