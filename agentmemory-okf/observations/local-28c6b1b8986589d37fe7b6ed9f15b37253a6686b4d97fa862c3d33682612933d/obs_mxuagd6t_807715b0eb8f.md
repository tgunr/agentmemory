---
type: CommandRun
title: Explored Hermes agent project structure
description: Listed gateway/platforms, tui_gateway, hermes_cli, website/docs and grepped for api_server references
resource: agentmemory://observation/obs_mxuagd6t_807715b0eb8f
tags: ["Python package structure", "Hermes agent", "api_server", "codebase navigation", "commandrun"]
timestamp: 2026-12-19T10:42:52.229301+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 4
confidence: 1
---
# Summary

A terminal command enumerated key subdirectories of the Hermes agent project and searched for api_server references. The output reveals gateway/platforms has numerous api_server and base modules, while tui_gateway contains session, methods, hosted room, and server modules. This establishes the project's Python package layout for codebase understanding.

## Facts
- Command ran in ~/.hermes/hermes-agent with duration 402ms
- gateway/platforms contains api_server_*.py modules including api_server.py, api_server_openai_routes.py, api_server_runs.py, api_server_store.py, plus base_*.py modules
- tui_gateway contains modules such as agent_factory.py, entry.py, server.py, session_registry.py, methods_session.py, methods_complete.py, hosted_room_service.py
- grep searched for "api_server|API Server" in gateway/hermes_cli Python files
- Output was truncated after showing tui_gateway file listing

## Concepts
- Python package structure
- Hermes agent
- api_server
- codebase navigation

## Files
- `~/.hermes/hermes-agent/gateway/platforms`
- `~/.hermes/hermes-agent/tui_gateway`
- `~/.hermes/hermes-agent/hermes_cli`
- `~/.hermes/hermes-agent/website/docs`

_Importance: 4 · Confidence: 1_
