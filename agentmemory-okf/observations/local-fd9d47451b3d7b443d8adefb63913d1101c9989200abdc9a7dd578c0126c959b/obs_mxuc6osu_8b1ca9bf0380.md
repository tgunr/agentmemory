---
type: CommandRun
title: Read agentmemory-wrapper.sh session management logic
description: sed lines 30-80 of wrapper script on user device
resource: agentmemory://observation/obs_mxuc6osu_8b1ca9bf0380
tags: ["shell script session management", "agentmemory wrapper", "iii-engine process management", "Redis persistent state", "commandrun"]
timestamp: 2026-12-19T11:31:19.950502+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

Read lines 30-80 of agentmemory-wrapper.sh, revealing session reuse logic based on PID matching and TTL, fallback to session-start.sh for new sessions, and iii-engine process management on port 3111. This establishes how the wrapper maintains session identity and ensures the iii-engine background service is running.

## Facts
- Command: sed -n '30,80p' /Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh
- Exit code 0, no error, duration 50ms
- Script exports AGENTMEMORY_SECRET from ~/.agentmemory/.env
- REDIS_URL defaults to redis://localhost:6379 for persistent state
- reuse_session() validates SESSION_FILE by matching stored PID to $PPID and checking SESSION_TTL expiry
- SESSION_FILE stores PPID, Unix timestamp, and SESSION_ID on separate lines
- New sessions created via session-start.sh with $PWD as argument
- AGENTMEMORY_SESSION_ID exported after session resolution
- iii-engine managed on TCP port 3111; PID tracked in $III_PIDFILE
- iii-engine started in background from $AGENTMEMORY_DIR with $III_CONFIG

## Concepts
- shell script session management
- agentmemory wrapper
- iii-engine process management
- Redis persistent state

## Files
- `/Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh`

_Importance: 4 · Confidence: 1_
