---
type: CommandRun
title: Inspect desktop message.complete handling and busy-state resets
description: Gateway event routing and setBusy(false) search across desktop app
resource: agentmemory://observation/obs_mun2ys6j_7be4a0f907df
tags: ["gateway events", "session routing", "busy state", "React state", "commandrun"]
timestamp: 2026-09-29T19:39:44.222797+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

The command inspected desktop gateway event routing and searched for busy-state resets. It confirmed the unscoped stream-end event set and session-id routing rule, while the busy-state search was too broad and truncated to enumerate all call sites.

## Facts
- apps/desktop/src/lib/gateway-events.ts defines UNSCOPED_STREAM_END_EVENT_TYPES as containing 'error' and 'message.complete'.
- gatewayEventRequiresSessionId returns true only for event types starting with 'subagent.'.
- The captured excerpt ends at gatewayEventRequiresSessionId and does not show a message.complete event handler.
- A recursive grep for setBusy(false) under apps/desktop/src found many matches in settings and chat components; output was truncated at 2000 characters.

## Concepts
- gateway events
- session routing
- busy state
- React state

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/gateway-events.ts`

_Importance: 4 · Confidence: 1_
