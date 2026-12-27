---
type: CommandRun
title: Inspect Hermes LevelDB local storage directory
description: Listed LevelDB files in Hermes Application Support local storage
resource: agentmemory://observation/obs_mtye6z4g_b8e426482e8e
tags: ["LevelDB", "local storage", "Hermes application", "commandrun"]
timestamp: 2026-09-12T12:59:47.908468+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

Listed LevelDB storage files for the Hermes application to inspect local database state, showing active .ldb tables, log files, and manifest metadata.

## Facts
- Path: ~/Library/Application Support/Hermes/"Local Storage"/leveldb
- Contains .ldb tables (012640, 012641, 018920, 018922, 018924, 018925, 018926), LOG, LOG.old, MANIFEST-000001, CURRENT, LOCK
- 7 .ldb/.log files total
- Largest files: 012640.ldb (2.2MB), 012641.ldb (1.49MB), MANIFEST-000001 (1.33MB)
- Most recent file activity Sep 12 07:59
- Exit code 0

## Concepts
- LevelDB
- local storage
- Hermes application

## Files
- `~/Library/Application Support/Hermes/"Local Storage"/leveldb`

_Importance: 3 · Confidence: 1_
