---
type: CommandRun
title: Traced unknown_method_message usage across tui_gateway and gateway
description: Listed file timestamps and grep'd for unknown_method_message references
resource: agentmemory://observation/obs_mvworg5j_8275b4d92786
tags: ["JSON-RPC error handling", "method not found -32601", "unknown_method_message", "commandrun"]
timestamp: 2026-10-31T17:39:31.587690+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 4
confidence: 1
---
# Summary

Inspected modification times of four tui_gateway Python files and searched for references to unknown_method_message. The function is defined in contracts/registry.py and used to produce JSON-RPC -32601 (method not found) errors in both tui_gateway/rpc_dispatch.py and gateway/session_controls.py, showing shared error-handling across the two packages.

## Facts
- tui_gateway/contracts/sessions.py modified 2026-10-30 10:56:30
- tui_gateway/contracts/registry.py modified 2026-10-30 00:19:45
- tui_gateway/methods_session.py modified 2026-10-30 10:56:30
- tui_gateway/server.py modified 2026-10-30 10:53:30
- unknown_method_message defined in tui_gateway/contracts/registry.py:55
- tui_gateway/rpc_dispatch.py:23 returns JSON-RPC error -32601 using unknown_method_message(method)
- gateway/session_controls.py:371 imports unknown_method_message; line 406 uses it for error code -32601

## Concepts
- JSON-RPC error handling
- method not found -32601
- unknown_method_message

## Files
- `tui_gateway/contracts/sessions.py`
- `tui_gateway/contracts/registry.py`
- `tui_gateway/methods_session.py`
- `tui_gateway/server.py`
- `tui_gateway/rpc_dispatch.py`
- `gateway/session_controls.py`

_Importance: 4 · Confidence: 1_
