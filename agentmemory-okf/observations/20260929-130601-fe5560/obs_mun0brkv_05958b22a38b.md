---
type: FileRead
title: Read session_notifications.py lines 140+
description: tui_gateway session notification handlers
resource: agentmemory://observation/obs_mun0brkv_05958b22a38b
tags: ["session turn management", "TUI gateway", "slash command loop", "heartbeat polling", "concurrency control with history_lock", "fileread"]
timestamp: 2026-09-29T18:25:51.194120+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Read the session notification module from the TUI gateway, covering turn claiming/release with history_lock concurrency, notification rendering, slash-command /loop wakeup routing, and heartbeat ownership logic. This reveals how the gateway serializes turns per session and routes slash-loop ticks without model replies.

## Facts
- Path: /Users/davec/.hermes/hermes-agent/tui_gateway/session_notifications.py
- Poll constants: _KANBAN_POLL_SECONDS = _LOOP_POLL_SECONDS = _BOT_DELIVERY_POLL_SECONDS = 5.0
- _notif_release_turn sets session["running"] = False under history_lock
- _notif_claim_turn claims idle session via _session_turn_admission under history_lock
- _notif_submit renders notification then runs prompt submit, releases turn and re-raises on failure
- _notif_slash_loop_tick handles /loop wakeups via command.dispatch, may abandon tick or submit send
- _notif_gateway_owns_heartbeat determines if gateway heartbeat poller owns a session's due tick
- References gateway.warning_notifications.render_notification

## Concepts
- session turn management
- TUI gateway
- slash command loop
- heartbeat polling
- concurrency control with history_lock

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_notifications.py`

_Importance: 5 · Confidence: 1_
