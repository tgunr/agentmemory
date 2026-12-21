---
type: Error
title: Skill creation rejected — description exceeds 60-char limit
description: skill_manage create action for basic-memory knowledge-management skill
resource: agentmemory://observation/obs_mtg2lnwh_72e38bdbea86
tags: ["skill creation validation", "description length limit", "basic-memory", "SQLite knowledge graph", "markdown vault", "wikilink pollution", "file-watcher re-indexing", "graph extraction", "error"]
timestamp: 2026-08-30T17:15:26.654789+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 4
confidence: 1
---
# Summary

An attempt to create a "basic-memory" skill in the knowledge-management category failed validation because its description was 119 characters, exceeding the 60-character system-prompt budget. The skill content documented basic-memory's architecture (local markdown vault + SQLite index), warned that the file-watcher re-indexes wikilinks into the relation table (polluting it from 8 to 802 relations in one case), and outlined safe visualization and recovery paths. All detail must be moved into the skill body rather than the description.

## Facts
- Skill creation action "create", category "knowledge-management", skill name "basic-memory"
- Error: description 119 chars exceeds 60-char system-prompt budget; index truncates to 57 chars + "...", destroying routing signal
- basic-memory stores plain local markdown files plus a local SQLite index; both human and AI read/write same .md files
- Config at ~/.config/basic-memory/config.json; default project "main"; example vault /Users/davec/basic-memory (symlink to /Users/davec/.startup/basic-memory)
- SQLite index at database_url if set, else ~/.basic-memory/memory.db (live) or ~/.config/basic-memory/memory.db (cleaner earlier copy)
- File-watcher re-indexes wikilinks into relation table; ~850 wikilinks in 61 notes pushed relation count from 8 → 802
- Typical real vault stats: ~188 note entities, 8 real relations, ~21 observations
- Read-only graph extraction via scripts/graph_extract.py; schema at references/sqlite-schema.md

## Concepts
- skill creation validation
- description length limit
- basic-memory
- SQLite knowledge graph
- markdown vault
- wikilink pollution
- file-watcher re-indexing
- graph extraction

## Files
- `~/.config/basic-memory/config.json`
- `~/.basic-memory/memory.db`
- `~/.config/basic-memory/memory.db`
- `scripts/graph_extract.py`
- `references/sqlite-schema.md`
- `/Users/davec/basic-memory`

_Importance: 4 · Confidence: 1_
