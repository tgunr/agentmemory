---
type: CommandRun
title: Hermes processes hold deleted files open on pve.local
description: Remote lsof +L1 grep for state.db/hermes shows unlinked files still referenced
resource: agentmemory://observation/obs_mu1islwl_e6185294807b
tags: ["lsof deleted open files", "Hermes agent", "disk space leak from unlinked inodes", "Hermes アジェント", "commandrun"]
timestamp: 2026-09-14T17:31:54.197948+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.local listed deleted-but-open files matching "state.db" or "hermes". The Hermes desktop agent has multiple processes holding many unlinked files open under linux-unpacked.previous/, suggesting an update left old files deleted on disk while still referenced, potentially leaking disk space until processes restart.

## Facts
- Command: ssh pve.local 'sudo lsof +L1 2>/dev/null | grep -iE "state\.db|hermes" | head -50'
- Output truncated but shows Hermes PIDs 2280513, 2280519, 2280520 with many deleted REG files
- Files path: /home/davec/.hermes/hermes-agent/apps/desktop/release/linux-unpacked.previous/
- Deleted files include Hermes binary, icudtl.dat, v8_context_snapshot.bin, app.asar, .pak files, locales, resources.pak, and /dev/shm Chromium files
- File entries marked (deleted) indicate unlinked inodes still held open, consuming disk space

## Concepts
- lsof deleted open files
- Hermes agent
- disk space leak from unlinked inodes
- Hermes アジェント

## Files
- `/home/davec/.hermes/hermes-agent/apps/desktop/release/linux-unpacked.previous/`

_Importance: 5 · Confidence: 1_
