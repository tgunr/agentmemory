---
type: CommandRun
title: Hermes vs Agent Memory coverage gap analysis
description: Diagnostic script compared last 7 days of Hermes sessions against Agent Memory observations
resource: agentmemory://observation/obs_muurlt0o_71db1f56f454
tags: ["memory synchronization coverage", "Agent Memory write path", "circuit breaker open", "observability gap analysis", "commandrun"]
timestamp: 2026-10-05T04:43:52.487465+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 5
confidence: 1
---
# Summary

A Python diagnostic script compared recent Hermes sessions against Agent Memory to measure memory synchronization coverage. It found 77 of 174 recent Hermes sessions missing or empty in Agent Memory, indicating a significant sync gap, and reported the Agent Memory write-path circuit breaker is currently open, which likely explains the missing observations.

## Facts
- 174 Hermes sessions in last 7 days; 2932 total Agent Memory sessions
- 97/174 Hermes sessions covered with observations; 77 missing or empty in Agent Memory
- Missing sessions include cron, desktop, oneshot, and kanban sources; several have zero tool_call_count
- Current session 20261004_233515_2ac5e9 has 13 observations in Agent Memory (types shown as None)
- Agent Memory health endpoint reports circuitBreaker state: open; notes: None
- Script read secret from ~/.agentmemory/.env and queried ~/.hermes/state.db and http://127.0.0.1:3111/agentmemory
- Exit code 0; no errors returned

## Concepts
- memory synchronization coverage
- Agent Memory write path
- circuit breaker open
- observability gap analysis

## Files
- `~/.hermes/state.db`
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
