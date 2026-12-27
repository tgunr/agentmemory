---
type: Search
title: Search for connectionsRegistry usage in desktop store
description: Pattern: connectionsRegistry|$connectionsRegistry|initializeConnectionsRegistry|refreshConnectionsRegistry
resource: agentmemory://observation/obs_mtd7b8nb_129b2162d4cf
tags: ["connection registry", "nanostores atom", "desktop connections", "search"]
timestamp: 2026-08-28T17:03:59.874874+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 3
confidence: 1
---
# Summary

Search across 45 matches in the desktop store found the connection registry atom and its lifecycle functions spread across connection-registry-state.ts (atom definition), connections.ts (refresh/initialize logic), updates.ts (consumer), and several test files. The registry atom holds a DesktopConnectionsRegistry or null and is central to connection/mode resolution.

## Facts
- Core atom defined in connection-registry-state.ts: export const $connectionsRegistry = atom<DesktopConnectionsRegistry | null>(null)
- Main implementation in connections.ts exports refreshConnectionsRegistry and initializeConnectionsRegistry
- updates.ts uses $connectionsRegistry.get() and refreshConnectionsRegistry for remote mode detection and registry refresh
- Tests in connections.test.ts, read-only-transcript.test.ts, session-request-router.test.ts, session-owner-resolution.test.ts, updates.test.ts mock/use the registry
- connections.ts re-exports $connectionsRegistry from connection-registry-state

## Concepts
- connection registry
- nanostores atom
- desktop connections

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connection-registry-state.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connections.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/updates.ts`

_Importance: 3 · Confidence: 1_
