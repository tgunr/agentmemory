---
type: Error
title: Memory patch failed: log rotation update too long
description: agentmemory log rotation update rejected by memory limit
resource: agentmemory://observation/obs_mxfwcsxc_00a651c1b098
tags: ["agentmemory logging", "log rotation", "LaunchAgent", "memory patch batch limit", "iii-config.yaml", "error"]
timestamp: 2026-12-09T08:59:24.912344+00:00
source: agentmemory
session_id: local-5fabe598064f345bb2a50d7d857221018b82d27b6f551c2c48b52fccd3e5a1b8
importance: 2
confidence: 1
---
# Summary

A memory patch failed because the single update would exceed the 4,096-char memory limit. The agent must remove or shorten other stale entries in the same batch before retrying; no changes were made.

## Facts
- A memory tool patch to target memory failed because one operation would put memory at 4,219/4,096 chars; current usage was 4,075/4,096.
- The patch needed at least 123 more chars freed, and no operations were applied because the batch is all-or-nothing.
- The attempted patch replaced the old text "Check agentmemory log size tomorrow to verify growth rate with warn level and logrotate." with a note about agentmemory logging and rotation.
- New content states iii-config.yaml has no logging.level, so info level logs spam at about 8MB/h.
- Rotation uses ~/.agentmemory/rotate-agentmemory-logs.sh plus LaunchAgent com.davec.agentmemory-logrotate, running every 15min when over 50MB and keeping 7 gz files in ~/.agentmemory/logs.

## Concepts
- agentmemory logging
- log rotation
- LaunchAgent
- memory patch batch limit
- iii-config.yaml

## Files
- `~/.agentmemory/rotate-agentmemory-logs.sh`

_Importance: 2 · Confidence: 1_
