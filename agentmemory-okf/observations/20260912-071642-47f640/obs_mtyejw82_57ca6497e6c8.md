---
type: CommandRun
title: LevelDB magic scan found no matches in snapshot files
description: Python script scanning /tmp/hermes-ls-snapshot/*.ldb for table footer magic
resource: agentmemory://observation/obs_mtyejw82_57ca6497e6c8
tags: ["LevelDB", "SSTable", "LevelDB フッター", "ファイル魔法番号", "commandrun"]
timestamp: 2026-09-12T13:09:50.679311+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

An exploratory Python script attempted to locate LevelDB SSTable footer magic bytes in snapshot .ldb files to begin parsing block structure. None of the five files contained the expected magic, suggesting they may not be standard LevelDB tables, are encrypted/obfuscated, or the magic is located elsewhere.

## Facts
- Searched 5 LevelDB files: 012640.ldb, 012641.ldb, 018929.ldb, 018931.ldb, 018933.ldb
- Magic bytes searched: 577fb88b245247db (little-endian encoding of 0xdb4775248b80fb57)
- All files returned "no magic" — no LevelDB footer magic found at end of any file
- Script executed in 20.57 seconds on a remote/reused kernel, output 130 bytes

## Concepts
- LevelDB
- SSTable
- LevelDB フッター
- ファイル魔法番号

## Files
- `/tmp/hermes-ls-snapshot/012640.ldb`
- `/tmp/hermes-ls-snapshot/012641.ldb`
- `/tmp/hermes-ls-snapshot/018929.ldb`
- `/tmp/hermes-ls-snapshot/018931.ldb`
- `/tmp/hermes-ls-snapshot/018933.ldb`

_Importance: 3 · Confidence: 1_
