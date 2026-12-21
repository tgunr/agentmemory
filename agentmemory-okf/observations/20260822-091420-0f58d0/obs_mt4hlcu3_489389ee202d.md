---
type: FileRead
title: Read slash command handler logic (lines 130-179)
description: createSlashHandler.ts in Hermes UI-TUI app
resource: agentmemory://observation/obs_mt4hlcu3_489389ee202d
tags: ["slash command dispatch", "TUI slash handler", "command fallback", "gw.request", "message send/prefill", "fileread"]
timestamp: 2026-08-22T14:41:52.437513+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 5
confidence: 1
---
# Summary

Read the middle section of createSlashHandler.ts showing slash command execution logic. The handler processes 'send' and 'prefill' dispatch types, then makes an async slash.exec request via gw.request, paging long output or falling back to command.dispatch on error. Stale-request guards prevent acting on outdated responses.

## Facts
- File: /Users/davec/.hermes/hermes-agent/ui-tui/src/app/createSlashHandler.ts (186 lines, 6223 bytes)
- Lines 130-179 read via offset=130, limit=50; truncated, hint to use offset=180
- 'send' type dispatches message via sendDispatch or reports empty message via sys
- 'prefill' type drops backed-up message text into ctx.composer.setInput for editing/resubmission
- gw.request('slash.exec', {command, session_id}) executes slash commands asynchronously
- Responses checked with stale() guard; asCommandDispatch(r) routes to handleDispatch if matched
- Output longer than 180 chars or more than 2 non-empty lines is paged; otherwise sent via sys
- Catch fallback retries via gw.request('command.dispatch', {arg, name, session_id}) then handleDispatch

## Concepts
- slash command dispatch
- TUI slash handler
- command fallback
- gw.request
- message send/prefill

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/createSlashHandler.ts`

_Importance: 5 · Confidence: 1_
