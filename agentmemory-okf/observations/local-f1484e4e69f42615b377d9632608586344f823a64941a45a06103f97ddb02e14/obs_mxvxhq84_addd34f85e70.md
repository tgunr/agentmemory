---
type: CommandRun
title: Retrieved Hermes agent memory session via localhost API
description: execute_code tool queried local agent memory service for session hermes-6159...
resource: agentmemory://observation/obs_mxvxhq84_addd34f85e70
tags: ["agent memory session API", "Hermes memory profile", "localhost service authentication", "commandrun"]
timestamp: 2026-12-20T14:15:33.123771+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

The execute_code tool ran two terminal commands: first it authenticated to a local agent memory API using a secret from ~/.agentmemory/.env, filtered sessions matching hermes-6159, and printed session JSON; second it resolved Hermes profile directory paths. The session was found active with zero observations under project Work.

## Facts
- Session ID: hermes-6159cf81c8631e99e7c0c1e2c4dfcb93135b89e19e4f33a37aac06d464ee8a55
- Agent ID: hermes-0589b57bf3873149cc96060bcaad4e55
- Session status: active, observationCount: 0, project: Work, cwd: /Users/davec/Work
- Session started at 2026-12-20T14:09:20.133Z
- Resolved Hermes profile path: /Users/davec/.hermes/profiles/develop
- Resolved Hermes root path: /Users/davec/.hermes
- Command read AGENTMEMORY_SECRET from ~/.agentmemory/.env and called http://127.0.0.1:3111/agentmemory/sessions

## Concepts
- agent memory session API
- Hermes memory profile
- localhost service authentication

## Files
- `~/.agentmemory/.env`
- `/Users/davec/.hermes/profiles/develop`
- `/Users/davec/.hermes`

_Importance: 5 · Confidence: 1_
