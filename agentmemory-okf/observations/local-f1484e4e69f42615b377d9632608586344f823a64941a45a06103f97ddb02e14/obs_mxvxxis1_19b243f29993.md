---
type: Error
title: SSH agentmemory sessions query failed due to unquoted key
description: Remote curl to 10.1.2.1 agentmemory sessions endpoint
resource: agentmemory://observation/obs_mxvxxis1_19b243f29993
tags: ["shell quoting", "SSH remote command", "agentmemory sessions", "error"]
timestamp: 2026-12-20T14:27:49.967972+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 3
confidence: 1
---
# Summary

An SSH-based query to the remote agentmemory sessions endpoint failed because the inner Python expression referenced sessions as a bare identifier instead of a string literal. The fix is to quote it as "sessions" so d.get("sessions", d) works correctly. No data was retrieved.

## Facts
- Command read AGENTMEMORY_SECRET from ~/.agentmemory/.env and SSH'd to 10.1.2.1
- Inner Python snippet used d.get(sessions,d) without quotes around sessions
- Resulting NameError: name 'sessions' is not defined
- Remote endpoint queried: http://127.0.0.1:3111/agentmemory/sessions

## Concepts
- shell quoting
- SSH remote command
- agentmemory sessions

## Files
- `~/.agentmemory/.env`

_Importance: 3 · Confidence: 1_
