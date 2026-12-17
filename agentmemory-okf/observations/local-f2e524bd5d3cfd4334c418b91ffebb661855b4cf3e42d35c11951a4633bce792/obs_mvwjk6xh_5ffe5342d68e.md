---
type: discovery
title: Inspect slash command registry structure
description: Exploring the ui-tui command implementation
resource: agentmemory://observation/obs_mvwjk6xh_5ffe5342d68e
tags: ["command registry pattern", "TypeScript", "slash commands", "O(1) lookup", "discovery"]
timestamp: 2026-10-31T15:13:54.961993+00:00
source: agentmemory
session_id: local-f2e524bd5d3cfd4334c418b91ffebb661855b4cf3e42d35c11951a4633bce792
importance: 4
confidence: 1
---
# Summary

The user inspected the contents of the slash command directory and the implementation of `registry.ts`. This reveals how the TUI manages command registration and retrieval using a centralized registry pattern.

## Facts
- Slash commands are composed of various modules: core, debug, ops, projects, session, setup, subscription, topup, and wake.
- The registry uses a flattened array `SLASH_COMMANDS` combining all command sets.
- Commands are indexed in a Map `byName` for O(1) lookup by name or alias.
- Lookup is case-insensitive via `name.toLowerCase()`.

## Concepts
- command registry pattern
- TypeScript
- slash commands
- O(1) lookup

## Files
- `src/app/slash/registry.ts`
- `src/app/slash/types.ts`

_Importance: 4 · Confidence: 1_
