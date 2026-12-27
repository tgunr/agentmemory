---
type: CommandRun
title: Inspected desktop connection exports, gateway test, project store
description: Terminal inspection in the desktop app repository for export and test context
resource: agentmemory://observation/obs_muo286ti_1ace3fe1a282
tags: ["connection display sorting", "connection query matching", "gateway switch lifecycle", "Vitest mocking", "project store navigation", "commandrun"]
timestamp: 2026-09-30T12:06:49.728594+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

A terminal command read connection display exports, the gateway-switch test setup, project store exports, and available store test files. It succeeded and gives context for connection search and display behavior, gateway switch lifecycle handling, and project entry flow.

## Facts
- Command ran in ~/.hermes/hermes-agent/apps/desktop and exited 0.
- src/lib/connection-display.ts exports CONNECTION_SEARCH_THRESHOLD = 8 at line 3, sortConnectionsForDisplay at line 11, connectionMatchesQuery at line 30, connectionEndpoint at line 61, and connectionTooltip at line 78.
- sortConnectionsForDisplay is generic over DesktopRegistryConnection id, kind, and label fields; connectionEndpoint returns null or a string.
- The first 45 lines of src/store/gateway-switch.test.ts import session, layout, project-scope, session-states, todos, and transcript-tail stores plus gateway-switch helpers $gatewaySwitching, beginGatewaySwitch, endGatewaySwitch, recoverActiveSourceAfterFailedGatewaySwitch, registerGatewaySwitchLifecycle, and wipeSessionListsForGatewaySwitch.
- That test mocks @/lib/query-client with invalidateProfileScopedQueries as a vi.fn().
- src/store/projects.ts exports enterProject(id: string): void at line 96, with calls at lines 123, 278, and 1565.
- src/store contains many test files, including active-work.test.ts, agent-notices.test.ts, agent-plugins.test.ts, approval-mode.test.ts, artifacts.test.ts, background-delegation.test.ts, billing-block.test.ts, bot-chat-scope.test.ts, clarify.test.ts, and coding-status.test.ts.

## Concepts
- connection display sorting
- connection query matching
- gateway switch lifecycle
- Vitest mocking
- project store navigation

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/lib/connection-display.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/store/gateway-switch.test.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 3 · Confidence: 1_
