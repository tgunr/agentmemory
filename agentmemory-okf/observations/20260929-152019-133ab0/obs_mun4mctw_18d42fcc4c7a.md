---
type: CommandRun
title: Grep for worker spawn patterns in kanban_db_dispatch.py
description: Searched ~/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py for _default_spawn, PYTHONPATH, HERMES_HOME, sys.executable patterns
resource: agentmemory://observation/obs_mun4mctw_18d42fcc4c7a
tags: ["worker spawning", "subprocess Popen", "HERMES_HOME profile-scoped config", "kanban worker dispatch", "spawn de trabajadores", "commandrun"]
timestamp: 2026-09-29T20:26:03.761519+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

Ran grep to locate worker spawning logic in the Hermes kanban dispatcher. Found that _default_spawn launches workers via sys.executable -m hermes_cli.main, injects a profile-scoped HERMES_HOME into the child environment, and is invoked through _call_spawn_fn. This confirms how kanban workers are spawned and how profile isolation is achieved via HERMES_HOME.

## Facts
- File searched: ~/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py
- Line 2473: worker command built as [sys.executable, "-m", "hermes_cli.main"]
- Line 2789: _default_spawn(task, workspace, *, board) function definition exists
- Lines 2835-2840: HERMES_HOME injected into env so worker reads profile-scoped config.yaml
- Line 2102: spawn invoked via _call_spawn_fn(spawn_fn or _default_spawn, ...)
- Line 2898: worker argv constructed with profile_arg and HERMES_HOME
- Workers run under profile-scoped HERMES_HOME and see profile-specific config

## Concepts
- worker spawning
- subprocess Popen
- HERMES_HOME profile-scoped config
- kanban worker dispatch
- spawn de trabajadores

## Files
- `~/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 5 · Confidence: 1_
