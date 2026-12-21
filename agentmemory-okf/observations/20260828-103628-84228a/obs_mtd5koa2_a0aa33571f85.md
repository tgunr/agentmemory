---
type: Search
title: Fleet rail logic found in profile-switcher.tsx
description: Sidebar profile switcher contains at-rest group and multipleConnections handling
resource: agentmemory://observation/obs_mtd5koa2_a0aa33571f85
tags: ["fleet rail", "at-rest groups", "multipleConnections", "profile switcher", "React useMemo", "search"]
timestamp: 2026-08-28T16:15:20.807502+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 4
confidence: 1
---
# Summary

A content search located fleet rail implementation in profile-switcher.tsx, showing how the sidebar renders at-rest groups for multiple gateway connections. The component conditionally builds rest groups using buildRestGroups when multipleConnections is true, and maintains dedicated pending state for acting on rest agents (rename, delete, soul, route).

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx
- Line 99 imports buildRestGroups, countRestAgents, FleetAgent, FleetGroup, fleetRouteKey from ./fleet-rail
- Line 157: const multipleConnections = useStore($hasMultipleConnections)
- Lines 180-182: restGroups computed via buildRestGroups({ activeConnectionId, connections, roster }) when multipleConnections is true, else []
- Lines 168-173: pending state for rest agent operations (pendingRestRename, pendingRestDelete, pendingRestSoul, pendingRoute)
- Comments lines 139-147 describe at-rest group concept: hairline, kind glyph, default home square, named squares, dimmed; clicking re-homes to that gateway/profile
- Search pattern matched: FleetRestGroup|fleet-group|at-rest|multipleConnections|buildRestGroups|restGroups|FleetDivider
- Total count 211, output truncated

## Concepts
- fleet rail
- at-rest groups
- multipleConnections
- profile switcher
- React useMemo

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx`

_Importance: 4 · Confidence: 1_
