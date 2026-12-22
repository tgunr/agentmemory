---
type: CommandRun
title: Listed running hermes processes via ps aux
description: Command: ps aux | grep -i hermes | grep -v grep | head -10
resource: agentmemory://observation/obs_mt32x3kj_09d78d79ba7e
tags: ["process inspection", "hermes agent", "MCP server watchdog", "Electron desktop app", "profile-based serving", "commandrun"]
timestamp: 2026-08-21T15:03:19.889136+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

A process listing revealed multiple concurrent hermes agent serve processes running under different profiles (personal, ollama, develop, default) plus an MCP watchdog and the Hermes desktop application, all from the /Users/davec/.hermes/hermes-agent installation. This indicates a multi-profile local agent setup with several simultaneously active backend servers.

## Facts
- Four hermes_cli.main serve processes are running as user davec on macOS
- CLI profiles observed: personal, ollama, develop, and default (no --profile)
- All hermes_cli processes bind to 127.0.0.1 on port 0 (ephemeral port)
- An mcp_stdio_watchdog.py process (PID 70946) monitors basic-memory mcp for PID 70108
- Hermes desktop Electron app and helper processes (renderer, GPU, utility) are running from /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
- Python virtual environment used: /Users/davec/.hermes/hermes-agent/venv/bin/python

## Concepts
- process inspection
- hermes agent
- MCP server watchdog
- Electron desktop app
- profile-based serving

## Files
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`
- `/Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`
- `/Users/davec/.local/bin/basic-memory`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`

_Importance: 5 · Confidence: 1_
