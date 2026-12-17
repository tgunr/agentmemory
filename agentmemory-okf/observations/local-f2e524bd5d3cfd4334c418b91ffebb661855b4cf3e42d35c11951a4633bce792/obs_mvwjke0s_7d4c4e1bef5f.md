---
type: FileRead
title: Read slash command handler implementation
description: Examining src/app/createSlashHandler.ts in ui-tui
resource: agentmemory://observation/obs_mvwjke0s_7d4c4e1bef5f
tags: ["slash command handler", "command dispatch pattern", "alias expansion", "prefix matching", "stale state prevention", "tiered name scoring", "fileread"]
timestamp: 2026-10-31T15:14:04.153618+00:00
source: agentmemory
session_id: local-f2e524bd5d3cfd4334c418b91ffebb661855b4cf3e42d35c11951a4633bce792
importance: 5
confidence: 1
---
# Summary

The user inspected the implementation of createSlashHandler to understand how slash commands are parsed, validated, and dispatched. The logic includes complex handling for aliases, widget apps, and tiered name scoring to resolve ambiguous commands.

## Facts
- The handler supports alias expansion and prefix-based command resolution.
- Uses a "flight" reference (ctx.slashFlightRef.current) to prevent stale command execution.
- Implements a tiered scoring system for command matching (ported from grok-cli).
- Supports widget app dispatch via getWidgetApp(parsed.name).
- Provides "guarded" and "guardedErr" wrappers to ensure commands only run if they aren't stale.

## Concepts
- slash command handler
- command dispatch pattern
- alias expansion
- prefix matching
- stale state prevention
- tiered name scoring

## Files
- `~/.hermes/hermes-agent/ui-tui/src/app/createSlashHandler.ts`

_Importance: 5 · Confidence: 1_
