---
type: CommandRun
title: Memory write batch rejected: capacity exceeded
description: Tool: memory, target: memory, status: error
resource: agentmemory://observation/obs_mxfwd1nf_7dfce6d12a80
tags: ["memory write batch", "memory capacity limit", "agentmemory log rotation", "himalaya CLI envelope list", "commandrun"]
timestamp: 2026-12-09T08:59:36.219739+00:00
source: agentmemory
session_id: local-5fabe598064f345bb2a50d7d857221018b82d27b6f551c2c48b52fccd3e5a1b8
importance: 5
confidence: 1
---
# Summary

A memory write batch failed because the memory store was nearly full (4,075/4,096 chars). The three proposed operations would have exceeded the limit by 72 chars, and since batches are all-or-nothing, none were applied. The user must remove or shorten additional stale entries to free space before retrying.

## Facts
- Memory usage was 4,075/4,096 chars before the batch
- Three operations (1 remove, 1 patch, 1 add) would have raised usage to 4,168 chars, exceeding the 4,096 char limit by 72 chars
- Batch is all-or-nothing; no operations were applied
- Operations targeted: remove stale agentmemory log entry, patch himalaya CLI date filter docs, add agentmemory log rotation info
- agentmemory: iii-config.yaml lacks logging.level, causing info-level spam (~8MB/h)
- Rotation setup: ~/.agentmemory/rotate-agentmemory-logs.sh + LaunchAgent com.davec.agentmemory-logrotate (15min, >50MB, 7 gz kept in ~/.agentmemory/logs)
- Task ID: local-5fabe598064f345bb2a50d7d857221018b82d27b6f551c2c48b52fccd3e5a1b8

## Concepts
- memory write batch
- memory capacity limit
- agentmemory log rotation
- himalaya CLI envelope list

## Files
- `iii-config.yaml`
- `~/.agentmemory/rotate-agentmemory-logs.sh`
- `~/.agentmemory/logs`

_Importance: 5 · Confidence: 1_
