---
type: discovery
title: Session branch prompt cache pitfalls documented in project-context
description: project-context skill patched with branch/fork caching behavior
resource: agentmemory://observation/obs_muwf0vwg_c165ab7f24d2
tags: ["session branching", "prompt cache invalidation", "_cached_system_prompt", "invalidate_system_prompt", "quick_commands", "discovery"]
timestamp: 2026-10-06T08:27:13.405675+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 5
confidence: 1
---
# Summary

Patched project-context with pitfalls about session branching and prompt caching. Branch sessions inherit the parent's cached system prompt, so AGENTS.md/SOUL.md edits don't propagate until a new session or `invalidate_system_prompt` is called. Quick commands update immediately on next dispatch, though the autocomplete catalog may require a reopen.

## Facts
- `/branch` (alias `/fork`) copies parent's `_cached_system_prompt` verbatim into child session, preserving old AGENTS.md/SOUL.md bytes
- Edits to AGENTS.md/SOUL.md only appear in a new session (`/new`) or after `invalidate_system_prompt` invalidation
- `quick_commands` reload from config per dispatch via `_load_cfg()`, requiring no restart
- Completion catalog is a separate RPC and may need a reopen to show new entries in autocomplete

## Concepts
- session branching
- prompt cache invalidation
- _cached_system_prompt
- invalidate_system_prompt
- quick_commands

_Importance: 5 · Confidence: 1_
