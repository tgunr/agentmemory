---
type: CommandRun
title: Read agentmemory launchd wrapper script
description: cat ~/.agentmemory/launchd-wrapper.sh returned exit code 0
resource: agentmemory://observation/obs_mwur8hbx_24edb2084ee4
tags: ["LaunchAgent wrapper", "iii-engine dev build configuration", "double-worker race condition", "commandrun"]
timestamp: 2026-11-24T13:52:55.485262+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 3
confidence: 1
---
# Summary

The terminal command cat ~/.agentmemory/launchd-wrapper.sh successfully retrieved the LaunchAgent wrapper script used to run the agentmemory dev build. The script configures environment variables, sets paths for the iii binary and config file, and executes iii-engine in the foreground. It specifically avoids a double-worker race condition by relying on the iii-exec worker to spawn node dist/index.mjs rather than running dist/cli.mjs directly alongside the engine-spawned worker.

## Facts
- Script is a LaunchAgent wrapper for agentmemory dev build running iii-engine directly with dev-repo config
- Exports AGENTMEMORY_DATA_DIR=/Users/davec/data/agentmemory, AGENTMEMORY_DROP_STALE_INDEX=true, REDIS_URL=redis://localhost:6379
- III_BIN=/Users/davec/.local/bin/iii, III_CONFIG=/Users/davec/MCP_Local/agentmemory/iii-config.yaml
- Avoids double-worker race by having iii-exec worker spawn node dist/index.mjs instead of running dist/cli.mjs alongside engine-spawned worker
- Engine runs in foreground so launchd can restart it on failure

## Concepts
- LaunchAgent wrapper
- iii-engine dev build configuration
- double-worker race condition

## Files
- `~/.agentmemory/launchd-wrapper.sh`

_Importance: 3 · Confidence: 1_
