---
type: CommandRun
title: Inspected ~/.agentmemory directory contents and size
description: Terminal command listing files, disk usage, and large files in agent memory dir
resource: agentmemory://observation/obs_mxfvw27c_73601a467ce5
tags: ["file system inspection", "agent memory storage", "directory size analysis", "commandrun"]
timestamp: 2026-12-09T08:46:23.784443+00:00
source: agentmemory
session_id: local-5fabe598064f345bb2a50d7d857221018b82d27b6f551c2c48b52fccd3e5a1b8
importance: 2
confidence: 1
---
# Summary

A terminal command inspected the ~/.agentmemory directory to understand its structure and size. The directory totals 236KB with configuration files, environment files, state data, and subdirectories for backups, data, and images. No files exceed 10MB, and state_store.db is currently empty (0 bytes).

## Facts
- Command: ls -la ~/.agentmemory; du -sh ~/.agentmemory; find ~/.agentmemory -type f -size +10M
- Directory total size: 236K
- Notable files: .env (12KB), .env.bak (12KB), standalone.json (12KB), state_store.db (0 bytes), iii-config.yaml (1.25KB)
- Subdirectories: backups, data, images
- PID files present: iii-engine.pid, worker.pid
- No files larger than 10MB were found
- Command exit code: 0, no errors

## Concepts
- file system inspection
- agent memory storage
- directory size analysis

## Files
- `~/.agentmemory`

_Importance: 2 · Confidence: 1_
