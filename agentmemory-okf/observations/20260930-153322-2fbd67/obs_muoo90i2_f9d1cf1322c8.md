---
type: CommandRun
title: Process listing: PID 88405 not found, multiple Hermes Python processes active
description: Terminal command `ps` inspected process 88405 and all Python processes
resource: agentmemory://observation/obs_muoo90i2_f9d1cf1322c8
tags: ["process monitoring", "Hermes agent", "Python processes", "commandrun"]
timestamp: 2026-09-30T22:23:19.751000+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 3
confidence: 1
---
# Summary

A terminal command checked whether process 88405 exists (it does not) and listed all Python processes. The output reveals multiple Hermes-related processes running, including the Hermes agent, web UI server, TUI gateway instances, isolated Hermes serve instances, and an MCP-atlassian process, all under user davec.

## Facts
- Process 88405 does not exist; no output from `ps -p 88405`
- PID 75717 runs Hermes agent: python3 gateway run --external-supervisor
- PID 6719 runs /Users/davec/.venv/bin/python3 /Users/davec/hermes-webui/server.py
- PIDs 98323 and 32894 run python3 -m tui_gateway.entry
- PID 21113 runs hermes serve --isolated --host 127.0.0.1 --port 0 with SSH session token
- PID 21950 runs hermes --profile default serve --host 127.0.0.1 --port 0
- PID 76753 runs mcp-atlassian via uv archive python
- All processes owned by user davec on macOS

## Concepts
- process monitoring
- Hermes agent
- Python processes

## Files
- `/Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3`
- `/Users/davec/.venv/bin/python3`
- `/Users/davec/hermes-webui/server.py`

_Importance: 3 · Confidence: 1_
