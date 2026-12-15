---
type: file_edit
title: Update build troubleshooting guide
description: Documenting runtime 'Session not found' error in SKILL.md
resource: agentmemory://observation/obs_msbx4tp5_9f88bcdaabd3
tags: ["runtime vs build error", "IPC bridge error", "stale session tiles", "session eviction logic", "electron main process", "file_edit"]
timestamp: 2026-08-02T14:51:35.894873+00:00
source: agentmemory
session_id: 20260802_074724_a39284
importance: 5
confidence: 1
---
# Summary

Updated the troubleshooting documentation to distinguish between build errors and specific runtime launch errors. Added detailed context regarding the 'Session not found' 404 error, its root cause in session tile persistence, and the identified logic gap in the eviction fix.

## Facts
- The "Session not found" 404 error in 'hermes:api' is a runtime launch error, not a build error.
- Root cause: stale persisted session tiles in the desktop referencing IDs absent from the backend's state.db.
- The current `discardSessionTile()` logic only handles WS-resume paths, failing to clean up REST by-id lookups in `resolveStoredSession()`.
- Error manifests in `electron-main.mjs` via the main-process IPC bridge.

## Concepts
- runtime vs build error
- IPC bridge error
- stale session tiles
- session eviction logic
- electron main process

## Files
- `/Users/davec/.hermes/profiles/ai/skills/hermes-agent/hermes-desktop-build/SKILL.md`

_Importance: 5 · Confidence: 1_
