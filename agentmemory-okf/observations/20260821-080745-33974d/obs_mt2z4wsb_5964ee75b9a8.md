---
type: CommandRun
title: Slash command dispatch flow in Hermes UI-TUI
description: grep for slash command handling across ui-tui app and gateway source
resource: agentmemory://observation/obs_mt2z4wsb_5964ee75b9a8
tags: ["slash command dispatch", "command.dispatch IPC", "slash.exec IPC", "Hermes UI-TUI", "commandrun"]
timestamp: 2026-08-21T13:17:25.878474+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 5
confidence: 1
---
# Summary

Searched the Hermes agent UI-TUI source for slash command dispatch logic. Found that slash commands are regex-parsed in useSubmission.ts, then dispatched through createSlashHandler.ts via IPC requests slash.exec or command.dispatch to the gateway. The gateway directory search returned no matches for the queried patterns.

## Facts
- Slash arguments parsed via regex `/^\/\S+\s+([\s\S]+)$/` in useSubmission.ts:26
- dispatchSubmission callback defined in useSubmission.ts:227 and wired in useMainApp.ts
- Slash commands sent via gw.request('slash.exec', { command, session_id }) in createSlashHandler.ts:154 and slash/commands/ops.ts
- Skill/bundle dispatches use gw.request('command.dispatch', { arg, name, session_id }) in createSlashHandler.ts:171
- submissionCore.ts:41 notes submitted prompts are pre-resolved as neither slash commands nor widget input
- No gateway dispatch results were returned for quick_commands/slash.command patterns

## Concepts
- slash command dispatch
- command.dispatch IPC
- slash.exec IPC
- Hermes UI-TUI

## Files
- `~/.hermes/hermes-agent/ui-tui/src/app/useSubmission.ts`
- `~/.hermes/hermes-agent/ui-tui/src/app/submissionCore.ts`
- `~/.hermes/hermes-agent/ui-tui/src/app/createSlashHandler.ts`
- `~/.hermes/hermes-agent/ui-tui/src/app/useMainApp.ts`
- `~/.hermes/hermes-agent/ui-tui/src/app/slash/commands/ops.ts`
- `~/.hermes/hermes-agent/ui-tui/src/app/slash/commands/session.ts`

_Importance: 5 · Confidence: 1_
