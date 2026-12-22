---
type: Search
title: Chat UI catalog retrieval via ctx.local
description: Searched how slash command catalog flows into createSlashHandler and where ctx.local is populated
resource: agentmemory://observation/obs_mt2zig1i_6c039bf22539
tags: ["slash command catalog", "ctx.local", "canon alias matching", "search"]
timestamp: 2026-08-21T13:27:57.360957+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 5
confidence: 1
---
# Summary

The investigation traced how the chat UI obtains its slash-command catalog: createSlashHandler.ts pulls `catalog` from `ctx.local`, then uses `catalog.canon` to match slash aliases against user input. The catalog is populated via `ctx.local.setCatalog()` in ops.ts, and core.ts also reads categories and skillCount from ctx.local.catalog for UI panels.

## Facts
- createSlashHandler.ts line 15 destructures `const { catalog } = ctx.local`
- catalog.canon is used at lines 64-85 for exact and fuzzy matching of slash command aliases
- ctx.local.setCatalog(...) is called in slash/commands/ops.ts line 477
- core.ts lines 97-103 reads ctx.local.catalog?.categories and ctx.local.catalog?.skillCount
- Relevant files live under /Users/davec/.hermes/hermes-agent/ui-tui/src/app/

## Concepts
- slash command catalog
- ctx.local
- canon alias matching

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/createSlashHandler.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/slash/commands/ops.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/slash/commands/core.ts`

_Importance: 5 · Confidence: 1_
