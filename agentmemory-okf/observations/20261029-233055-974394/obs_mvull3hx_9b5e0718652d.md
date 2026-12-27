---
type: CommandRun
title: Queried hermes state.db for recent session messages
description: Python script inspected 4 sessions in ~/.hermes/state.db via sqlite3
resource: agentmemory://observation/obs_mvull3hx_9b5e0718652d
tags: ["SQLite database query", "hermes state database", "launchd service management", "electron-builder codesign", "skills.external_dirs configuration", "commandrun"]
timestamp: 2026-10-30T06:35:04.047563+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 5
confidence: 1
---
# Summary

An execute_code tool ran a Python snippet using hermes_tools.terminal to query ~/.hermes/state.db via sqlite3 for the last 6 messages in four recent sessions. The output revealed a running stack shutdown, an electron-builder codesign failure on pty.node, and a worker skills config fix adding an external skills directory. This matters because it captures recent operational incidents and configuration changes across the hermes system.

## Facts
- Queried message IDs, roles, and truncated content for sessions 20261029_233055_974394, 20261030_004614_797bda, 20261029_231630_f90a63, 20261030_001120_f8c5f7
- Session 20261030_004614_797bda armed a full stack stop via /tmp/stop-hermes-stack.sh launched as launchd one-shot tmp.hermes.stopstack PID 1391
- Session 20261029_231630_f90a63 recorded npm run pack failure (proc_b2d3d4810207) caused by electron-builder auto-discovering Developer ID and failing at codesign --timestamp on pty.node
- Session 20261030_001120_f8c5f7 fixed worker by appending skills.external_dirs block to ~/.hermes/profiles/worker/config.yaml pointing at /Users/davec/sources/hermes-knowledge/skills
- Gateway logs showed shutdown drain capped to 50s against 60s launchd exit timeout and bootstrap I/O error exit code 75

## Concepts
- SQLite database query
- hermes state database
- launchd service management
- electron-builder codesign
- skills.external_dirs configuration

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/worker/config.yaml`
- `/tmp/stop-hermes-stack.sh`
- `/Users/davec/sources/hermes-knowledge/skills`

_Importance: 5 · Confidence: 1_
