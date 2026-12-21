---
type: Search
title: Session ID usage and Usage prop flow in Hermes agent
description: Searched run_agent.py, agent/agent_init.py, appChrome.tsx, and appLayout.tsx for session_id and Usage references
resource: agentmemory://observation/obs_munyksqt_f91ab2a7933f
tags: ["session management", "Usage type", "React props", "session_id", "search"]
timestamp: 2026-09-30T10:24:39.554449+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 5
confidence: 1
---
# Summary

Investigated how session_id is used throughout run_agent.py and traced the Usage type import and prop flow in the TUI frontend. Found that session_id is heavily used in run_agent.py for YOLO checks, agent creation, sync kwargs, memory prefetch, and logging. The Usage type is imported in appChrome.tsx and passed as ui.usage in appLayout.tsx, connecting backend session data to the UI chrome.

## Facts
- run_agent.py references self.session_id at lines 342, 370, 400, 454, 940, 948, 1042, and 1082
- ui-tui/src/components/appChrome.tsx imports Usage type from '@hermes/shared/gateway-events' at line 3
- ui-tui/src/components/appLayout.tsx passes usage={ui.usage} at line 557
- appLayout.tsx line 557 shows usage={ui.usage} as the prop origin for Usage

## Concepts
- session management
- Usage type
- React props
- session_id

## Files
- `run_agent.py`
- `agent/agent_init.py`
- `ui-tui/src/components/appChrome.tsx`
- `ui-tui/src/components/appLayout.tsx`

_Importance: 5 · Confidence: 1_
