---
type: Search
title: Search for lastSessionId in Hermes LevelDB storage
description: Investigating session data in local storage leveldb files
resource: agentmemory://observation/obs_mtye5mxr_6d3f96d61899
tags: ["LevelDB", "Hermes local storage", "lastSessionId", "grep", "search"]
timestamp: 2026-09-12T12:58:45.468553+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 2
confidence: 1
---
# Summary

Ran grep commands against Hermes Local Storage leveldb files to locate "lastSessionId" entries. No occurrences were found in any of the existing .log or .ldb files, and the specifically referenced 018866.ldb file does not exist, suggesting session data may be stored elsewhere or not persisted.

## Facts
- Searched for string "lastSessionId" in ~/Library/Application Support/Hermes/"Local Storage"/leveldb
- Checked files: 018907.log, 012640.ldb, 012641.ldb, 018902.ldb, 018904.ldb, 018906.ldb, 018908.ldb
- All files returned count of 0 for "lastSessionId"
- File 018866.ldb does not exist (No such file or directory)
- Exit code was 0 with no error

## Concepts
- LevelDB
- Hermes local storage
- lastSessionId
- grep

## Files
- `~/Library/Application Support/Hermes/Local Storage/leveldb`
- `018907.log`
- `012640.ldb`
- `012641.ldb`
- `018902.ldb`
- `018904.ldb`
- `018906.ldb`
- `018908.ldb`
- `018866.ldb`

_Importance: 2 · Confidence: 1_
