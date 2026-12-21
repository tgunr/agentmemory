---
type: CommandRun
title: Inspected Hermes LevelDB transcript-tail entries
description: Searched LevelDB log/ldb files in Hermes Local Storage for transcript-tail keys
resource: agentmemory://observation/obs_mtye1gut_9ef0b866b158
tags: ["LevelDB", "Hermes transcript storage", "transcript-tail index", "local storage inspection", "commandrun"]
timestamp: 2026-09-12T12:55:30.934315+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

A terminal command searched Hermes AI assistant's LevelDB storage for transcript-tail index keys. The results revealed both v1 and v2 transcript-tail entries with timestamped IDs, indicating Hermes stores local conversation transcript metadata in LevelDB format. This is a read-only inspection of local application data.

## Facts
- Command searched *.log and *.ldb files in ~/Library/Application Support/Hermes/"Local Storage"/leveldb
- Found transcript-tail.v1 entries in 012640.ldb: 20260801_112615_6d1743, 20260807_100052_c6f77d
- Found transcript-tail.v1 entries in 012641.ldb: 20260823_090415_f48199, 20260823_110530_388512, 20260823_112012_20f511
- Found transcript-tail.v2 entries in 018857.ldb: ["local","default","20260831_233730_47a379"], ["local","default","20260903_123909_56a9a2"]
- File 018855.log is 185788 bytes, owned by davec:staff, dated Sep 12 07:55
- Command exit code was 0 with no errors

## Concepts
- LevelDB
- Hermes transcript storage
- transcript-tail index
- local storage inspection

## Files
- `~/Library/Application Support/Hermes/"Local Storage"/leveldb/018855.log`
- `~/Library/Application Support/Hermes/"Local Storage"/leveldb/012640.ldb`
- `~/Library/Application Support/Hermes/"Local Storage"/leveldb/012641.ldb`
- `~/Library/Application Support/Hermes/"Local Storage"/leveldb/018857.ldb`

_Importance: 5 · Confidence: 1_
