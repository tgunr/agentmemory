---
type: CommandRun
title: Verify live relation/entity counts in basic-memory SQLite DB after file revert
description: Confirms whether tag-neighbor relations were dropped after reverting a file
resource: agentmemory://observation/obs_mtg2fidy_8769c4e013e0
tags: ["SQLite inspection", "basic-memory knowledge graph", "relation vs entity counts", "tag-neighbor relations", "wikilink parsing artifacts", "数据库关系计数", "commandrun"]
timestamp: 2026-08-30T17:10:39.564441+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

After reverting a file, the agent re-queried the basic-memory SQLite database to check whether tag-neighbor relations had disappeared. The database still holds 802 relations across 188 entities, and sampled rows show suspicious relation types ('**') and parser-artifact targets such as shell fragments and placeholder names. The ad-hoc exclusion query returned 794, effectively matching everything, so it did not isolate genuine non-original targets.

## Facts
- Queried /Users/davec/.basic-memory/memory.db with sqlite3 (python3 -c) at 2026-08-30T17:10:39Z
- Live counts after file revert: relation = 802, entity = 188
- Sample relations include ('links_to', '"$(basename "$link")" != *.*'), ('**', 'AI Services API Keys'), ('**', 'BitBucket API Token'), ('**', 'Cloudflare API Tokens'), ('**', 'Discord Bot Token'), ('**', 'GitHub Tokens'), ('**', 'Google Services API Keys'), ('links_to', 'memory:MEMORY_ID')
- A count of 'links_to' relations excluding targets like '%Token%', 'memory:%', and '%"%' returned 794 — the filter was essentially ineffective since it matched nearly all relations
- Relation rows contain malformed/artifact targets ('**', shell snippet fragments, 'memory:MEMORY_ID'), indicating parser noise or unresolved wikilinks/tags
- Exit code 0, no errors

## Concepts
- SQLite inspection
- basic-memory knowledge graph
- relation vs entity counts
- tag-neighbor relations
- wikilink parsing artifacts
- 数据库关系计数

## Files
- `/Users/davec/.basic-memory/memory.db`

_Importance: 5 · Confidence: 1_
