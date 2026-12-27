---
type: Search
title: Located openGatewayAgent and ensureGatewayAgent in profile store
description: Search in apps/desktop/src for gateway agent helpers
resource: agentmemory://observation/obs_mtda39oc_d36f8da56740
tags: ["gateway agent", "profile store", "state management", "search"]
timestamp: 2026-08-28T18:21:46.806181+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 3
confidence: 1
---
# Summary

A grep across apps/desktop/src found that gateway agent lifecycle helpers (openGatewayAgent, ensureGatewayAgent) live in src/store/profile.ts, with connections.ts also depending on openGatewayAgent. This narrows down where to inspect or modify gateway agent opening logic.

## Facts
- openGatewayAgent exported from src/store/profile.ts at line 584, signature openGatewayAgent(connectionId: string, profile: string): Promise<void>
- ensureGatewayAgent defined in src/store/profile.ts at line 652
- connections.ts also references openGatewayAgent
- Search excluded test files and connections.ts from first grep

## Concepts
- gateway agent
- profile store
- state management

## Files
- `apps/desktop/src/store/profile.ts`
- `apps/desktop/src/store/connections.ts`

_Importance: 3 · Confidence: 1_
