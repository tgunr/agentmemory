---
type: Error
title: Skill creation failed: description exceeds 60-char budget
description: skill_manage create action for basic-memory-obsidian-backfill
resource: agentmemory://observation/obs_mtg5scue_53c742c68e9d
tags: ["skill_manage", "basic-memory", "Obsidian wikilinks", "file watcher / WatchService", "description length constraint", "error"]
timestamp: 2026-08-30T18:44:37.762754+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

An attempt to create the basic-memory-obsidian-backfill skill via skill_manage failed because the description field was 67 characters, exceeding the 60-character system-prompt budget. The skill details a safe procedure for backfilling Obsidian wikilinks from basic-memory's relation data using sentinel blocks, index cleaning, and scoped git commits, while avoiding the file-watcher that re-pollutes the SQLite index on any file mtime change. The detail must be moved into the skill body to satisfy the description length constraint.

## Facts
- skill_manage action=create category=productivity name=basic-memory-obsidian-backfill
- Error: description is 67 chars; new skills must fit the 60-char system-prompt budget
- Skill index truncates descriptions to 57 chars + "...", destroying routing signal
- Detail must be moved into the skill body instead of the description
- Backfill derives [[wikilinks]] from basic-memory relation/tag data into sentinel blocks
- basic-memory file-watcher re-ingests wikilinks into SQLite on any .md mtime change
- Watcher polluted index from 8 to 765 relations; safe path cleans back to 8
- Index cleaner: ~/.hermes/skills/basic-memory-obsidian-backfill/scripts/clean_index.py
- Live auto-cleaner: scripts/watch_and_clean.sh with fswatch debounce (3s)

## Concepts
- skill_manage
- basic-memory
- Obsidian wikilinks
- file watcher / WatchService
- description length constraint

## Files
- `~/.hermes/skills/basic-memory-obsidian-backfill/scripts/clean_index.py`
- `~/.hermes/skills/basic-memory-obsidian-backfill/scripts/watch_and_clean.sh`

_Importance: 5 · Confidence: 1_
