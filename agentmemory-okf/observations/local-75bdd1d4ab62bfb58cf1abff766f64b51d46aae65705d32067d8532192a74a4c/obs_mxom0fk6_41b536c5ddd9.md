---
type: CommandRun
title: Run diagnostic script for dataless and mismatched files
description: Analyzing Git index vs. filesystem stat consistency in OpenWarp
resource: agentmemory://observation/obs_mxom0fk6_41b536c5ddd9
tags: ["git index stat cache", "sparse files", "filesystem metadata mismatch", "lstat", "git ls-files --debug", "commandrun"]
timestamp: 2026-12-15T11:19:47.142691+00:00
source: agentmemory
session_id: local-75bdd1d4ab62bfb58cf1abff766f64b51d46aae65705d32067d8532192a74a4c
importance: 6
confidence: 1
---
# Summary

A Python diagnostic script was executed to quantify files in the OpenWarp repository that have zero blocks despite non-zero size, or whose filesystem stats mismatch the Git index. This is critical for understanding why Git might be performing unexpected re-hashes or handling files incorrectly.

## Facts
- Script uses `git ls-files --stage --debug` to compare Git index metadata with `os.lstat` results.
- Identifies "dataless" files (st_size > 0 but st_blocks == 0) which may indicate filesystem corruption or sparse file issues.
- Identifies "stat-mismatches" (size, inode, mtime, or ctime differences) that force Git to re-hash files.
- Targets the OpenWarp repository at /Users/davec/Desktop/OpenWarp.

## Concepts
- git index stat cache
- sparse files
- filesystem metadata mismatch
- lstat
- git ls-files --debug

## Files
- `/Users/davec/Desktop/OpenWarp`

_Importance: 6 · Confidence: 1_
