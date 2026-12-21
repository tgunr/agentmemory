---
type: FileRead
title: Read project tree refresh logic in projects.ts store
description: Lines 449-488 of /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts
resource: agentmemory://observation/obs_msacmeyy_6b933c82874c
tags: ["Svelte stores", "gateway RPC", "project tree refresh", "tombstone reconciliation", "staleness prevention / generation counter", "fileread"]
timestamp: 2026-08-01T12:29:38.501825+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 4
confidence: 1
---
# Summary

Read the refreshProjectTreeOn function from the projects store, which fetches project tree data via gateway RPC with a generation counter to discard stale responses, updates reactive stores, and reconciles removed-session tombstones against in-flight mutations to prevent premature row restoration. This reveals the store's sync pattern for project data across gateways.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts
- File is 1215 lines total; read covered lines 449-488 and was truncated
- Function refreshProjectTreeOn(gateway: HermesGateway) increments projectTreeRefreshGeneration to guard against stale responses
- Calls gatewayRequestOn with method 'projects.tree' and preview_limit: 3
- Updates Svelte stores $projectTreeLoading, $projectTree, $activeProjectId
- Reconciles tombstones in $removedSessionIds against scoped session IDs and $sessionMutationsInFlight
- Calls markProjectsRpcSuccess on success and markProjectsRpcFailure on error when gateway is active

## Concepts
- Svelte stores
- gateway RPC
- project tree refresh
- tombstone reconciliation
- staleness prevention / generation counter

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 4 · Confidence: 1_
