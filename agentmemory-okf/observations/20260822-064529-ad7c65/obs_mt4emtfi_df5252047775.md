---
type: CommandRun
title: Grepped slash command handling in createSlashHandler.ts
description: Terminal grep in /Users/davec/.hermes/hermes-agent found gateway request paths for slash commands
resource: agentmemory://observation/obs_mt4emtfi_df5252047775
tags: ["SlashHandlerContext", "slash.exec", "command.dispatch", "TUI slash commands", "TypeScript", "commandrun"]
timestamp: 2026-08-22T13:19:01.754914+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 2
confidence: 1
---
# Summary

A grep inspection located slash command dispatch logic in ui-tui/src/app/createSlashHandler.ts. It shows a factory function and two gateway request paths, slash.exec and command.dispatch, plus an error for an invalid command.dispatch response. This helps trace how TUI slash commands are handled and where responses are validated.

## Facts
- Grep ran in /Users/davec/.hermes/hermes-agent on ui-tui/src/app/createSlashHandler.ts for createSlashHandler, _handleSlash, slash.exec, command.dispatch, and onSlash.
- createSlashHandler is exported at line 13 with signature createSlashHandler(ctx: SlashHandlerContext): (cmd: string) => boolean.
- Line 103 returns sys('error: invalid response: command.dispatch').
- Line 154 calls gw.request with slash.exec and an object containing command: cmd.slice(1) and session_id: sid.
- Line 171 calls gw.request with command.dispatch and an object containing arg: parsed.arg, name: parsed.name, and session_id: sid.
- The terminal command exited with code 0.

## Concepts
- SlashHandlerContext
- slash.exec
- command.dispatch
- TUI slash commands
- TypeScript

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/createSlashHandler.ts`

_Importance: 2 · Confidence: 1_
