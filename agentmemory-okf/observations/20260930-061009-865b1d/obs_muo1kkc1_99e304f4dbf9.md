---
type: CommandRun
title: Inspect desktop connection display, session store, and test config
description: Exploration of Hermes desktop app structure and Vitest setup
resource: agentmemory://observation/obs_muo1kkc1_99e304f4dbf9
tags: ["Nanostores atoms", "Vitest jsdom configuration", "connection display helpers", "commandrun"]
timestamp: 2026-09-30T11:48:27.503615+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

Explored the Hermes desktop app to locate connection display helpers, the session connection atom, and test configuration. This confirms the frontend uses Nanostores atoms and Vitest with a jsdom environment for src tests.

## Facts
- src/lib/connection-display.ts exports CONNECTION_SEARCH_THRESHOLD, sortConnectionsForDisplay, connectionMatchesQuery, connectionEndpoint, and connectionTooltip
- src/store/session.ts exports $connection as atom<HermesConnection | null>
- vitest.config.ts uses jsdom environment for src/**/*.test.{ts,tsx} and node for electron/scripts/e2e tests
- vitest css include is limited to status-stack.css
- gateway-switch.test.ts imports gateway-switch lifecycle helpers and multiple session/layout/project-scope atoms
- Repository contains numerous store test files under src/store/*.test.ts

## Concepts
- Nanostores atoms
- Vitest jsdom configuration
- connection display helpers

## Files
- `src/lib/connection-display.ts`
- `src/store/session.ts`
- `vitest.config.ts`
- `src/store/gateway-switch.test.ts`

_Importance: 4 · Confidence: 1_
