---
type: FileRead
title: Read tui_gateway/ws.py WebSocket transport module
description: cat tui_gateway/ws.py in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mufczima_b1d6e2021e9b
tags: ["WebSocket transport", "JSON-RPC server", "Starlette WebSocket", "scale-to-zero", "token coalescing", "fileread"]
timestamp: 2026-09-24T09:58:05.307764+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

Read the WebSocket transport module tui_gateway/ws.py, which bridges Starlette WebSocket connections to the existing tui_gateway JSON-RPC dispatch layer. The module handles scale-to-zero heartbeats, surrogate sanitization, send timeouts, and token-frame coalescing for streaming delta events. This matters because it defines how dashboard/desktop/TUI clients connect to Hermes agent events over WebSocket instead of stdio.

## Facts
- ws.py implements WebSocket transport for the tui_gateway JSON-RPC server, reusing tui_gateway.server.dispatch verbatim so RPC, slash commands, approval flows, and agent events share handlers with stdio Ink.
- Wire protocol is newline-delimited JSON-RPC both ways; gateway.ready is sent immediately after WebSocket accept.
- Mount pattern: @app.websocket("/api/ws") async def ws(ws): await handle_ws(ws)
- Scale-to-zero: touches a dashboard-client liveness marker file via gateway.scale_to_zero.touch_dashboard_client_heartbeat, throttled to one write per 5s (_DASHBOARD_CLIENT_TOUCH_MIN_INTERVAL_S).
- _sanitize_ws_text replaces lone UTF-16 surrogates with U+FFFD to prevent UnicodeEncodeError in Starlette send_text (issue #97288).
- Constants: _WS_WRITE_TIMEOUT_S=10.0, _WS_SEND_DEADLINE_S=30.0, _WS_LOG_PAYLOAD_PREVIEW=240, _TOKEN_COALESCE_S=0.033 (~30fps).
- Streaming event types coalesced into batched flushes: message.delta, reasoning.delta, thinking.delta; non-streaming events flush ahead to preserve ordering.
- Starlette is optional at import time with a generic sentinel fallback.

## Concepts
- WebSocket transport
- JSON-RPC server
- Starlette WebSocket
- scale-to-zero
- token coalescing

## Files
- `tui_gateway/ws.py`

_Importance: 5 · Confidence: 1_
