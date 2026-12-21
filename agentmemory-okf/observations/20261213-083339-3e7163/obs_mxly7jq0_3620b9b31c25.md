---
type: CommandRun
title: Diagnosed Hermes gateway lock and session write refusals
description: post_tool_call hook output from terminal diagnostic command
resource: agentmemory://observation/obs_mxly7jq0_3620b9b31c25
tags: ["file locking / flock", "Hermes gateway profile ownership", "session write refused", "log diagnostics", "commandrun"]
timestamp: 2026-12-13T14:37:55.992665+00:00
source: agentmemory
session_id: 20261213_083339_3e7163
importance: 5
confidence: 1
---
# Summary

A terminal diagnostic was run to investigate Hermes session write failures. The grep revealed 751 refusals today, with recent logs indicating the gateway runtime already owns the user profile and is unreachable. The flock probe confirmed the gateway lock file is currently free, suggesting the gateway is not actively holding the lock despite log messages claiming ownership.

## Facts
- Task ID: 20261213_083339_3e7163; tool call ID: call_function_acd3krvfi1fo_2; status ok, exit code 0, duration 206ms
- Current time: 2026-12-13 08:37:55 UTC
- 751 "session write refused" occurrences in ~/.hermes/logs/gui.log today
- Last 6 log entries show gateway runtime owns profile /Users/davec/.hermes with messages "Exclusive maintenance refused" and "gateway owner not reachable (starting)" around 08:36:21
- flock probe on ~/.hermes/gateway.lock returned FREE (no holder), meaning offline reservation would win now
- Command used fcntl.flock with LOCK_EX | LOCK_NB in read-only mode (no record write)

## Concepts
- file locking / flock
- Hermes gateway profile ownership
- session write refused
- log diagnostics

## Files
- `~/.hermes/logs/gui.log`
- `~/.hermes/gateway.lock`
- `~/.hermes/hermes-agent`

_Importance: 5 · Confidence: 1_
