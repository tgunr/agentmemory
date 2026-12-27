---
type: FileRead
title: Read connections.ts (lines 95-205)
description: Desktop connection store: registry refresh, restore, and bootstrap wait logic
resource: agentmemory://observation/obs_mtd7btsr_3056d70125a7
tags: ["connection registry", "restore last-used source", "bootstrap descriptor wait", "Electron IPC bridge", "fileread"]
timestamp: 2026-08-28T17:04:27.288020+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 4
confidence: 1
---
# Summary

Inspected the middle section of the desktop connections store. It covers registry refresh from Electron's local store, persisting last-used connection with timeout and error swallowing, and a bounded wait for the primary connection descriptor before restoring the last-used source during initialization.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connections.ts (459 lines total)
- _resetConnectionsForTests resets $lastProfileByConnection, pendingTarget, restoreAttempted, switchRevision, and $pendingConnectionId
- refreshConnectionsRegistry calls window.hermesDesktop.connections.list() and sets registry; no backend contact
- rememberConnection calls setLastUsed(connectionId) with SWITCH_REMEMBER_TIMEOUT_MS timeout; failures are swallowed
- waitForInitialConnection blocks registry restore until $connection publishes, bounded by BOOT_DESCRIPTOR_WAIT_TIMEOUT_MS; listener always torn down
- initializeConnectionsRegistry loads registry once, sets restoreAttempted, then waits for initial connection before restoring last-used source
- Restore is skipped if user already selected a source during boot settling

## Concepts
- connection registry
- restore last-used source
- bootstrap descriptor wait
- Electron IPC bridge

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connections.ts`

_Importance: 4 · Confidence: 1_
