---
type: FileRead
title: Inspect createSlashHandler.ts for catalog resolution logic
description: How the TUI slash handler resolves commands via catalog.canon and widget registry
resource: agentmemory://observation/obs_mt2za4ji_39588e11c20c
tags: ["slash command resolution", "command catalog", "TUI chat UI", "fuzzy command matching", "fileread"]
timestamp: 2026-08-21T13:21:29.208417+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 5
confidence: 1
---
# Summary

The terminal read revealed how the TUI chat UI obtains and uses the command catalog: it comes from ctx.local.catalog, whose .canon map maps aliases to canonical command names. The slash handler resolves commands in priority order—static registry, live widget registry, then catalog alias resolution with exact and tiered fuzzy matching. This explains how skills/commands become invocable slash commands in the UI.

## Facts
- File: ~/.hermes/hermes-agent/ui-tui/src/app/createSlashHandler.ts
- catalog is sourced from ctx.local (SlashHandlerContext.local)
- catalog.canon is a map of alias to canonical command name used for resolution
- Resolution order: static command table (findSlashCommand) first, then widget registry (getWidgetApp), then catalog.canon
- catalog.canon supports exact alias match and tiered fuzzy scoring (scoreSlashMenuItem) with prefix over substring priority
- Fuzzy matches only auto-execute when a single best-tier match exists; description-tier scores (>=3) never auto-execute
- Widget apps registered after static table (user widgets, /widgets-reload) dispatch via launchWidget

## Concepts
- slash command resolution
- command catalog
- TUI chat UI
- fuzzy command matching

## Files
- `~/.hermes/hermes-agent/ui-tui/src/app/createSlashHandler.ts`

_Importance: 5 · Confidence: 1_
