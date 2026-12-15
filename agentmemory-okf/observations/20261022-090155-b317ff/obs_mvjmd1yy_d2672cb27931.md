---
type: discovery
title: Project structure and runtime environment inspection
description: Exploring hermes-webui directory and identifying running processes
resource: agentmemory://observation/obs_mvjmd1yy_d2672cb27931
tags: ["Python virtual environment", "macOS LaunchAgents", "Process management", "Project structure", "discovery"]
timestamp: 2026-10-22T14:11:20.501878+00:00
source: agentmemory
session_id: 20261022_090155_b317ff
importance: 4
confidence: 1
---
# Summary

The agent explored the project directory to understand the file structure and locate the active runtime environment. It identified that the application is managed via LaunchAgents and is currently running as a background process via PID 85598.

## Facts
- Project root is /Users/davec/hermes-webui
- Virtual environment exists at .venv
- LaunchAgent ai.hermes.webui.plist is configured for the project
- Process 85598 is running server.py using the project's .venv

## Concepts
- Python virtual environment
- macOS LaunchAgents
- Process management
- Project structure

## Files
- `/Users/davec/hermes-webui/.venv`
- `/Users/davec/hermes-webui/server.py`
- `/Users/davec/Library/LaunchAgents/ai.hermes.webui.plist`

_Importance: 4 · Confidence: 1_
