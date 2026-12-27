---
type: discovery
title: Located kanban dispatch worker helpers and confirmed PYTHONPATH resolution
description: Inspection of hermes_cli/kanban_db_dispatch.py and environment layout
resource: agentmemory://observation/obs_mun4ni36_d4b9b9a8448a
tags: ["kanban dispatch worker argv", "PYTHONPATH module resolution", "discovery"]
timestamp: 2026-09-29T20:26:57.229532+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 3
confidence: 1
---
# Summary

Investigated the hermes agent codebase to find worker argv construction helpers in kanban_db_dispatch.py and confirmed the correct PYTHONPATH needed to import hermes_cli. This establishes the path and module locations for subsequent debugging or edits.

## Facts
- kanban_db_dispatch.py defines _worker_log_exit_code, _worker_alive, _worker_survived_termination, _worker_final_output, _worker_terminal_timeout_env, _worker_profile_scope, _worker_argv, and _restart_safe_worker_argv
- _worker_argv is at line 2701 and _restart_safe_worker_argv at line 2751 in kanban_db_dispatch.py
- hermes_cli package resides at /Users/davec/.hermes/hermes-agent/hermes_cli/
- Plain python3 import fails with ModuleNotFoundError; PYTHONPATH=/Users/davec/.hermes/hermes-agent resolves hermes_cli correctly
- Tools directory contains python-3.14.7, chromium, llamacpp-metal, node, uv, and others

## Concepts
- kanban dispatch worker argv
- PYTHONPATH module resolution

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/__init__.py`

_Importance: 3 · Confidence: 1_
