---
type: FileRead
title: Read session context drift hook source
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/session-context-drift.ts
resource: agentmemory://observation/obs_muo0oes3_c5e94eee8907
tags: ["session context drift detection", "route token parsing", "composer scope vs session refs", "lineage root", "fileread"]
timestamp: 2026-09-30T11:23:27.311952+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

Read the first 60 lines of session-context-drift.ts, which defines route target extraction from route tokens and the argument interface for detecting session context drift between route changes and text submissions. The module handles distinguishing user-initiated session switches from self-inflicted moves and cross-component drift between composer scope and session refs.

## Facts
- File is 116 lines total, 5414 bytes; read showed lines 1-60 (truncated, offset=61 to continue)
- Defines RouteTarget type: string | null, representing the chat a route token targets
- routeTargetFromToken(token) extracts pathname (substring before first ':') from routeToken and resolves it via routeSessionId or '__new__' / null
- Defines SessionContextDriftArgs interface with fields: startRouteToken, nowRouteToken, startSelectedStoredId, nowSelectedStoredId, submitTargetStoredId?, composerScope?, submitTargetComposerScope?
- submitTargetComposerScope is the durable lineage-root form of submit target, compared against composerScope to avoid false positives on auto-compression tip rotation
- Code comments reference issue #59305 regarding cross-component drift between composer and session-side refs at send time

## Concepts
- session context drift detection
- route token parsing
- composer scope vs session refs
- lineage root

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/session-context-drift.ts`

_Importance: 5 · Confidence: 1_
