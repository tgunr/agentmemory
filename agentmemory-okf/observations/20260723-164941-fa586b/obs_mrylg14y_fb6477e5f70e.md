---
type: FileRead
title: Messaging session polling in desktop controller
description: Reading lines 920-969 of desktop-controller.tsx (file has 1368 lines)
resource: agentmemory://observation/obs_mrylg14y_fb6477e5f70e
tags: ["React useEffect polling", "visibilitychange API", "messaging platform sessions", "WebSocket gateway", "TypeScript React component", "fileread"]
timestamp: 2026-07-24T07:03:23.065721+00:00
source: agentmemory
session_id: 20260723_164941_fa586b
importance: 3
confidence: 1
---
# Summary

The read exposes polling logic in the desktop controller React component for keeping messaging platform sessions and transcripts in sync with gateway events. This matters because gateway-written inbound messages bypass the websocket, so the component needs interval plus visibility-gated polling for messaging sources only.

## Facts
- Lines 922-943 add an effect that polls messaging-platform session lists via refreshMessagingSessions every MESSAGING_POLL_INTERVAL_MS, but only when gatewayState === 'open' and document.visibilityState === 'visible'; it also re-ticks on document visibilitychange and cleans up both the interval and listener.
- Rationale stated in comments: inbound Telegram/WeChat/Discord turns are written by the gateway, not the desktop websocket, so they do not appear without polling.
- Lines 945-970 add a second effect that polls the active transcript via refreshActiveMessagingTranscript every ACTIVE_MESSAGING_SESSION_POLL_INTERVAL_MS, gated on gatewayState === 'open' and activeIsMessaging (selectedStoredSessionId resolving through isMessagingSource/sessionMatchesStoredId to a messaging source).
- Local chats are already live over the websocket, so they are intentionally not polled to avoid no-op ticks.
- The tick function runs immediately on mount via tick() before the first interval, and cleanup clears the interval and removes the visibilitychange listener.
- The read was truncated after 50 lines from offset 920; continuation requires offset=970.

## Concepts
- React useEffect polling
- visibilitychange API
- messaging platform sessions
- WebSocket gateway
- TypeScript React component

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/desktop-controller.tsx`

_Importance: 3 · Confidence: 1_
