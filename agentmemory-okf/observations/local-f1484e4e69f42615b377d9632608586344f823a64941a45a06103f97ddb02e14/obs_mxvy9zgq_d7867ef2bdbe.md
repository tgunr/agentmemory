---
type: CommandRun
title: Agent memory session diagnostic via execute_code
description: Queried agent memory API at 10.1.2.1:3111 to inspect sessions and observations
resource: agentmemory://observation/obs_mxvy9zgq_d7867ef2bdbe
tags: ["agent memory API", "session observation count", "SSH tunnel port forwarding", "Bearer token authentication", "commandrun"]
timestamp: 2026-12-20T14:37:31.466079+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

Executed Python code to query the local agent memory API through an SSH tunnel. The code authenticated using a secret from ~/.agentmemory/.env, listed sessions, found local-f1484e with 110 recent observations, confirmed hermes-6159 has zero observations, verified no iii process is running, and confirmed the tunnel is active on port 3111.

## Facts
- Session local-f1484e4e69f42615b377d9632608586344 has 110 observations, last timestamp 2026-12-20T14:37:19.985065+00:00
- Session hermes-6159cf81c8631e99e7c0c1e2c4dfcb931 has 0 observations, project "Work", agent hermes-0589b57bf3873149c
- local-f1484e session project is /Users/davec/.hermes, updated 2026-12-20T14:37:20.033Z
- No iii process running (pgrep returned none)
- SSH tunnel (PID 12326, user davec) listening on 127.0.0.1:3111 for agent memory API
- Code retrieved AGENTMEMORY_SECRET from ~/.agentmemory/.env and used Bearer auth for API requests

## Concepts
- agent memory API
- session observation count
- SSH tunnel port forwarding
- Bearer token authentication

## Files
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
