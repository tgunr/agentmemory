---
type: FileRead
title: Examine tui_gateway/methods_tools.py
description: Inspecting RPC decorators and handler registry implementation
resource: agentmemory://observation/obs_mto4mhfu_161b359954a3
tags: ["RPC decorators", "profile scoping", "session management", "error code mapping", "middleware pattern", "fileread"]
timestamp: 2026-09-05T08:34:13.574253+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 6
confidence: 1
---
# Summary

The user inspected specific lines of tui_gateway/methods_tools.py to understand how RPC methods are decorated and how they handle profile scoping and session management. This reveals the middleware pattern used for tool execution within the Hermes gateway.

## Facts
- The module uses a HandlerRegistry to bind tools to server globals during install time.
- Implements specialized decorators: _profile_scoped_rpc, _guarded, _rpc, and _scoped_rpc.
- Handles error mapping using fail_codes (e.g., 4063 for missing params, 4064 for missing profiles).
- Supports profile scoping by overriding HERMES_HOME via a token-based reset mechanism.
- Supports live session resolution, passing a 'session' object as the third argument to handler bodies.

## Concepts
- RPC decorators
- profile scoping
- session management
- error code mapping
- middleware pattern

## Files
- `tui_gateway/methods_tools.py`

_Importance: 6 · Confidence: 1_
