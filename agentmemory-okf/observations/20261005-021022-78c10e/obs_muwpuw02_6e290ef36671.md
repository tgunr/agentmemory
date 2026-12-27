---
type: CommandRun
title: Checked server processes, health endpoint, and imgtagplus config
description: Terminal diagnostic command on macOS
resource: agentmemory://observation/obs_muwpuw02_6e290ef36671
tags: ["process monitoring", "health check", "server configuration", "macOS", "Python processes", "commandrun"]
timestamp: 2026-10-06T13:30:29.375499+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

Ran a diagnostic command to inspect running server.py processes, test a local health endpoint, and check for imgtagplus configuration. Found two Python server processes active but the health check and config file inspection returned no data, with an overall exit code of 1 suggesting the services may not be fully operational or configured.

## Facts
- Two server.py processes are running: hermes-webui/server.py (active, 29.3% CPU) and zen-mcp-server/server.py (idle)
- The hermes-webui server runs under /Users/davec/.venv/bin/python3
- The zen-mcp-server runs under /Users/davec/MCP_Local/zen-mcp-server/.zen_venv/bin/python
- curl health check to http://127.0.0.1:5000/health returned no output
- ~/.imgtagplus/ directory and server.json produced no output (likely do not exist)
- Command exit code was 1, indicating part of the command chain failed

## Concepts
- process monitoring
- health check
- server configuration
- macOS
- Python processes

## Files
- `/Users/davec/hermes-webui/server.py`
- `/Users/davec/MCP_Local/zen-mcp-server/server.py`
- `~/.imgtagplus/server.json`

_Importance: 4 · Confidence: 1_
