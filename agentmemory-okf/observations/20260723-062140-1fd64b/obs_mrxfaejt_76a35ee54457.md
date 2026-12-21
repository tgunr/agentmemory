---
type: CommandRun
title: Listed state_store.db directory contents
description: Explored agent memory storage layout
resource: agentmemory://observation/obs_mrxfaejt_76a35ee54457
tags: ["agent memory state store", "SQLite + binary hybrid storage", "BM25 index", "グラフノードとエッジストレージ", "commandrun"]
timestamp: 2026-07-23T11:23:16.646047+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 4
confidence: 1
---
# Summary

Listed the contents of the agent memory state store directory, revealing a hybrid storage architecture combining a SQLite database (kv.sqlite) with numerous binary files for different memory categories including access logs, actions, audits, graph nodes/edges, and BM25 full-text search indexes. This reveals the underlying storage layout of the agentmemory system.

## Facts
- Directory path: /Users/davec/data/agentmemory/data/state_store.db/
- Contains kv.sqlite SQLite database file
- Multiple .bin files with mem%3A (URL-encoded "mem:") prefix for access, actions, audit, health
- Graph storage files present: edge-key, edges, name-index, node-degree, nodes, snapshot
- BM25 full-text search index files present with sharded .bin segments
- Command exited with code 0, output truncated at 20 entries by head

## Concepts
- agent memory state store
- SQLite + binary hybrid storage
- BM25 index
- グラフノードとエッジストレージ

## Files
- `/Users/davec/data/agentmemory/data/state_store.db/`

_Importance: 4 · Confidence: 1_
