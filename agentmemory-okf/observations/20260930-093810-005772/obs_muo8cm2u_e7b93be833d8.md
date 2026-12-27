---
type: Search
title: Searched connection-switcher for registry?.connections usage
description: Inspected how registry connections are read in the sidebar switcher
resource: agentmemory://observation/obs_muo8cm2u_e7b93be833d8
tags: ["React useMemo", "connection registry", "search"]
timestamp: 2026-09-30T14:58:13.825030+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 2
confidence: 1
---
# Summary

The search located the connection list derivation in ConnectionSwitcher. It confirms the component falls back to an empty array when registry connections are absent and recomputes when registry connections change.

## Facts
- Search pattern was registry?.connections ?? ?? in /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx
- Line 37 reads registry from useStore($connectionsRegistry)
- Line 46 computes connections with useMemo(() => sortConnectionsForDisplay(registry?.connections ?? []), [registry?.connections])
- Line 48 finds activeConnection from the computed connections list

## Concepts
- React useMemo
- connection registry

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 2 · Confidence: 1_
