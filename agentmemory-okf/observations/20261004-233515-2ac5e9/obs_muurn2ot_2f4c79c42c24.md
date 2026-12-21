---
type: CommandRun
title: AgentMemory health and session coverage diagnostic script
description: Ran inline Python script querying local AgentMemory API and SQLite state DB
resource: agentmemory://observation/obs_muurn2ot_2f4c79c42c24
tags: ["AgentMemory health check", "circuit breaker", "session coverage analysis", "SQLite state database", "API health endpoint", "commandrun"]
timestamp: 2026-10-05T04:44:51.675487+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 5
confidence: 1
---
# Summary

A diagnostic Python script was executed via terminal to check the health of the local AgentMemory service and compare session coverage between the SQLite state database (~/.hermes/state.db) and the AgentMemory API over the past 7 days. The circuit breaker is currently open with 3 failures, though no individual function metrics show failures. The service reports healthy status but with a tight memory heap at 91% (RSS 209MB). The script's coverage gap analysis output was truncated and not fully captured.

## Facts
- Script read AGENTMEMORY_SECRET from ~/.agentmemory/.env and called http://127.0.0.1:3111/agentmemory/health and /agentmemory/sessions
- Circuit breaker state: open, failures: 3, lastFailureAt: 2026-10-04 03:04:00, openedAt: 2026-10-04 23:44:18
- No function metrics reported failures; health.notes status: healthy, memory_heap_tight_91%_rss209mb, uptimeSeconds: 74525.53, kvConnectivity ok, eventLoopLagMs: 0.089
- Script compared sessions from ~/.hermes/state.db (last 7 days) against API session observationCount to identify coverage gaps by profile and source
- Output was truncated mid-health.notes workers list; coverage statistics sections were not visible in the captured output

## Concepts
- AgentMemory health check
- circuit breaker
- session coverage analysis
- SQLite state database
- API health endpoint

## Files
- `~/.agentmemory/.env`
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
