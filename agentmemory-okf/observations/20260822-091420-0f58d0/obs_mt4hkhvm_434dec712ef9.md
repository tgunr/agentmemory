---
type: FileRead
title: Read createSlashHandler.ts slash command dispatch logic
description: Partial read (lines 1-80 of 186) of TUI slash command handler in hermes-agent
resource: agentmemory://observation/obs_mt4hkhvm_434dec712ef9
tags: ["slash command dispatch", "slash command handler", "stale response guard / flight id", "fuzzy scoring / tiered name matching", "widget registry fallback", "TUI widget apps", "command alias resolution", "fileread"]
timestamp: 2026-08-22T14:41:12.318915+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 4
confidence: 1
---
# Summary

Read the first 80 lines of the TUI slash command handler, which shows the full dispatch pipeline: static slash registry, widget-app fallback, then catalog alias matching with tiered fuzzy scoring. It also documents the flight-id plus session-id staleness guard used to discard async results from superseded commands. Reading continues from offset 81.

## Facts
- File: /Users/davec/.hermes/hermes-agent/ui-tui/src/app/createSlashHandler.ts, 186 total lines, 6223 bytes, read truncated at line 80
- Exports createSlashHandler(ctx: SlashHandlerContext): (cmd: string) => boolean
- Uses ctx.gateway (gw), ctx.local.catalog, ctx.transcript (page, send, sys)
- Stale-response guard: increments ctx.slashFlightRef.current per invocation and compares flight id plus ui.sid via stale(); guarded() and guardedErr() wrap async callbacks
- runCtx (SlashRunCtx) bundles ctx with flight, guarded, guardedErr, sid, stale, ui
- Dispatch order: findSlashCommand(parsed.name) static registry first, then getWidgetApp(parsed.name) live widget registry fallback via launchWidget, then catalog.canon alias resolution
- Widget fallback covers user widgets from $HERMES_HOME/tui-widgets and /widgets-reload registered after static command table build
- Exact alias match in catalog.canon recurses into handler with canonical command plus argTail if case/alias differs
- Tiered fuzzy name scoring ported from grok-cli slash menu: prefix matches rank above substring matches; only best tier survives; description tiers (score >= 3) never auto-execute
- Ongoing edit/modification pattern uses parseSlashCommand from ../domain/slash.js

## Concepts
- slash command dispatch
- slash command handler
- stale response guard / flight id
- fuzzy scoring / tiered name matching
- widget registry fallback
- TUI widget apps
- command alias resolution

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/createSlashHandler.ts`

_Importance: 4 · Confidence: 1_
