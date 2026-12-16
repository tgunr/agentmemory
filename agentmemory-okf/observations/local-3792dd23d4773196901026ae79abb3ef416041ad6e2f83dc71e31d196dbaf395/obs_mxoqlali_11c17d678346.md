---
type: CommandRun
title: Disk usage analysis for OpenWarp project
description: Checking storage consumption in project target directories and system caches
resource: agentmemory://observation/obs_mxoqlali_11c17d678346
tags: ["disk usage", "Rust build artifacts", "cargo target directory", "disk space management", "commandrun"]
timestamp: 2026-12-15T13:27:58.950348+00:00
source: agentmemory
session_id: local-3792dd23d4773196901026ae79abb3ef416041ad6e2f83dc71e31d196dbaf395
importance: 3
confidence: 1
---
# Summary

The user ran a diagnostic command to identify disk space hogs in the OpenWarp workspace and home directory. The results show significant bloat in Rust build artifacts (target folder) and developer caches, which may lead to disk space exhaustion given only 22.8 GB remains.

## Facts
- target/debug/deps is using 57G
- target/debug/incremental is using 32G
- target/debug/build is using 3.2G
- ~/Library/Developer is using 51G
- Total free disk space on /System/Volumes/Data is 22.8 GB

## Concepts
- disk usage
- Rust build artifacts
- cargo target directory
- disk space management

## Files
- `~/Work/OpenWarp/target/debug/deps`
- `~/Work/OpenWarp/target/debug/build`
- `~/Work/OpenWarp/target/debug/incremental`

_Importance: 3 · Confidence: 1_
