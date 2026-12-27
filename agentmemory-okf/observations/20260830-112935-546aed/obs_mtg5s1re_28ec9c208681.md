---
type: Error
title: Skill creation rejected: description exceeds 60-char budget
description: skill_manage create basic-memory-obsidian-backfill (productivity)
resource: agentmemory://observation/obs_mtg5s1re_28ec9c208681
tags: ["skill management", "basic-memory", "Obsidian wikilinks", "file watcher", "SQLite index pollution", "sentinel block", "fswatch auto-cleaner", "error"]
timestamp: 2026-08-30T18:44:23.399677+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

Attempted to create a productivity skill for backfilling Obsidian wikilinks into basic-memory notes without polluting its SQLite index. The skill_manage tool rejected the creation because the description was 80 characters, exceeding the 60-character system-prompt budget. The skill documents the watcher trap (relations inflated 8 to 765) and a safe path using sentinel blocks, an index cleaner, and scoped git pathspecs.

## Facts
- Skill name: basic-memory-obsidian-backfill; category: productivity
- Rejected because the 80-character description exceeds the 60-character system-prompt budget (one sentence, trigger first, ends with a period)
- Skill index truncates descriptions over 60 chars to 57 chars + "...", destroying routing signal; detail must move into the skill body
- Skill defines a safe backfill of Obsidian [[wikilinks]] into basic-memory notes using idempotent sentinel blocks (<!-- bm-graph-links:start --> ... <!-- bm-graph-links:end -->)
- basic-memory file watcher re-ingests wikilinks into SQLite on any .md mtime change; no config toggle to disable it
- Safe procedure: clean index to true 8 relations, stop touching files, use scoped git add --pathspec-from-file (never git add -A)
- Index cleaner keeps only 8 original relations via exact (relation_type, to_name) allowlist; live auto-cleaner uses fswatch with 3s debounce

## Concepts
- skill management
- basic-memory
- Obsidian wikilinks
- file watcher
- SQLite index pollution
- sentinel block
- fswatch auto-cleaner

## Files
- `~/.hermes/skills/basic-memory-obsidian-backfill/`
- `~/.basic-memory/memory.db`

_Importance: 5 · Confidence: 1_
