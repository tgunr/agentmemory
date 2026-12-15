---
type: FileRead
title: Read Hermes Configuration Defaults
description: Examining config_defaults.py for storage and search settings
resource: agentmemory://observation/obs_mt4o4vxt_23a2aa21ba50
tags: ["Full Text Search (FTS)", "CJK indexing", "storage optimization", "CJK-bigram search index", "fileread"]
timestamp: 2026-08-22T17:45:01.359470+00:00
source: agentmemory
session_id: 20260822_124001_f9efd0
importance: 3
confidence: 1
---
# Summary

The user read a segment of the Hermes configuration defaults to understand how storage optimization, FTS (Full Text Search) layouts, and CJK (Chinese, Japanese, Korean) indexing are handled. This provides insight into the system's performance tuning and migration strategies.

## Facts
- write_json_snapshots is False by default
- fts_optimize_notice defaults to "advise", providing warnings for legacy index upgrades to v23 layout
- cjk_fts is True, enabling CJK-bigram search index if libfts5_cjk.so is present
- search_slow_ms is set to 1000ms for logging slow search queries

## Concepts
- Full Text Search (FTS)
- CJK indexing
- storage optimization
- CJK-bigram search index

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`

_Importance: 3 · Confidence: 1_
