---
type: FileRead
title: Read chat_ws.py WebSocket route definitions
description: /Users/davec/.hermes/hermes-agent/hermes_cli/web_routers/chat_ws.py
resource: agentmemory://observation/obs_mufcyv3w_26b3bfaeee4d
tags: ["WebSocket routes", "late-bound seam", "event broadcast", "monkeypatch testing", "fileread"]
timestamp: 2026-09-24T09:57:34.839832+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 2
confidence: 1
---
# Summary

Read the first 150 lines of chat_ws.py, which sets up WebSocket routes and shared helpers for the Hermes chat interface. The module relies heavily on late-bound state and monkeypatch-friendly seams for testability, with event broadcast locking and channel validation as core infrastructure.

## Facts
- File defines FastAPI APIRouter for chat-tab WebSocket routes: /api/console, /api/pty, /api/ws gateway sidecar, /api/pub, /api/events broadcast.
- Uses late-bound seam helpers (_active_session_file_for_channel, _profile_scope, _resolve_chat_argv_async, _resolve_profile_dir, _ws_auth_reason, _ws_client_reason, _ws_host_origin_reason) so test monkeypatches on owning modules win at call time.
- _get_event_state lazily initialises app.state.event_channels and app.state.event_lock when lifespan hasn't run (TestClient without with block).
- _ws_auth_mode returns "gated", "insecure", or "loopback" based on app.state.auth_required and bound_host vs _LOOPBACK_HOSTS.
- _broadcast_event fans out publisher frames to all subscribers on a channel under an asyncio.Lock, logging failures without breaking the loop.
- _VALID_CHANNEL_RE restricts channel ids to ^[A-Za-z0-9._-]{1,128}$.
- Imports from web_server_chat include _build_sidecar_url, _close_stalled_pty_input, _get_console_executor, _legacy_pump, _ws_auth_ok, _ws_request_is_allowed.

## Concepts
- WebSocket routes
- late-bound seam
- event broadcast
- monkeypatch testing

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_routers/chat_ws.py`

_Importance: 2 · Confidence: 1_
