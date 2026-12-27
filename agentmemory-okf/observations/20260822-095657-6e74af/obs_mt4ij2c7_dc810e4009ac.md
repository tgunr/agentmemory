---
type: CommandRun
title: Located slash.exec command dispatch implementation
description: Searched desktop app source for slash.exec / command.dispatch references
resource: agentmemory://observation/obs_mt4ij2c7_dc810e4009ac
tags: ["slash command dispatch", "command.dispatch", "requestGateway", "RPC commands", "HermesCLI", "commandrun"]
timestamp: 2026-08-22T15:08:05.140678+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

A grep search identified where slash command execution is dispatched in the Hermes desktop agent. The core implementation lives in use-prompt-actions/slash.ts, which calls requestGateway with 'slash.exec' at line 373, while desktop-slash-commands.ts documents the exec command routing to the backend via slash.exec / command.dispatch.

## Facts
- Command searched apps/desktop/src for "slash.exec" or "command.dispatch" in .ts/.tsx files
- Main dispatch implementation is in apps/desktop/src/app/session/hooks/use-prompt-actions/slash.ts at line 373: const result = await requestGateway<unknown>('slash.exec', {...
- Other files referencing slash.exec/command.dispatch: desktop-slash-commands.ts (lines 77, 80), summarize-command.ts, goals.ts
- slash.ts contains comments about slash.exec worker timeout/crash handling and RPC commands bypassing slash.exec via dedicated gateway handler
- desktop-slash-commands.ts documents "exec" → runs on backend via slash.exec / command.dispatch

## Concepts
- slash command dispatch
- command.dispatch
- requestGateway
- RPC commands
- HermesCLI

## Files
- `apps/desktop/src/app/session/hooks/use-prompt-actions/slash.ts`
- `apps/desktop/src/lib/desktop-slash-commands.ts`
- `apps/desktop/src/lib/summarize-command.ts`
- `apps/desktop/src/store/goals.ts`

_Importance: 5 · Confidence: 1_
