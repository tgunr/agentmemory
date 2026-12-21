---
type: FileRead
title: Read slash command dispatch handling in TUI createSlashHandler
description: Lines 100-129 of 186 in createSlashHandler.ts: dispatch type routing for exec/plugin/alias/skill
resource: agentmemory://observation/obs_mt4hkvbu_b64ec46d439e
tags: ["slash command dispatch", "TUI gateway protocol", "command alias resolution", "skill/bundle expansion", "version skew avoidance", "fileread"]
timestamp: 2026-08-22T14:41:29.719487+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 4
confidence: 1
---
# Summary

Inspecting the slash-command dispatch section of the TUI's createSlashHandler reveals how gateway dispatch responses are routed: exec/plugin produce system output, aliases recursively re-dispatch with the argument tail, and skills/bundles send the expanded message while displaying the gateway-projected invocation string. The comment documents the deliberate lack of a client-side fallback, justified by the TUI and gateway sharing a checkout.

## Facts
- File: /Users/davec/.hermes/hermes-agent/ui-tui/src/app/createSlashHandler.ts, 186 total lines, 6223 bytes; read offset=100 limit=30 (truncated, continue at offset=130)
- Parsed response validated via asCommandDispatch(raw); on failure returns sys('error: invalid response: command.dispatch')
- d.type === 'exec' or 'plugin' returns sys(d.output || '(no output)')
- d.type === 'alias' re-invokes handler(`/${d.target}${argTail}`) and returns void
- Skill/bundle dispatch `message` is the expanded skill body (model-facing scaffolding); `display` is the gateway-projected invocation shown in the transcript
- sendDispatch(display, message) uses send(message, true, shown) when display trims non-empty, else send(message)
- Skill dispatch with missing/blank message returns sys(`/${parsed.name}: skill payload missing message`)
- No client-side fallback projection because the TUI spawns its gateway from the same checkout, so no version skew (unlike desktop, which can meet an older backend)

## Concepts
- slash command dispatch
- TUI gateway protocol
- command alias resolution
- skill/bundle expansion
- version skew avoidance

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/createSlashHandler.ts`

_Importance: 4 · Confidence: 1_
