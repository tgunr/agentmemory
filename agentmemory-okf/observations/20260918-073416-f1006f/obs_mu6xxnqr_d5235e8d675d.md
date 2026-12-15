---
type: FileRead
title: Read mirror-okf.sh script
description: Analysis of AgentMemory to OKF bundle mirroring process
resource: agentmemory://observation/obs_mu6xxnqr_d5235e8d675d
tags: ["nightly cron job", "pagination", "git submodule", "state channel timeout", "bash scripting", "fileread"]
timestamp: 2026-09-18T12:34:34.991933+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

The script `mirror-okf.sh` automates the synchronization of AgentMemory data into an OKF submodule. It implements a robust pagination and retry mechanism to handle large datasets that would otherwise trigger invocation timeouts.

## Facts
- Script mirrors AgentMemory service into the OKF bundle submodule nightly via Hermes cron.
- Uses a paginated export approach via `POST /agentmemory/export` to avoid iii state channel timeouts.
- Pagination uses `maxSessions` and `offset` parameters; chunk size is set to 500 sessions.
- Requires `AGENTMEMORY_SECRET` from `~/.agentmemory/.env` for Bearer authentication.
- The export process involves a Python helper that fetches local temp files returned by the endpoint and merges them.
- Post-export, data is transformed using `okf-bridge.py` and committed to a local bare repo submodule.

## Concepts
- nightly cron job
- pagination
- git submodule
- state channel timeout
- bash scripting

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`
- `/Volumes/AI/agentmemory-hooks/okf-bridge.py`
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
