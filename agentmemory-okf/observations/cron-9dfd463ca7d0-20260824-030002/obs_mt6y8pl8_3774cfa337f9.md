---
type: FileRead
title: Read mirror-okf.sh nightly mirror script
description: mcp__desktop_commander__read_file read 142-line bash script
resource: agentmemory://observation/obs_mt6y8pl8_3774cfa337f9
tags: ["bash scripting", "AgentMemory export pagination", "OKF bundle mirroring", "Hermes cron", "iii state channel invocation timeout", "fileread"]
timestamp: 2026-08-24T08:03:28.264940+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20260824_030002
importance: 5
confidence: 1
---
# Summary

Read the mirror-okf.sh script, a 142-line bash pipeline that runs nightly via Hermes cron to mirror the local AgentMemory service into the OKF bundle submodule. It paginates the /agentmemory/export endpoint in 500-session chunks to avoid iii invocation timeouts, merges the output, transforms it with okf-bridge.py, then commits and pushes to the submodule. The script defines explicit failure and success contracts printed to stdout for cron delivery.

## Facts
- Script path: /Volumes/AI/agentmemory-hooks/mirror-okf.sh, total 142 lines
- Mirrors local AgentMemory service into OKF bundle submodule nightly via Hermes cron
- Reads AGENTMEMORY_SECRET from ~/.agentmemory/.env; fails with AUTH_FAILED if missing
- Exports corpus via POST http://127.0.0.1:3111/agentmemory/export with ?maxSessions=N&offset=M pagination, chunk size 500
- Uses MAX_EXPORT_TRIES=3 and EXPORT_TIMEOUT=90 to avoid iii invocation timeout on large stores
- Transforms exported data with /Volumes/AI/agentmemory-hooks/okf-bridge.py
- Commits and pushes into submodule (origin is local bare repo) at /Volumes/AI/agentmemory/agentmemory-okf
- Failure contracts: AUTH_FAILED / EXPORT_FAILED / BRIDGE_FAILED; success: COMMITTED_AND_PUSHED / COMMITTED_LOCAL_ONLY / NO_CHANGES, optionally PARENT_POINTER_BUMPED

## Concepts
- bash scripting
- AgentMemory export pagination
- OKF bundle mirroring
- Hermes cron
- iii state channel invocation timeout

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 5 · Confidence: 1_
