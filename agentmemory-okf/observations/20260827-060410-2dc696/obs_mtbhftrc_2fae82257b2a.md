---
type: CommandRun
title: System process inspection
description: Running ps command to identify high-resource processes
resource: agentmemory://observation/obs_mtbhftrc_2fae82257b2a
tags: ["process monitoring", "resource usage", "Hermes CLI", "hermes-webui", "commandrun"]
timestamp: 2026-08-27T12:11:57.612094+00:00
source: agentmemory
session_id: 20260827_060410_2dc696
importance: 2
confidence: 1
---
# Summary

The user executed a ps command sorted by resident set size (RSS) to inspect active processes. This reveals the current execution environment, including active Hermes CLI, Hermes server, and Hermes WebUI processes.

## Facts
- The system is running several Hermes-related processes.
- Process 81021: /Users/davec/.hermes/hermes-agent/venv/bin/python -m hermes_cli.main --profile default serve
- Process 50694: /Users/davec/.pyenv/versions/3.13.2/bin/hermes serve --isolated
- Process 1292: /Users/davec/.venv/bin/python3 /Users/davec/hermes-webui/server.py
- Hermes desktop app is running via Hermes.app

## Concepts
- process monitoring
- resource usage
- Hermes CLI
- hermes-webui

## Files
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`
- `/Users/davec/hermes-webui/server.py`

_Importance: 2 · Confidence: 1_
