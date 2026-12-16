---
type: FileRead
title: Read session-context test file
description: Examining Vitest unit tests for session context management
resource: agentmemory://observation/obs_muo3avfj_5d7125a69587
tags: ["Vitest", "State Management", "Session Context", "Unit Testing", "Mocking", "fileread"]
timestamp: 2026-09-30T12:36:54.553433+00:00
source: agentmemory
session_id: 20260930_072826_2d5a05
importance: 3
confidence: 1
---
# Summary

The file contains unit tests for the session context store, ensuring that it correctly derives a unified session state from multiple independent atom-like stores. It verifies safe degradation when state is null and correct mapping when all state stores are populated.

## Facts
- $sessionContext aggregates state from $connection, $gatewayState, $connectionsRegistry, $activeGatewayProfile, $projectScope, $activeProjectId, $projectTree, and $projectsRpcAvailable.
- The tests use Vitest and mock '@/store/projects' to intercept 'goToProject'.
- The session context includes properties for gateway (connectionId, label, mode, state), profile, and project (scopeId, activeId, label, loading, available, options).

## Concepts
- Vitest
- State Management
- Session Context
- Unit Testing
- Mocking

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session-context.test.ts`

_Importance: 3 · Confidence: 1_
