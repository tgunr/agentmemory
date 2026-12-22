---
type: CommandRun
title: AgentMemory health diagnostic script crashed on functionMetrics type mismatch
description: Local agentmemory service on port 3111; circuitBreaker open with 3 failures
resource: agentmemory://observation/obs_muurmda1_52002617bc93
tags: ["agentmemory health API", "circuit breaker", "functionMetrics", "localhost:3111", "SQLite state database", "commandrun"]
timestamp: 2026-10-05T04:44:18.742654+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 4
confidence: 1
---
# Summary

A diagnostic Python script queried the local agentmemory health API and discovered the circuit breaker is open with 3 failures. It then crashed when attempting to call .items() on functionMetrics, which the API returned as a list rather than a dictionary. The script exited with code 1 before it could complete the planned analysis of observation coverage by profile and source using the SQLite state database.

## Facts
- Health endpoint returned keys: circuitBreaker, functionMetrics, health, service, status, version, viewerPort, viewerSkipped
- circuitBreaker state is "open" with failures: 3, lastFailureAt: 1791101040310, openedAt: 1791175414794
- Script crashed with AttributeError: 'list' object has no attribute 'items' because functionMetrics is a list, not a dict
- Exit code 1; script terminated before completing session/profile coverage analysis
- Agentmemory service queried at http://127.0.0.1:3111/agentmemory/ with Bearer auth from ~/.agentmemory/.env
- Session ID 20261004_233515_2ac5e9 was targeted for observation lookup
- SQLite state database at ~/.hermes/state.db was to be queried for sessions table

## Concepts
- agentmemory health API
- circuit breaker
- functionMetrics
- localhost:3111
- SQLite state database

## Files
- `~/.agentmemory/.env`
- `~/.hermes/state.db`

_Importance: 4 · Confidence: 1_
