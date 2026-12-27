---
type: CommandRun
title: Compared mini and pve agent memory session sets
description: Ran Python diff against localhost API and cached session file
resource: agentmemory://observation/obs_mxvy03xm_3bad62460258
tags: ["session synchronization", "agent memory API", "session diff / cache consistency", "Bearer token authentication", "commandrun"]
timestamp: 2026-12-20T14:29:50.697241+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

Executed a Python snippet that authenticated to the local agent memory API, fetched the current session list, and diffed it against a previously saved pve session cache. The comparison revealed a small but nonzero drift between the two stores, listing 26 mini-only sessions with timestamps, observation counts, and projects. This matters for detecting synchronization gaps between live and cached session data.

## Facts
- mini API returned 10679 sessions; pve cache contained 10695 sessions
- 26 session IDs present in mini but not in pve; 42 present in pve but not in mini
- Sessions fetched via curl with Bearer token from AGENTMEMORY_SECRET in ~/.agentmemory/.env
- API endpoint: http://127.0.0.1:3111/agentmemory/sessions
- 25 mini-only sessions are local- prefixed under project /Users/davec/.hermes
- One mini-only session hermes-6159cf81c8631e99e7c0c1e2c4dfcb93135b89e19e4 (project Work, 0 observations)
- Data written to /tmp/mini_sessions.json; compared against /tmp/pve_sessions.json

## Concepts
- session synchronization
- agent memory API
- session diff / cache consistency
- Bearer token authentication

## Files
- `/tmp/mini_sessions.json`
- `/tmp/pve_sessions.json`
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
