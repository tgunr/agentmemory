---
type: CommandRun
title: Dry-run count of relation rows to keep vs delete in memory.db
description: Read-only SQLite audit before pruning 802 rows from the relation table
resource: agentmemory://observation/obs_mtg2gaa5_3d0982e9c663
tags: ["SQLite dry-run query", "relation table pruning", "Basic Memory database schema", "SQL predicate correctness", "数据清理", "commandrun"]
timestamp: 2026-08-30T17:11:15.710018+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 6
confidence: 1
---
# Summary

A dry-run query was executed against the Basic Memory SQLite database to preview a relation-table prune, showing 802 total relations with only 7 proposed survivors and 795 deletions. The surviving rows are the six token/secret-category `**` relations from note id 15 plus a single `links_to` 'memory:MEMORY_ID' row. Notably, one of the three keep branches contains an embedded shell expression rather than valid SQL logic, so it silently matched zero rows and should be rewritten before actually applying the deletion.

## Facts
- Database: /Users/davec/.basic-memory/memory.db, table `relation`
- Total relations: 802; rows matching keep predicate: 7; would-delete: 795
- Kept rows from from_id=15 with relation_type='**': GitHub Tokens, BitBucket API Token, AI Services API Keys, Google Services API Keys, Cloudflare API Tokens, Discord Bot Token
- Kept row: (47, 'links_to', 'memory:MEMORY_ID')
- Keep predicate has three OR branches: relation_type='**' with the 6 token note names; relation_type='links to' AND to_name='"$(basename "$link")" != *.*'; relation_type='links_to' AND to_name='memory:MEMORY_ID'
- Output header says "8 kept rows" but only 7 rows actually matched (the shell-fragment branch matched nothing)
- The second branch embeds a bash snippet (`"$(basename "$link")" != *.*`) inside SQL, so it can never match real relation rows
- Command was a heredoc python3 script, exit_code 0, timeout 120

## Concepts
- SQLite dry-run query
- relation table pruning
- Basic Memory database schema
- SQL predicate correctness
- 数据清理

## Files
- `/Users/davec/.basic-memory/memory.db`

_Importance: 6 · Confidence: 1_
