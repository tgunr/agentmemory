---
type: CommandRun
title: Searched Hermes LevelDB for workspace paths
description: Looked for /Volumes/davec and workspace JSON blobs in Local Storage leveldb files
resource: agentmemory://observation/obs_mtf5ionm_1e9eecf2452a
tags: ["LevelDB", "Hermes app local storage", "workspace path recovery", "commandrun"]
timestamp: 2026-08-30T01:49:20.334754+00:00
source: agentmemory
session_id: 20260829_204054_cf307e
importance: 5
confidence: 1
---
# Summary

Investigated Hermes app's LevelDB local storage to locate workspace path references, specifically /Volumes/davec and workspace JSON blobs containing name/path fields. The searches returned no relevant matches, only an unrelated path fragment, and the Python leveldb reader could not be used because the leveldb module is unavailable.

## Facts
- Command ran in ~/Library/Application Support/Hermes
- Searched *.ldb and *.log files under Local Storage/leveldb/ using strings and grep
- No matches found for /Volumes/davec
- Partial blob found: T\",\"args\":{\"path\":\"/tmpR
- Python leveldb module is not installed (No module named 'leveldb')

## Concepts
- LevelDB
- Hermes app local storage
- workspace path recovery

## Files
- `~/Library/Application Support/Hermes/Local Storage/leveldb/`

_Importance: 5 · Confidence: 1_
