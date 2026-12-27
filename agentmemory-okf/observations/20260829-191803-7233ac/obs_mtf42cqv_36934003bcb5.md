---
type: CommandRun
title: Verified reload.mcp handler registration and signature
description: Diagnostic Python introspection in tui_gateway.server
resource: agentmemory://observation/obs_mtf42cqv_36934003bcb5
tags: ["MCP method registration", "TUI gateway server introspection", "commandrun"]
timestamp: 2026-08-30T01:08:38.787915+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

A diagnostic Python snippet confirmed that the reload.mcp MCP method is registered in the TUI gateway server, exposes a (rid, params) callable signature, and that zero sessions are currently active. This validates the method exists and is inspectable before use.

## Facts
- reload.mcp is registered in server._methods
- Handler signature is (rid, params)
- No active sessions found (server._sessions empty)
- Executed with .venv/bin/python in /Users/davec/.hermes/hermes-agent

## Concepts
- MCP method registration
- TUI gateway server introspection

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 4 · Confidence: 1_
