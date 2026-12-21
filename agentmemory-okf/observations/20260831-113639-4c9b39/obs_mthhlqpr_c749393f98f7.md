---
type: CommandRun
title: AgentMemory health check blocked by hardline parser rule
description: Attempted authenticated health check to localhost:3111 via curl
resource: agentmemory://observation/obs_mthhlqpr_c749393f98f7
tags: ["AgentMemory health endpoint", "curl bearer authentication", "command parser blocklist", "blocked script recovery", "commandrun"]
timestamp: 2026-08-31T17:03:10.716348+00:00
source: agentmemory
session_id: 20260831_113639_4c9b39
importance: 2
confidence: 1
---
# Summary

An attempt to check AgentMemory health with an authenticated curl request was blocked by the agent's command safety layer rather than executed. The blocked command was saved as a script for possible manual review and separate execution.

## Facts
- The terminal command tried to read AGENTMEMORY_SECRET from ~/.agentmemory/.env and call http://127.0.0.1:3111/agentmemory/health with a Bearer token.
- The command was blocked before execution with status blocked and exit_code -1.
- The error said the payload hit a hardline command parser limit or malformed executable payload and was on an unconditional blocklist, not executable via the agent even with --yolo, /yolo, approvals.mode=off, or cron approve mode.
- The command was saved to /Users/davec/.hermes/cache/blocked-scripts/blocked-1788195790-f1129acc.sh; suggested recovery is to review it and run terminal(command="bash /Users/davec/.hermes/cache/blocked-scripts/blocked-1788195790-f1129acc.sh"), with instruction not to retry inline.

## Concepts
- AgentMemory health endpoint
- curl bearer authentication
- command parser blocklist
- blocked script recovery

## Files
- `/Users/davec/.hermes/cache/blocked-scripts/blocked-1788195790-f1129acc.sh`

_Importance: 2 · Confidence: 1_
