---
type: FileRead
title: Read tui_gateway/server.py lines 1440-1469
description: Python file read showing session platform and model resolution logic
resource: agentmemory://observation/obs_mumzpgna_415af89357f9
tags: ["session platform resolution", "environment variable configuration", "config.yaml model provider", "Python contextlib.suppress", "fileread"]
timestamp: 2026-09-29T18:08:30.593357+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Read a slice of tui_gateway/server.py containing session source/platform resolution and config model target logic. The code shows how Hermes decides between desktop and TUI session modes via environment variables, how explicit sources like Telegram are preserved, and how config.yaml model selection is isolated from per-turn sync.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/server.py
- Read lines 1440-1469 of 3512 total lines; file size 188616 bytes; truncated, hint suggests offset=1470
- Default fallback model is "z-ai/glm-5.2" when preferred silent default model resolution fails
- _resolve_session_platform() returns "desktop" if HERMES_DESKTOP is truthy and HERMES_DESKTOP_TERMINAL is not, else "tui"
- _resolve_session_source() preserves explicit caller values (e.g. "telegram") and falls back to platform only for empty/None
- _resolve_agent_platform() delegates directly to _resolve_session_source()
- _config_model_target() reads model/provider from config.yaml and handles dict-form model config

## Concepts
- session platform resolution
- environment variable configuration
- config.yaml model provider
- Python contextlib.suppress

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 4 · Confidence: 1_
