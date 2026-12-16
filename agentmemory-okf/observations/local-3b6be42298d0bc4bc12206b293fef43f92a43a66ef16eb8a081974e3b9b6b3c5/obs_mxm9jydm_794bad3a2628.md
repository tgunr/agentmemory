---
type: CommandRun
title: Search for 'passive' mode and Hermes backend timeout errors
description: Investigating backend connection timeouts in Electron app
resource: agentmemory://observation/obs_mxm9jydm_794bad3a2628
tags: ["passive connection mode", "backend connection timeout", "Electron main process", "Hermes backend", "commandrun"]
timestamp: 2026-12-13T19:55:30.634332+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

The user searched for occurrences of 'passive' in the Electron main process and identified where Hermes backend connection timeout errors are thrown. This helps correlate connection modes with timeout failure points.

## Facts
- The term 'passive' is used extensively in electron/main.ts to describe connection modes that do not initiate dials (e.g., 'a passive read never dials').
- 'passive' flag is used in ensureRegistryBackend, ensureBackend, and localGatewayDescriptor.
- 'Timed out connecting to Hermes backend' error is raised in multiple test files (backend-health.test.ts, remote-liveness.test.ts, gateway-file-download-transport.test.ts) and electron/main.ts.
- The error in electron/main.ts occurs at lines 5187, 5292, and 7080.

## Concepts
- passive connection mode
- backend connection timeout
- Electron main process
- Hermes backend

## Files
- `electron/main.ts`
- `electron/backend-health.test.ts`
- `electron/remote-liveness.test.ts`
- `electron/gateway-file-download-transport.test.ts`

_Importance: 5 · Confidence: 1_
