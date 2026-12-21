---
type: CommandRun
title: SQLite cost analysis query on Hermes state database
description: Ran two sqlite3 queries against ~/.hermes/state.db to examine session cost distribution over 30 days
resource: agentmemory://observation/obs_muuw116a_b0c8790fd916
tags: ["SQLite database query", "cost distribution analysis", "session cost tracking", "negative cost anomaly", "commandrun"]
timestamp: 2026-10-05T06:47:41.359156+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

Executed Python code using hermes_tools terminal to query the Hermes state database via sqlite3. The first query aggregated per-session cost statistics grouped by model, cost_status, and cost_source, showing kilo-auto/free and kilo-auto/frontier as the most used models. The second query identified the five sessions with the most negative estimated costs, all belonging to kilo-auto/efficient with values ranging from -1.6M to -748K USD, suggesting a data anomaly or billing issue with that model provider.

## Facts
- Database path: ~/.hermes/state.db
- Time range: sessions started within last 30 days
- Top model by session count: kilo-auto/free with 281 sessions
- kilo-auto/efficient shows large negative estimated costs: -1610742.0 min, -224528.1 avg across 58 sessions
- Most negative single session: id 20260930_062027_920d61, model kilo-auto/efficient, estimated_cost_usd -1610742.0, 68 API calls
- Other highly negative kilo-auto/efficient sessions: -958552.0, -773770.0, -768086.0, -748501.0
- cost_status values observed: estimated, unknown
- cost_source values observed: provider_models_api, none
- free-mix model: 15 sessions, max cost 0.26, avg 0.02, cost_source none
- Query execution: 2 tool calls, 0.28 seconds duration, exit code 0

## Concepts
- SQLite database query
- cost distribution analysis
- session cost tracking
- negative cost anomaly

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
