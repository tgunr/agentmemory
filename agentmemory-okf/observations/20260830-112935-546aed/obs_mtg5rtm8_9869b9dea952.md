---
type: Error
title: Skill creation rejected: description exceeds 60-char limit
description: skill_manage create action for basic-memory-obsidian-backfill
resource: agentmemory://observation/obs_mtg5rtm8_9869b9dea952
tags: ["skill management", "description length constraint", "basic-memory Obsidian wikilink backfill", "error"]
timestamp: 2026-08-30T18:44:12.844752+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 4
confidence: 1
---
# Summary

The skill_manage tool rejected creation of the basic-memory-obsidian-backfill skill because its description exceeded the 60-character system-prompt limit. The skill details a safe procedure for deriving Obsidian wikilinks from basic-memory relation data using sentinel blocks, an index cleaner to maintain 8 true relations, and scoped git commits to avoid sweeping credentials.

## Facts
- Skill action: create, category: productivity, name: basic-memory-obsidian-backfill
- Error: description is 128 chars, must fit 60-char system-prompt budget (one sentence, trigger first, ends with period)
- Skill purpose: backfill Obsidian [[wikilinks]] into basic-memory notes without polluting SQLite relation index
- Safe path uses sentinel blocks, index cleaner to restore 8 true relations, scoped git add pathspec
- basic-memory file-watcher re-ingests wikilinks on any .md mtime change, inflating relation index from 8 to 765
- Related scripts: scripts/clean_index.py, scripts/watch_and_clean.sh

## Concepts
- skill management
- description length constraint
- basic-memory Obsidian wikilink backfill

## Files
- `~/.hermes/skills/basic-memory-obsidian-backfill/`
- `scripts/clean_index.py`
- `scripts/watch_and_clean.sh`

_Importance: 4 · Confidence: 1_
