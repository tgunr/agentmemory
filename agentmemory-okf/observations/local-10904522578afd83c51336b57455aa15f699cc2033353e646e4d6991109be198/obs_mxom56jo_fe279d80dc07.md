---
type: FileRead
title: Review mirror-okf.sh script
description: Analysis of AgentMemory export and mirroring process
resource: agentmemory://observation/obs_mxom56jo_fe279d80dc07
tags: ["API pagination", "Cron job automation", "ZFS dataset optimization", "Bash error handling", "AgentMemory export API", "fileread"]
timestamp: 2026-12-15T11:23:28.740086+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 5
confidence: 1
---
# Summary

The user provided the content of `mirror-okf.sh`, a bash script that manages the nightly mirroring of the AgentMemory corpus. It includes specific logic for handling API pagination, secret loading, and remote execution on a PVE host to optimize I/O performance.

## Facts
- Script `mirror-okf.sh` mirrors local AgentMemory service into an OKF bundle on `pve.local` via SMB.
- Uses `GET /agentmemory/export` (v0.9.33+) with pagination to avoid 413 (Payload Too Large) errors.
- Secret is loaded from `~/.agentmemory/.env` using `tail -1` to avoid placeholder conflicts.
- Data is streamed to `pve.local` to leverage local ZFS performance (0.2 ms/file vs 162-438 ms/file over SMB).
- Uses a Python subprocess for robust, paginated JSON merging and error handling.

## Concepts
- API pagination
- Cron job automation
- ZFS dataset optimization
- Bash error handling
- AgentMemory export API

## Files
- `mirror-okf.sh`
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
