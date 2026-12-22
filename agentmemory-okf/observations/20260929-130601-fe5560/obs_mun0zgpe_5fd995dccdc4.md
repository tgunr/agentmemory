---
type: FileRead
title: Read session_notifications.py notification poller module
description: /Users/davec/.hermes/hermes-agent/tui_gateway/session_notifications.py
resource: agentmemory://observation/obs_mun0zgpe_5fd995dccdc4
tags: ["session notification routing", "compression-rotated session keys", "TUI gateway", "bind_module", "fileread"]
timestamp: 2026-09-29T18:44:16.845581+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 2
confidence: 1
---
# Summary

Read the session_notifications.py module which implements per-session notification routing for TUI gateway events. The code handles matching notification events to live sessions, resolves compression-rotated session keys via profile databases, and prevents orphaned events by checking both origin UI tabs and durable session keys. Bodies are rebound onto server.py globals at install time through bind_module.

## Facts
- Module handles per-session notification polling for kanban/loop/delegation events routed to owning sessions
- Notification bodies rebound onto server.py globals at install time via method_ctx.bind_module
- Key functions: _notif_locked_sessions, _notif_current_keys, _notif_session_matches, _notif_live_session_matches, _notif_resolve_event_key, _notification_event_belongs_elsewhere
- Routing considers origin_ui_session_id (live TUI tab), session_key, compression-rotated keys, and _finalized session state
- Event ownership checks resolve compression-rotated session keys against profile state.db lineage
- File content truncated after line ~77; remaining function bodies not visible

## Concepts
- session notification routing
- compression-rotated session keys
- TUI gateway
- bind_module

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_notifications.py`

_Importance: 2 · Confidence: 1_
