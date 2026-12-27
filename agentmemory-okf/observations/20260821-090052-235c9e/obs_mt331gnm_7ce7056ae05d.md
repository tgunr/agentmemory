---
type: FileRead
title: Read slash command dispatch handler in createSlashHandler.ts
description: Lines 101-186 of /Users/davec/.hermes/hermes-agent/ui-tui/src/app/createSlashHandler.ts
resource: agentmemory://observation/obs_mt331gnm_7ce7056ae05d
tags: ["slash command handler", "TypeScript", "TUI gateway request", "dispatch types: skill, send, prefill, alias", "composer input", "fileread"]
timestamp: 2026-08-21T15:06:43.471479+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 3
confidence: 1
---
# Summary

Read the tail end of createSlashHandler.ts showing how slash command responses are dispatched by type. The code routes exec/plugin/alias results directly, handles skill/send/prefill dispatches with distinct display vs message semantics, and falls back from slash.exec to command.dispatch on failure. This reveals the TUI's command execution model and its tight coupling with a locally-spawned gateway.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/ui-tui/src/app/createSlashHandler.ts, total 186 lines, 6223 bytes
- Handles dispatch types: exec, plugin, alias, skill, send, prefill
- Skill/send types use sendDispatch helper distinguishing display (projected invocation) vs message (expanded body)
- Prefill type (e.g., /undo) drops message into composer via ctx.composer.setInput for editing instead of immediate submission
- Makes gw.request('slash.exec', ...) then falls back to gw.request('command.dispatch', ...) on error with stale() guards
- Long responses (>180 chars or >2 non-empty lines) use page(), short ones use sys()

## Concepts
- slash command handler
- TypeScript
- TUI gateway request
- dispatch types: skill, send, prefill, alias
- composer input

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/createSlashHandler.ts`

_Importance: 3 · Confidence: 1_
