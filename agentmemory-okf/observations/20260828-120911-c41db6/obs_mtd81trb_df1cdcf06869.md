---
type: Search
title: Search for connection registry and fleet logic
description: Searching for $connectionsRegistry and buildRestGroups in profile-switcher.tsx
resource: agentmemory://observation/obs_mtd81trb_df1cdcf06869
tags: ["state management", "connection registry", "fleet roster", "React hooks", "buildRestGroups", "search"]
timestamp: 2026-08-28T17:24:40.293210+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Searched for specific patterns related to connection management and fleet roster grouping. Identified how the profile switcher uses the connections registry and buildRestGroups to manage fleet mode view.

## Facts
- The file uses $connectionsRegistry and $activeConnectionId from @/store/connections
- The file uses buildRestGroups for fleet mode logic
- registry.connections is used to derive connections for buildRestGroups
- multipleConnections status from useStore($hasMultipleConnections) triggers buildRestGroups

## Concepts
- state management
- connection registry
- fleet roster
- React hooks
- buildRestGroups

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx`

_Importance: 5 · Confidence: 1_
