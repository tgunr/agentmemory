---
type: CommandRun
title: grep found slash.exec dispatch at line 154
description: Searched createSlashHandler.ts for command dispatch patterns
resource: agentmemory://observation/obs_mt4eohos_e22a98d53807
tags: ["slash command handler", "createSlashHandler.ts", "RPC request dispatch", "Hermes agent UI TUI", "commandrun"]
timestamp: 2026-08-22T13:20:19.849704+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 3
confidence: 1
---
# Summary

A terminal grep command searched the Hermes agent UI TUI source for command dispatch patterns and found a single match at line 154 where a slash.exec RPC request is dispatched via gw.request with command and session_id parameters.

## Facts
- Line 154 of createSlashHandler.ts: gw.request<SlashExecResponse>('slash.exec', { command: cmd.slice(1), session_id: sid })
- Grep searched for: def asCommandDispatch, slash.exec, 4018, skill command
- Only one match found; exit code 0, no error
- File path: /Users/davec/.hermes/hermes-agent/ui-tui/src/app/createSlashHandler.ts

## Concepts
- slash command handler
- createSlashHandler.ts
- RPC request dispatch
- Hermes agent UI TUI

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/createSlashHandler.ts`

_Importance: 3 · Confidence: 1_
