---
type: FileRead
title: agentmemory-standalone.sh service startup script
description: Read /Volumes/AI/agentmemory-hooks/agentmemory-standalone.sh (77 lines)
resource: agentmemory://observation/obs_mt5l1qe1_026b2b11d6da
tags: ["shell script", "service orchestration", "iii-engine", "agentmemory service", "PID file management", "port health check", "fileread"]
timestamp: 2026-08-23T09:06:21.524361+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 4
confidence: 1
---
# Summary

Read the standalone shell script that orchestrates starting iii-engine and the agentmemory service together. It handles PID file checks, sequential startup, port-based readiness polling, and logs, because the npm package lacks a src/ directory for the iii-exec file watcher.

## Facts
- Path: /Volumes/AI/agentmemory-hooks/agentmemory-standalone.sh, 77 lines, 2766 bytes
- Script starts iii-engine and agentmemory service as a pair; iii-exec file watcher fails without src/ dir in npm package, so agentmemory service is started manually after iii-engine
- AGENTMEMORY_DIR=/opt/homebrew/lib/node_modules/@agentmemory/agentmemory; III_BIN=/Users/davec/.local/bin/iii; III_CONFIG=$AGENTMEMORY_DIR/dist/iii-config.yaml
- PID files stored in $HOME/.agentmemory: iii-engine.pid and agentmemory-service.pid
- iii-engine started via $III_BIN --config $III_CONFIG, readiness checked on port 49134 via lsof; agentmemory service via node dist/index.mjs, health checked at http://localhost:3111/agentmemory/health
- Script exposes REST API on port 3111, Stream API on 3112, Viewer on 3113; waits up to 30 seconds per service before erroring/warning

## Concepts
- shell script
- service orchestration
- iii-engine
- agentmemory service
- PID file management
- port health check

## Files
- `/Volumes/AI/agentmemory-hooks/agentmemory-standalone.sh`

_Importance: 4 · Confidence: 1_
