---
type: CommandRun
title: Memory graph link index audit across 61 markdown files
description: Python script scanned basic-memory vault, checked SQLite index, and git status
resource: agentmemory://observation/obs_mtg2udwx_976e9cc66ef5
tags: ["bm-graph-links sentinel", "markdown graph links", "SQLite memory index", "git status porcelain", "commandrun"]
timestamp: 2026-08-30T17:22:13.612559+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

A Python audit script walked the basic-memory vault to verify graph-link sentinel blocks, counted 860 [[ links across 61 valid files, queried the SQLite memory index showing only 8 relations, and used git porcelain to identify 5 modified sentinel files. This matters because the index appears sparse (8 relations) relative to the link volume (860), suggesting the relation table may be out of sync with the markdown graph.

## Facts
- 61 markdown files under /Users/davec/.startup/basic-memory contain the bm-graph-links:start sentinel (skipping .obsidian directories)
- 0 malformed sentinel files; all have bm-graph-links:end and at least one [[ link
- 860 total [[ links across the 61 sentinel files
- SQLite index /Users/davec/.basic-memory/memory.db relation table contains 8 rows
- 5 of the 61 sentinel files are modified in git versus HEAD
- Modified sentinel files include basic-memory/config/keys/API Keys and Tokens Index.md, basic-memory/prompts/AI System Prompts/Cursor/Agent Prompt.md, basic-memory/buildbotics/link_subroutines.sh - Buildbotics Subroutine Linking Script.md, basic-memory/reference/Project Memory Retrieval Protocol.md, basic-memory/reference/Project Memory Taxonomy Schema.md

## Concepts
- bm-graph-links sentinel
- markdown graph links
- SQLite memory index
- git status porcelain

## Files
- `/Users/davec/.startup/basic-memory`
- `/Users/davec/.basic-memory/memory.db`

_Importance: 5 · Confidence: 1_
