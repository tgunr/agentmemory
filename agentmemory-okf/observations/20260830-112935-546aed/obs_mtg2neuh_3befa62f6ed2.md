---
type: file_write
title: Wrote graph_extract.py knowledge graph extraction script
description: skill_manage wrote scripts/graph_extract.py to the basic-memory skill
resource: agentmemory://observation/obs_mtg2neuh_3befa62f6ed2
tags: ["SQLite knowledge graph extraction", "graph_extract.py", "JSON export", "基本记忆知识图提取", "file_write"]
timestamp: 2026-08-30T17:16:48.231134+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

A Python graph extraction utility was written to the basic-memory skill. It reads SQLite tables (entity, relation, observation) from memory.db and emits a JSON knowledge graph with nodes, real edges, observations, and optional derived shared-tag edges for visualization.

## Facts
- Tool: skill_manage with action write_file, file_path scripts/graph_extract.py, name basic-memory
- Script extracts nodes, edges, and observations from basic-memory's SQLite memory.db and outputs JSON
- Output path confirmed: /Users/davec/.hermes/skills/knowledge-management/basic-memory/scripts/graph_extract.py
- Script is read-only, never writes to the DB; supports --out FILE and --derived (shared-tag co-occurrence layer)
- Default DB path: /Users/davec/.basic-memory/memory.db
- Query tables: entity, relation, observation

## Concepts
- SQLite knowledge graph extraction
- graph_extract.py
- JSON export
- 基本记忆知识图提取

## Files
- `scripts/graph_extract.py`

_Importance: 5 · Confidence: 1_
