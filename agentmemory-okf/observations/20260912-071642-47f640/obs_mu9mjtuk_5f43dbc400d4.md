---
type: FileRead
title: Read host SDK state atoms and methods from src/sdk/index.ts
description: Lines 639-720 of desktop app SDK exposing chat/session state and async host doors
resource: agentmemory://observation/obs_mu9mjtuk_5f43dbc400d4
tags: ["SDK host state atoms", "desktop app plugin API", "readonlyAtom", "fileread"]
timestamp: 2026-09-20T09:39:12.472890+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

Read a section of the desktop app's SDK index.ts to inspect the host object's state atoms and public methods. This reveals the plugin-facing API surface for reading chat session state (focused session, usage, gateway, model, profile) and triggering async host actions like logging and MCP OAuth completion.

## Facts
- File path: ~/.hermes/hermes-agent/apps/desktop/src/sdk/index.ts
- Command used: sed -n '639,720p' to view lines 639-720
- Exposes host.state with readonlyAtoms: activeSessionId, awaitingResponse, busy, busyBySession, connectionId, cwd, focusedSessionId, focusedSessionOwner, focusedSessionProfile, focusedStoredSessionId, focusedUsage, gateway, model, profile, viewport
- Exposes host methods: notify, notifyError, logs (async), completeMcpOAuth (async with catalogPreset option)
- All host doors are async-safe; sync throws become rejections for plugin .catch()
- Output was truncated at completeMcpOAuth body

## Concepts
- SDK host state atoms
- desktop app plugin API
- readonlyAtom

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/sdk/index.ts`

_Importance: 3 · Confidence: 1_
