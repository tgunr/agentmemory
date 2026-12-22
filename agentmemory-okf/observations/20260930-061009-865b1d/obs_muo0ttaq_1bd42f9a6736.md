---
type: CommandRun
title: Inspected connections store exports and desktop test scripts
description: Ran grep/ls in ~/.hermes/hermes-agent/apps/desktop to map store API and test commands
resource: agentmemory://observation/obs_muo0ttaq_1bd42f9a6736
tags: ["Zustand store", "vitest", "desktop testing", "commandrun"]
timestamp: 2026-09-30T11:27:39.407777+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

The command surveyed the connections Zustand store's public API and the project's test tooling to understand how desktop connections are managed and tested. It reveals a mix of Zustand-derived atoms/computeds, test-reset helpers, and separate vitest projects for UI vs Electron desktop testing.

## Facts
- src/store/connections.ts exports: $activeConnectionId (line 63), $hasMultipleConnections (line 65), $pendingConnectionId (line 75), _resetConnectionsForTests (line 121), setConnectionsRegistry (line 129), refreshConnectionsRegistry (line 134), initializeConnectionsRegistry (line 223), SelectConnectionOptions interface (line 334), selectConnection function (line 340)
- package.json defines test:desktop scripts via scripts/test-desktop.mjs with variants all/dmg/msix/existing/fresh/lifecycle
- package.json defines test:ui via vitest run --project ui and test:desktop:platforms via vitest run --project electron

## Concepts
- Zustand store
- vitest
- desktop testing

## Files
- `src/store/connections.ts`
- `package.json`

_Importance: 4 · Confidence: 1_
