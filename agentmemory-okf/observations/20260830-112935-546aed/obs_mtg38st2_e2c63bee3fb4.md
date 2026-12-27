---
type: file_edit
title: Patched SKILL.md in basic-memory with support files
description: skill_manage post_tool_call hook expanded Support files section
resource: agentmemory://observation/obs_mtg38st2_e2c63bee3fb4
tags: ["skill documentation patch", "wikilink backfill", "SQLite index cleanup", "graph extraction", "file_edit"]
timestamp: 2026-08-30T17:33:26.099217+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 6
confidence: 1
---
# Summary

The skill_manage tool patched SKILL.md in the basic-memory skill, expanding the Support files section from 2 entries to 5. The patch adds documentation for index cleaning, wikilink backfill, and database cleanup scripts, including details about an underscore-vs-space link mismatch that silently drops edges from naive filters.

## Facts
- Patched SKILL.md in skill 'basic-memory' via skill_manage tool (1 replacement)
- Added 3 new support file entries: references/index-cleaner.md, scripts/backfill_wikilinks.py, scripts/clean_bm_index.py
- references/index-cleaner.md documents verified keep-set SQL (8 originals) and the links_to vs links to mismatch that silently drops the 8th edge
- scripts/backfill_wikilinks.py performs idempotent wikilink backfill with --dry preview and sentinel block strip+rewrite
- scripts/clean_bm_index.py deletes synthetic relations, keeps 8 originals, and backs up memory.db first

## Concepts
- skill documentation patch
- wikilink backfill
- SQLite index cleanup
- graph extraction

## Files
- `SKILL.md`
- `references/index-cleaner.md`
- `scripts/backfill_wikilinks.py`
- `scripts/clean_bm_index.py`
- `scripts/graph_extract.py`
- `references/sqlite-schema.md`

_Importance: 6 · Confidence: 1_
