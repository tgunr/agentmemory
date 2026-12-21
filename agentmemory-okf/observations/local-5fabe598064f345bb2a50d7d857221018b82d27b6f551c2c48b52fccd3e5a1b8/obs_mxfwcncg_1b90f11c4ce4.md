---
type: Error
title: Memory patch failed: agentmemory log growth note exceeded 4,096-char limit
description: Attempted to replace a stale memory entry about checking agentmemory log size with new log-rotation details; batch rejected as all-or-nothing.
resource: agentmemory://observation/obs_mxfwcncg_1b90f11c4ce4
tags: ["memory buffer limit / all-or-nothing batch operation", "agentmemory log growth", "logrotate via LaunchAgent", "iii-config.yaml logging level", "error"]
timestamp: 2026-12-09T08:59:17.680346+00:00
source: agentmemory
session_id: local-5fabe598064f345bb2a50d7d857221018b82d27b6f551c2c48b52fccd3e5a1b8
importance: 2
confidence: 1
---
# Summary

A memory patch tried to update a stale entry about checking agentmemory log size with detailed log-rotation and log-level advice. The operation failed because the memory buffer was nearly full (4,075/4,096 chars) and the patch would exceed the cap by 270+ chars. The agent must free space via removes or shorten other patches in the same batch before retrying.

## Facts
- Memory was at 4,075/4,096 chars; the patch would push it to 4,366/4,096, requiring at least 270 more chars freed.
- No operations were applied because the batch is all-or-nothing.
- New content documented: iii-config.yaml lacks a logging.level key, so engine logs at info (~8MB/hour, causing mem:health trigger spam).
- Logrotate script is ~/.agentmemory/rotate-agentmemory-logs.sh, run by LaunchAgent com.davec.agentmemory-logrotate with StartInterval 900s, rotating >50MB and keeping 7 gz files in ~/.agentmemory/logs.
- Suggested fix: add `logging: {level: warn}` key to iii-config.yaml to cut growth at source.

## Concepts
- memory buffer limit / all-or-nothing batch operation
- agentmemory log growth
- logrotate via LaunchAgent
- iii-config.yaml logging level

## Files
- `iii-config.yaml`
- `~/.agentmemory/rotate-agentmemory-logs.sh`
- `~/.agentmemory/logs`

_Importance: 2 · Confidence: 1_
