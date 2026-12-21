---
type: file_edit
title: Patch tq_switch.sh for dynamic gateway detection
description: Model-switch script now detects active Hermes gateway LaunchAgent instead of hardcoding it
resource: agentmemory://observation/obs_mtbcme3p_3d630e260d5b
tags: ["macOS launchctl", "LaunchAgents", "gateway profile detection", "shell script patching", "file_edit"]
timestamp: 2026-08-27T09:57:05.884706+00:00
source: agentmemory
session_id: 20260826_163518_0d6116
importance: 6
confidence: 1
---
# Summary

Updated tq_switch.sh so the model switch uses whichever Hermes gateway LaunchAgent is currently loaded rather than assuming the default gateway. The new detection prefers the Ollama-profile gateway when present, improving behavior across different gateway profiles.

## Facts
- Replaced hardcoded GW=ai.hermes.gateway in /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh with a detect_gateway function and GW=$(detect_gateway).
- detect_gateway checks launchctl list "user/$(id -u)/${plist}" for ai.hermes.gateway-ollama first, then ai.hermes.gateway.
- If neither LaunchAgent is loaded, detect_gateway falls back to ai.hermes.gateway; kickstart may fail gracefully if it is not loaded.
- Existing variables remain: PY, LA, OLLA_LA, MARKER, MODE default 27, and PORT 8000.

## Concepts
- macOS launchctl
- LaunchAgents
- gateway profile detection
- shell script patching

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 6 · Confidence: 1_
