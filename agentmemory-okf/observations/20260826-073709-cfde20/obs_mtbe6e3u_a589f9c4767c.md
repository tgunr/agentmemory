---
type: file_edit
title: Added topmem exec command to hermes default profile config
description: Registers a zero-token Python memory snapshot command in config.yaml
resource: agentmemory://observation/obs_mtbe6e3u_a589f9c4767c
tags: ["hermes profile config", "exec command registration", "python-examine skill", "memory RSS diagnostics", "YAML config patch", "file_edit"]
timestamp: 2026-08-27T10:40:38.610346+00:00
source: agentmemory
session_id: 20260826_073709_cfde20
importance: 4
confidence: 1
---
# Summary

Registered a new `topmem` exec command in the default hermes profile config so the agent can inspect Python process memory usage (real RSS, full args, class breakdown) via the python-examine skill script. This is a small but reusable tooling addition for diagnosing macOS memory usage without spending tokens on verbose tooling.

## Facts
- Added a new `topmem` entry of type `exec` under the commands map in /Users/davec/.hermes/profiles/default/config.yaml
- Command: python3 ~/.hermes/skills/macos/python-examine/scripts/snapshot.py
- args_hint set to '[top_n]' (optional count argument)
- Description states it gives a zero-token snapshot of python processes by real RSS, including full args and class breakdown, using the python-examine skill recipe
- Inserted immediately after the existing `tq-stop` entry (bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh stop)
- Lint status ok; no other config sections changed (skills.external_dirs untouched)

## Concepts
- hermes profile config
- exec command registration
- python-examine skill
- memory RSS diagnostics
- YAML config patch

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `~/.hermes/skills/macos/python-examine/scripts/snapshot.py`

_Importance: 4 · Confidence: 1_
