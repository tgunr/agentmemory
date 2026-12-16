---
type: Search
title: Search for Hermes argument resolution logic
description: Grep for hermes-agent related argv and bin resolution functions
resource: agentmemory://observation/obs_mun58axd_ae65e043ef5e
tags: ["argument resolution", "module execution vs path shim", "environment discovery", "python -m execution", "search"]
timestamp: 2026-09-29T20:43:07.725787+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

The user searched for how the Hermes agent resolves its own executable and arguments. The search revealed that argument resolution is handled via `_resolve_hermes_argv` in the kanban dispatch logic, which allows for both module-based execution and direct path execution.

## Facts
- Found `_resolve_hermes_bin_dir` in `tools/environments/local.py`
- Found `_module_hermes_argv` and `_resolve_hermes_argv` in `hermes_cli/kanban_db_dispatch.py`
- `_resolve_hermes_argv` mirrors `gateway.run._resolve_hermes_bin` but is local to `hermes_cli`
- `_resolve_hermes_argv` can return either module form (sys.executable -m hermes_cli.main) or path shim (/opt/hermes/bin/hermes)
- Extensive test coverage found in `tests/hermes_cli/test_kanban_db.py` and `tests/tools/`

## Concepts
- argument resolution
- module execution vs path shim
- environment discovery
- python -m execution

## Files
- `/Users/davec/.hermes/hermes-agent/tools/environments/local.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/linux_desktop_entry.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_kanban_db.py`

_Importance: 5 · Confidence: 1_
