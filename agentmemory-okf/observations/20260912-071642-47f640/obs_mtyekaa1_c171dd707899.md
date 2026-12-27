---
type: CommandRun
title: LevelDB magic number search confirms little-endian byte swap
description: Searched /tmp/hermes-ls-snapshot/*.ldb for LevelDB magic bytes
resource: agentmemory://observation/obs_mtyekaa1_c171dd707899
tags: ["LevelDB", "SSTable", "magic number", "little-endian byte order", "commandrun"]
timestamp: 2026-09-12T13:10:08.902095+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

Python code scanned LevelDB SSTable files in /tmp/hermes-ls-snapshot/ for the LevelDB magic number. The little-endian byte-swapped form (57fb808b247547db) appeared in every file near end-of-file, while the big-endian form was absent. This confirms the LevelDB magic is stored byte-swapped on disk, which matters for correctly parsing or carving SSTable files.

## Facts
- Searched 5 .ldb files for LevelDB magic m1=57fb808b247547db (little-endian) and m2=db4775248b80fb57 (big-endian)
- m1 found in all 5 files; m2 not found in any (returns -1)
- Files with m1 matches: 012640.ldb (offset 2204403), 012641.ldb (1487633), 018929.ldb (501467), 018931.ldb (48929), 018933.ldb (48986)
- Confirms LevelDB magic is stored byte-swapped/little-endian on disk
- Code execution took 12.28 seconds on a reused remote kernel

## Concepts
- LevelDB
- SSTable
- magic number
- little-endian byte order

## Files
- `/tmp/hermes-ls-snapshot/012640.ldb`
- `/tmp/hermes-ls-snapshot/012641.ldb`
- `/tmp/hermes-ls-snapshot/018929.ldb`
- `/tmp/hermes-ls-snapshot/018931.ldb`
- `/tmp/hermes-ls-snapshot/018933.ldb`

_Importance: 5 · Confidence: 1_
