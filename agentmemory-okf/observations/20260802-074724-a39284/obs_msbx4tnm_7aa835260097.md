---
type: file_write
title: Document Runtime Error: 404 Session Not Found
description: Detailed root cause analysis and fix proposal for Hermes Desktop
resource: agentmemory://observation/obs_msbx4tnm_7aa835260097
tags: ["Electron IPC", "localStorage persistence", "runtime error analysis", "state synchronization", "self-healing error handling", "file_write"]
timestamp: 2026-08-02T14:51:35.838723+00:00
source: agentmemory
session_id: 20260802_074724_a39284
importance: 6
confidence: 1
---
# Summary

The agent documented a recurring 404 error during Hermes Desktop startup. The error is caused by a mismatch between persisted session tiles in Electron's localStorage and the actual session database in the spawned backend. A fix involving self-healing via tile eviction was proposed.

## Facts
- Error occurs during desktop launch when Electron attempts to hydrate stale session tiles from localStorage.
- The 404 is a runtime response from the spawned backend (tui_gateway), not a build-time or Electron-specific error.
- Stale session IDs are stored in Electron localStorage under 'hermes.desktop.sessionTiles.v2'.
- The 'eviction gap' exists because resolveStoredSession() catches 404s silently without calling discardSessionTile().
- Proposed fix: Call discardSessionTile(storedSessionId) when resolveStoredSession() catches a specific 'Session not found' 404.

## Concepts
- Electron IPC
- localStorage persistence
- runtime error analysis
- state synchronization
- self-healing error handling

## Files
- `/Users/davec/.hermes/profiles/ai/skills/hermes-agent/hermes-desktop-build/references/runtime-session-not-found.md`

_Importance: 6 · Confidence: 1_
