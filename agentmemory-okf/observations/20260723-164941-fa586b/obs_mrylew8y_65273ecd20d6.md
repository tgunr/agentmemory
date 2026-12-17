---
type: FileRead
title: Read desktop-controller.tsx implementation
description: Examining polling logic for cron jobs and messaging sessions
resource: agentmemory://observation/obs_mrylew8y_65273ecd20d6
tags: ["React useEffect", "polling mechanism", "visibilitychange event", "websocket synchronization", "fileread"]
timestamp: 2026-07-24T07:02:30.076406+00:00
source: agentmemory
session_id: 20260723_164941_fa586b
importance: 3
confidence: 1
---
# Summary

The agent read a portion of the desktop controller to understand how background state updates are synchronized. It revealed that cron jobs and messaging sessions use interval-based polling combined with visibility change listeners to ensure data freshness when the tab is active.

## Facts
- Polling for cron jobs occurs on a set interval (CRON_POLL_INTERVAL_MS) and on visibility change.
- Polling for messaging sessions (Telegram/WeChat/Discord) occurs on a set interval (MESSAGING_POLL_INTERVAL_MS).
- Polling is gated by gatewayState being 'open' and document visibility being 'visible'.
- Local chats are handled via websocket, while inbound turns from the gateway require polling.

## Concepts
- React useEffect
- polling mechanism
- visibilitychange event
- websocket synchronization

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/desktop-controller.tsx`

_Importance: 3 · Confidence: 1_
