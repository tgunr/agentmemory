---
type: CommandRun
title: Search for ProjectInfo and SessionLiveInfo in types.ts
description: Investigating type definitions in ui-tui source
resource: agentmemory://observation/obs_mvwcng4w_2ecd3a2869fa
tags: ["TypeScript interfaces", "Type exports", "gateway-events", "commandrun"]
timestamp: 2026-10-31T12:00:29.549371+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 3
confidence: 1
---
# Summary

The user searched for specific type definitions within the ui-tui source directory. While ProjectInfo was located and exported in types.ts, the SessionLiveInfo interface definition was not found in that file.

## Facts
- ProjectInfo is imported from '@hermes/shared/gateway-events' in types.ts at line 1
- ProjectInfo is exported from types.ts at line 205
- The grep for 'export interface SessionLiveInfo' returned no results in types.ts

## Concepts
- TypeScript interfaces
- Type exports
- gateway-events

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/types.ts`

_Importance: 3 · Confidence: 1_
