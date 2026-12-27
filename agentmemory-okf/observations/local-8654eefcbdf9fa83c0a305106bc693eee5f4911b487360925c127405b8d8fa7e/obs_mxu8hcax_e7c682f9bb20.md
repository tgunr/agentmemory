---
type: CommandRun
title: Inspect agentmemory process env and open store files
description: Diagnosed running agentmemory/node processes and their data directories
resource: agentmemory://observation/obs_mxu8hcax_e7c682f9bb20
tags: ["process inspection via /proc environ and fd listing", "pgrep pattern matching", "agentmemory data/runtime directories", "commandrun"]
timestamp: 2026-12-19T09:47:38.505872+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

A shell diagnostic used pgrep and /proc/PID/environ plus /proc/PID/fd to locate the agentmemory processes and any open state/stream database files. It confirmed both data and runtime directories resolve to /home/davec/data/agentmemory but found no open state_store/stream_store files at that moment.

## Facts
- Found agentmemory process PID 2525505 (iii:e:agentmemory) and node process PID 2525809 (dist/index.mjs).
- AGENTMEMORY_DATA_DIR=/home/davec/data/agentmemory
- AGENTMEMORY_RUNTIME_DIR=/home/davec/data/agentmemory
- No state_store or stream_store file paths were listed as open file descriptors for either process.

## Concepts
- process inspection via /proc environ and fd listing
- pgrep pattern matching
- agentmemory data/runtime directories

## Files
- `/home/davec/data/agentmemory`

_Importance: 4 · Confidence: 1_
