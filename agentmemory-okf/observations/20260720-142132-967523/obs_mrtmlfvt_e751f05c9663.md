---
type: CommandRun
title: Memory replace failed due to char limit
description: agentmemory dev config update rejected, memory at 2,047/2,200 chars
resource: agentmemory://observation/obs_mrtmlfvt_e751f05c9663
tags: ["agentmemory development configuration", "launchd service management", "memory compression and char limits", "commandrun"]
timestamp: 2026-07-20T19:36:44.197932+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 5
confidence: 1
---
# Summary

A memory write operation attempted to update agentmemory development configuration (launchd path fix, viewer/API server details) but was rejected because memory would exceed the 2,200 char limit at 2,336 chars. The old entry described a stale Linux-user checkout at /Volumes/davec/agentmemory; the new entry reflects the current /Volumes/AI/agentmemory setup with live-reload viewer and build-required API server.

## Facts
- Memory replace operation failed: would exceed limit at 2,336/2,200 chars
- Dev repo: /Volumes/AI/agentmemory (macOS)
- launchd service com.github.agentmemory now points at /Volumes/AI/agentmemory via ~/.agentmemory/launchd-wrapper.sh
- Restart: launchctl kickstart -k gui/501/com.github.agentmemory
- Viewer HTML served from src/viewer/index.html (live on reload, no rebuild)
- API server runs dist/index.mjs (.ts changes need npm run build + restart)
- AGENTMEMORY_AUTO_COMPRESS=true in ~/.agentmemory/.env
- Memory usage before failed op: 2,047/2,200 chars

## Concepts
- agentmemory development configuration
- launchd service management
- memory compression and char limits

## Files
- `/Volumes/AI/agentmemory`
- `~/.agentmemory/launchd-wrapper.sh`
- `~/.agentmemory/.env`
- `~/Library/LaunchAgents/com.github.agentmemory.plist`

_Importance: 5 · Confidence: 1_
