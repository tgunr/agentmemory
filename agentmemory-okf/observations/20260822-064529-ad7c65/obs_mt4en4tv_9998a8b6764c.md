---
type: FileRead
title: Read slash command dispatch logic in createSlashHandler.ts
description: Lines 100-175 of TUI slash handler
resource: agentmemory://observation/obs_mt4en4tv_9998a8b6764c
tags: ["TypeScript slash command dispatch", "TUI gateway request/response", "skill dispatch with display projection", "prefill composer input", "fileread"]
timestamp: 2026-08-22T13:19:16.527798+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 5
confidence: 1
---
# Summary

Read lines 100-175 of createSlashHandler.ts to understand how slash commands are dispatched in the Hermes TUI. The code routes exec/plugin/alias/skill/send/prefill dispatches, with skill sends supporting backend-projected display text and prefill restoring composer input for resubmission. On slash.exec failure it falls back to command.dispatch, and long responses are paged instead of shown inline.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/ui-tui/src/app/createSlashHandler.ts
- Handles dispatch types: exec, plugin, alias, skill, send, and prefill
- Skill dispatches use sendDispatch with optional gateway-projected display text
- Prefill drops backed-up message text into composer for editing (used by /undo)
- Primary request goes to slash.exec; on failure falls back to command.dispatch
- Responses longer than 180 chars or more than 2 lines are paged; shorter ones use sys()

## Concepts
- TypeScript slash command dispatch
- TUI gateway request/response
- skill dispatch with display projection
- prefill composer input

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/createSlashHandler.ts`

_Importance: 5 · Confidence: 1_
