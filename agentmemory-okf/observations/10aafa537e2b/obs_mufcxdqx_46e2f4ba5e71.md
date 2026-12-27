---
type: FileRead
title: Reading session/platform resolution functions in TUI gateway server.py
description: Lines 1410-1439 of tui_gateway/server.py (3425 lines total, truncated)
resource: agentmemory://observation/obs_mufcxdqx_46e2f4ba5e71
tags: ["session platform resolution", "environment variable configuration", "TUI gateway", "model config fallback", "fileread"]
timestamp: 2026-09-24T09:56:25.686834+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

Read a section of the TUI gateway server module containing session platform/source resolution and config model targeting logic. The code distinguishes between desktop chat panel mode and TUI terminal mode via environment variables, with fallbacks for model selection. Content was truncated at line 1439, so additional functions remain unread.

## Facts
- Read offset 1410, limit 30 from /Users/davec/.hermes/hermes-agent/tui_gateway/server.py
- File size 183510 bytes, total lines 3425, content truncated; next offset suggested 1440
- Fallback default model is "z-ai/glm-5.2" when preferred silent default model lookup fails
- _resolve_session_platform() returns "desktop" if HERMES_DESKTOP truthy and HERMES_DESKTOP_TERMINAL not truthy, else "tui"
- _resolve_session_source(explicit) returns explicit source if provided, otherwise falls back to _resolve_session_platform()
- _resolve_agent_platform(source) delegates to _resolve_session_source(source)
- _config_model_target() reads model/provider from config.yaml via _load_cfg()
- Environment variables HERMES_DESKTOP and HERMES_DESKTOP_TERMINAL control desktop vs TUI session mode

## Concepts
- session platform resolution
- environment variable configuration
- TUI gateway
- model config fallback

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 4 · Confidence: 1_
