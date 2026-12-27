---
type: CommandRun
title: Process enumeration of Python servers and MCP processes
description: Ran ps aux filtered for python server/server.py/webui patterns
resource: agentmemory://observation/obs_mt38ano8_f30c63221a8d
tags: ["process enumeration", "MCP server", "Python server", "llama-server", "commandrun"]
timestamp: 2026-08-21T17:33:50.548676+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

Executed a process listing filtered for Python server, server.py, and webui patterns. Discovered the zen-mcp-server and hermes-webui servers are actively running, alongside multiple MCP stdio watchdog processes and an Ollama llama-server instance on port 49754, indicating active local MCP and LLM infrastructure.

## Facts
- PID 50794 running zen-mcp-server/server.py via /Users/davec/MCP_Local/zen-mcp-server/.zen_venv/bin/python
- PID 1292 running hermes-webui/server.py via /Users/davec/.venv/bin/python3
- Multiple mcp_stdio_watchdog.py processes (PIDs 46955-46979) running under /Users/davec/.hermes/hermes-agent/venv/bin/python
- PID 46979 running mcp-server-git via uv archive python
- PID 61497 running Ollama llama-server on port 49754 with model blob sha256-a8cc1361...

## Concepts
- process enumeration
- MCP server
- Python server
- llama-server

## Files
- `/Users/davec/MCP_Local/zen-mcp-server/server.py`
- `/Users/davec/hermes-webui/server.py`

_Importance: 5 · Confidence: 1_
