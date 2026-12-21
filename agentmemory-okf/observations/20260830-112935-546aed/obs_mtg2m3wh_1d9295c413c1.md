---
type: Error
title: Skill creation failed — description exceeds 60-char limit
description: skill_manage action=create category=knowledge-management
resource: agentmemory://observation/obs_mtg2m3wh_1d9295c413c1
tags: ["basic-memory", "MCP knowledge server", "SQLite index", "graph extraction", "wikilink pollution", "skill management", "error"]
timestamp: 2026-08-30T17:15:47.390733+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

An attempt to register a basic-memory skill for safely operating on MCP markdown knowledge files and extracting their graph was rejected because the skill description exceeded the 60-character limit. The skill body documents vault/config locations, SQLite index structure, sparse-graph expectations, read-only extraction via scripts/graph_extract.py, and the wikilink pollution pitfall with recovery steps.

## Facts
- Skill creation rejected: description is 79 chars; new skills must fit 60-char system-prompt budget (one sentence, trigger first, ends with period)
- Skill index truncates descriptions to 57 chars + '...', destroying routing signal; detail must move into skill body
- basic-memory stores knowledge as plain local markdown files plus a local SQLite index; both human and AI read/write same .md files
- Vault path from ~/.config/basic-memory/config.json (default project main); example: /Users/davec/basic-memory (symlink to /Users/davec/.startup/basic-memory)
- SQLite index: database_url if set, else ~/.basic-memory/memory.db (live) or ~/.config/basic-memory/memory.db (cleaner earlier state)
- Relation table holds only authored relations (<10 across 100+ notes); graph sparsity is by design
- Wikilink pitfall: watcher parses [[wikilinks]] into relation table; backfilling ~850 wikilinks into 61 notes pushed relations from 8 to 802
- Recovery: remove wikilink blocks from disk, confirm DB count stops climbing, then DELETE FROM relation WHERE NOT (<keep-set>)

## Concepts
- basic-memory
- MCP knowledge server
- SQLite index
- graph extraction
- wikilink pollution
- skill management

## Files
- `~/.config/basic-memory/config.json`
- `~/.basic-memory/memory.db`
- `~/.config/basic-memory/memory.db`
- `scripts/graph_extract.py`
- `references/sqlite-schema.md`

_Importance: 5 · Confidence: 1_
