---
type: CommandRun
title: Failed write_file via skill_manage for graph_extract.py
description: skill_manage write_file action rejected due to parameter name mismatch
resource: agentmemory://observation/obs_mtg2l7wi_181e7b8c6190
tags: ["skill_manage write_file parameter mismatch", "SQLite knowledge graph extraction", "basic-memory", "Python JSON serialization utility", "commandrun"]
timestamp: 2026-08-30T17:15:05.920170+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 4
confidence: 1
---
# Summary

An attempt to write the graph_extract.py utility script through skill_manage failed because the parameter was named "content" instead of the expected "file_content". The script would read-only extract nodes, edges, and observations from basic-memory's SQLite index into JSON, with an optional derived shared-tag co-occurrence graph layer. No file was created or modified.

## Facts
- skill_manage action "write_file" attempted to create scripts/graph_extract.py for the "basic-memory" skill
- Input used key "content" but the tool requires "file_content", causing the write to fail
- Returned error: "file_content is required for 'write_file'." with success: false
- The intended script is a read-only Python utility that extracts basic-memory's SQLite knowledge graph (nodes, edges, observations) and serializes it to JSON
- Default database path: /Users/davec/.basic-memory/memory.db
- Script supports --out FILE to write JSON to disk and --derived to emit a shared-tag co-occurrence layer for visualization

## Concepts
- skill_manage write_file parameter mismatch
- SQLite knowledge graph extraction
- basic-memory
- Python JSON serialization utility

## Files
- `scripts/graph_extract.py`

_Importance: 4 · Confidence: 1_
