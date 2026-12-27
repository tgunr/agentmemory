---
type: discovery
title: Explored Hermes TUI gateway WebSocket server files
description: Listed tui_gateway directory and inspected ws.py function definitions
resource: agentmemory://observation/obs_muol2q5b_564e8e89da89
tags: ["WebSocket server", "FastAPI websocket endpoint", "hermes-agent tui_gateway", "discovery"]
timestamp: 2026-09-30T20:54:27.549623+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

Ran shell commands through execute_code to explore the Hermes TUI gateway WebSocket server implementation. Listed the tui_gateway directory to identify relevant server files, then grepped ws.py for function definitions and __main__ entry points to understand the WebSocket handler structure.

## Facts
- Directory /Users/davec/.hermes/hermes-agent/tui_gateway/ contains: hosted_room_server_rpc.py, methods_browser.py, methods_browser_control.py, server.py, server_requests.py, ws.py
- ws.py defines functions: _note_dashboard_client_activity, _sanitize_ws_text, __init__, _on_loop, write, _arm_token_flush, _flush_tokens, closed, write_async
- ws.py line 4 references mounting as @app.websocket("/api/ws") async def ws(ws): await handle_ws(ws)
- Command executed via execute_code tool with exit_code 0, 688 bytes output captured

## Concepts
- WebSocket server
- FastAPI websocket endpoint
- hermes-agent tui_gateway

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/ws.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server_requests.py`

_Importance: 3 · Confidence: 1_
