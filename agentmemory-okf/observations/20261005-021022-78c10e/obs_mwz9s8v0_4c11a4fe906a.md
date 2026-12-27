---
type: CommandRun
title: uv sync fails with uv.lock resource deadlock
description: Ran uv sync --extra dev in imgtagplus project
resource: agentmemory://observation/obs_mwz9s8v0_4c11a4fe906a
tags: ["uv dependency management", "uv.lock resource deadlock", "virtual environment creation", "commandrun"]
timestamp: 2026-11-27T17:43:15.420311+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

A terminal command executed uv sync --extra dev in the imgtagplus project directory. It attempted to create a virtual environment using CPython 3.14.7 but failed with a resource deadlock error while reading uv.lock (os error 11). The command wrapper reported exit_code 0 despite the uv error appearing in the output.

## Facts
- Command: uv sync --extra dev 2>&1 | tail -5
- Working directory: /Users/davec/Desktop/DXF/imgtagplus
- Python: CPython 3.14.7, virtual env target at .venv
- Error: failed to read /Users/davec/Desktop/DXF/imgtagplus/uv.lock: Resource deadlock avoided (os error 11)
- Duration: 187ms, exit_code: 0, status: ok

## Concepts
- uv dependency management
- uv.lock resource deadlock
- virtual environment creation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/uv.lock`

_Importance: 5 · Confidence: 1_
