---
type: FileRead
title: Read mirror-okf.sh backup/sync script
description: /Volumes/AI/agentmemory-hooks/mirror-okf.sh
resource: agentmemory://observation/obs_mu6ydvpe_09554beb2240
tags: ["AgentMemory to OKF mirroring", "paginated API export with retries", "cron-driven backup script", "git submodule push workflow", "fileread"]
timestamp: 2026-09-18T12:47:11.808212+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

Read the mirror-okf.sh shell script which orchestrates nightly synchronization of the AgentMemory service into an OKF bundle submodule. It handles authenticated paginated exports against a local iii endpoint, merges chunks, transforms via a Python bridge, and commits/pushes results with a well-defined success/failure output contract for cron delivery.

## Facts
- Script mirrors local AgentMemory service into OKF bundle submodule nightly via Hermes cron
- Reads AGENTMEMORY_SECRET from ~/.agentmemory/.env; exits with AUTH_FAILED if missing
- Exports corpus via POST http://127.0.0.1:3111/agentmemory/export in paginated chunks (CHUNK=500, MAX_EXPORT_TRIES=3, EXPORT_TIMEOUT=90) to avoid iii invocation timeout
- Export worker returns { path } to local temp file; global scopes taken from final chunk
- Transforms output with /Volumes/AI/agentmemory-hooks/okf-bridge.py into /Volumes/AI/agentmemory/agentmemory-okf
- Commits and pushes into submodule whose origin is a local bare repo
- Failure contract prints AUTH_FAILED / EXPORT_FAILED / BRIDGE_FAILED and exits 1
- Success contract prints COMMITTED_AND_PUSHED / COMMITTED_LOCAL_ONLY / NO_CHANGES, optionally PARENT_POINTER_BUMPED

## Concepts
- AgentMemory to OKF mirroring
- paginated API export with retries
- cron-driven backup script
- git submodule push workflow

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`
- `/Volumes/AI/agentmemory-hooks/okf-bridge.py`
- `/Volumes/AI/agentmemory/agentmemory-okf`
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
