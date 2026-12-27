---
type: CommandRun
title: Inspected Hermes LevelDB for lastSessionId, found no matches
description: Terminal command in ~/Library/Application Support/Hermes/"Local Storage"/leveldb
resource: agentmemory://observation/obs_mtye5spb_b3e62d3b4e5c
tags: ["LevelDB", "Hermes local storage", "session ID lookup", "commandrun"]
timestamp: 2026-09-12T12:58:52.937980+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

The agent ran a terminal command to search Hermes LevelDB storage files for a "lastSession" key. The newest file is 018911.ldb, but grep returned no matches in either the newest file or the specific .ldb files checked, suggesting the session ID is not stored under that key.

## Facts
- Directory: ~/Library/Application Support/Hermes/"Local Storage"/leveldb
- Newest files listed: 018911.ldb, 018909.log, 012641.ldb, 012640.ldb
- Newest file is 018911.ldb
- grep for "lastSession" in 018911.ldb returned no output
- grep for "lastSession" in 018902.ldb, 018904.ldb, 018906.ldb, 018908.ldb returned no output

## Concepts
- LevelDB
- Hermes local storage
- session ID lookup

## Files
- `~/Library/Application Support/Hermes/"Local Storage"/leveldb`

_Importance: 4 · Confidence: 1_
