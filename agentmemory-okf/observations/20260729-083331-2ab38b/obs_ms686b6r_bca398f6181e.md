---
type: Search
title: Search gateway-event.ts for running/busy handling
description: Inspect session running-to-busy transition logic in the desktop app
resource: agentmemory://observation/obs_ms686b6r_bca398f6181e
tags: ["session busy state", "running-to-busy transition", "gateway event handling", "search"]
timestamp: 2026-07-29T15:14:03.937125+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 4
confidence: 1
---
# Summary

The search located the gateway event code that maps session running state to per-session busy state. It shows conditional updates and special handling for stale session.info and in-flight responses.

## Facts
- Searched apps/desktop/src/app/session/hooks/use-message-stream/gateway-event.ts for runningChanged, setSessionWorking, and busy.
- Line 328 defines runningChanged as typeof payload?.running === 'boolean'.
- Lines 420-462 handle the running-to-busy transition for every session when runningChanged and sessionId are present.
- Busy is derived as Boolean(payload.running); update is skipped when state.busy already equals busy and either busy is true or state.awaitingResponse is false.
- Lines 514-525 include completion-drain and in-flight LLM response handling that can re-arm busy to true.

## Concepts
- session busy state
- running-to-busy transition
- gateway event handling

## Files
- `apps/desktop/src/app/session/hooks/use-message-stream/gateway-event.ts`

_Importance: 4 · Confidence: 1_
