---
type: Error
title: Skill creation failed — description exceeds 60-char budget
description: skill_manage create action for "basic-memory" skill
resource: agentmemory://observation/obs_mtg37821_ac58b56b7e9f
tags: ["skill management", "description length constraint", "basic-memory", "WatchService re-ingestion pitfall", "Obsidian wikilink backfill", "SQLite index pollution", "error"]
timestamp: 2026-08-30T17:32:12.547797+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

The user attempted to create a "basic-memory" skill via skill_manage, but creation failed because the description field was 294 characters, far exceeding the 60-character system-prompt budget. The error mandates a one-sentence description starting with the trigger and ending with a period, with all detail moved into the skill body. This matters because the skill contains critical operational guidance about the WatchService re-ingestion pitfall that corrupts basic-memory's relation table, plus safe paths for Obsidian integration and index cleaning.

## Facts
- Skill name: basic-memory
- Action: create
- Description was 294 chars; system-prompt budget is 60 chars (one sentence, trigger first, ends with period)
- Skill index truncates descriptions over 60 chars to 57 chars + "...", destroying the routing signal
- Error instructs to move detail into the skill body instead of the description field
- Skill content covers basic-memory: local markdown knowledge graph, SQLite index, MCP file-watcher, Obsidian integration
- Critical pitfall documented: WatchService re-ingests [[wikilinks]] as real relations, polluting the graph (8 → 765 relations in one respawn)
- Real paths: vault /Users/davec/.startup/basic-memory (symlink /Users/davec/basic-memory), index /Users/davec/.basic-memory/memory.db

## Concepts
- skill management
- description length constraint
- basic-memory
- WatchService re-ingestion pitfall
- Obsidian wikilink backfill
- SQLite index pollution

## Files
- `/Users/davec/.startup/basic-memory`
- `/Users/davec/.basic-memory/memory.db`

_Importance: 5 · Confidence: 1_
