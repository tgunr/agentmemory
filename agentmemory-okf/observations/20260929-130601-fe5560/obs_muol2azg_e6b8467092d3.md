---
type: CommandRun
title: Hermes WebUI server process identified as PID 6719
description: Post-tool-call code execution inspected running processes and Hermes config
resource: agentmemory://observation/obs_muol2azg_e6b8467092d3
tags: ["process inspection", "Hermes WebUI", "WebSocket bridge", "commandrun"]
timestamp: 2026-09-30T20:54:07.897600+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

A Python snippet was run to inspect Hermes WebUI configuration and running processes. The ps output revealed that PID 6719 is the Hermes WebUI server (`server.py`) running under a virtualenv Python. This confirms the WebUI process identity and its connection to the gateway via port 8787, while the launch agent plist grep yielded no output.

## Facts
- Process 6719 is running `/Users/davec/.venv/bin/python3 /Users/davec/hermes-webui/server.py`
- The Hermes WebUI dashboard runs on port 8787 with a WebSocket bridge to the gateway
- The grep of `/Users/davec/.hermes/launchagents/ai.hermes.webui.plist` returned no visible matches
- Code executed via execute_code tool in a reused session kernel (execution_count 62)

## Concepts
- process inspection
- Hermes WebUI
- WebSocket bridge

## Files
- `/Users/davec/hermes-webui/server.py`
- `/Users/davec/.hermes/launchagents/ai.hermes.webui.plist`

_Importance: 4 · Confidence: 1_
