---
type: CommandRun
title: Probe Python environment and arguments
description: Running kanban-argv-probe.py to inspect runtime environment
resource: agentmemory://observation/obs_muo04ott_648125b88afe
tags: ["Python environment isolation", "PYTHONPATH", "Python argument probing", "commandrun"]
timestamp: 2026-09-30T11:08:07.214055+00:00
source: agentmemory
session_id: 20260930_060532_5f863d
importance: 3
confidence: 1
---
# Summary

The agent executed a probe script to determine the exact command-line arguments and environment variables used during Python execution. This confirms the isolation settings and the specific PYTHONPATH being utilized in the workspace.

## Facts
- Python version: 3.14.7
- PYTHONPATH is pinned to /Users/davec/.hermes/hermes-agent:/Users/davec/.hermes/installs/977a2b64e85cdb79/environments/19ec23bd331c4f55a444aa2ba4fad79b/venv/lib/python3.14/site-packages
- OpenAI SDK version: 2.24.0
- Execution used -I (isolated mode) flag

## Concepts
- Python environment isolation
- PYTHONPATH
- Python argument probing

## Files
- `/Users/davec/.hermes/cache/scratch/kanban-argv-probe.py`

_Importance: 3 · Confidence: 1_
