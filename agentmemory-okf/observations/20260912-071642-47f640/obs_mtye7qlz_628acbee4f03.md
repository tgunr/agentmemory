---
type: CommandRun
title: Listed Hermes LevelDB snapshot directory
description: Ran ls -la on /tmp/hermes-ls-snapshot to inspect database files
resource: agentmemory://observation/obs_mtye7qlz_628acbee4f03
tags: ["LevelDB", "Hermes database", "MANIFEST file", "commandrun"]
timestamp: 2026-09-12T13:00:23.539864+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

A terminal command listed the contents of /tmp/hermes-ls-snapshot, revealing a Hermes/LevelDB database snapshot with multiple .ldb log/data files, a .log file, a CURRENT pointer, and a MANIFEST file. This indicates a persisted key-value store snapshot was captured for inspection or migration purposes.

## Facts
- Directory /tmp/hermes-ls-snapshot contains LevelDB-style files: .ldb, .log, CURRENT, MANIFEST-000001
- Files dated Aug 27 and Sep 12 2026, owned by davec:staff
- Largest file: 012640.ldb at 2,204,411 bytes; MANIFEST-000001 at 1,331,872 bytes
- CURRENT file is 16 bytes, typical LevelDB manifest pointer

## Concepts
- LevelDB
- Hermes database
- MANIFEST file

## Files
- `/tmp/hermes-ls-snapshot`

_Importance: 3 · Confidence: 1_
