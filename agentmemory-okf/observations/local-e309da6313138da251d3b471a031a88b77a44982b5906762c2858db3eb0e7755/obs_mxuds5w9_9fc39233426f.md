---
type: CommandRun
title: Searched for fallback references in Hermes Kanban codebase
description: grep across kanban_worker_env.py, kanban_worker_client.py, kanban_watchers.py, kanban_db_dispatch.py
resource: agentmemory://observation/obs_mxuds5w9_9fc39233426f
tags: ["fallback rule", "dispatcher telemetry", "protocol_violation", "operator-configured fallback", "commandrun"]
timestamp: 2026-12-19T12:16:01.497228+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 5
confidence: 1
---
# Summary

A terminal grep searched four Hermes agent Python files for "fallback" references. All four matches were found in kanban_db_dispatch.py, revealing fallback usage for dispatcher telemetry, protocol violation error handling, and operator-configured fallback rule persistence. No fallback references exist in the other three files.

## Facts
- Command executed: grep -rn -i "fallback" in ~/.hermes/hermes-agent targeting 4 Python files
- 4 matches found in hermes_cli/kanban_db_dispatch.py at lines 61, 87, 917, 1920
- Line 61: telemetry/CLI/dashboard visibility when dispatcher acts on fallback rule
- Line 87: acting on fallback rule rather than explicit assignments
- Line 917: protocol_violation run-metadata marker with error text as fallback
- Line 1920: operator-configured fallback exists, persist assignment and proceed
- No matches found in kanban_worker_env.py, kanban_worker_client.py, or kanban_watchers.py

## Concepts
- fallback rule
- dispatcher telemetry
- protocol_violation
- operator-configured fallback

## Files
- `hermes_cli/kanban_db_dispatch.py`
- `hermes_cli/kanban_worker_env.py`
- `hermes_cli/kanban_worker_client.py`
- `gateway/kanban_watchers.py`

_Importance: 5 · Confidence: 1_
