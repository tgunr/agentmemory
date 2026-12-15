---
type: Search
title: Search for passive spawn and backend errors
description: Searching for 'assertNotPassiveSpawn' and 'no warm backend' patterns
resource: agentmemory://observation/obs_mxm9jnn4_933119ecf656
tags: ["passive spawn", "backend connection pooling", "Electron main process", "mocking backend errors", "search"]
timestamp: 2026-12-13T19:55:16.720917+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

The search identified how the system distinguishes between passive version probes and active backend connections. The `assertNotPassiveSpawn` function is a key guard in the Electron main process to prevent unintended side effects during passive requests.

## Facts
- Found 102 matches for the search pattern.
- In `machine-versions-contact.test.ts`, a test mocks a rejection with 'no warm backend' to test passive contact behavior.
- In `electron/main.ts`, `assertNotPassiveSpawn` is imported from `./host-backend-singleton` and used in a connection handling block (line 9876).
- A 'passive' flag is used to determine if a process should avoid opening SSH tunnels or spawning child processes.

## Concepts
- passive spawn
- backend connection pooling
- Electron main process
- mocking backend errors

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/machine-versions-contact.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/main.ts`

_Importance: 5 · Confidence: 1_
