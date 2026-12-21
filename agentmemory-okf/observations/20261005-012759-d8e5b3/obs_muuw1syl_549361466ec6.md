---
type: CommandRun
title: SQLite query finds models with negative estimated costs
description: Ran against ~/.hermes/state.db to identify LLM models with est<0 over last 30 days
resource: agentmemory://observation/obs_muuw1syl_549361466ec6
tags: ["SQLite query", "LLM cost tracking", "negative estimated costs", "データ整合性", "commandrun"]
timestamp: 2026-10-05T06:48:17.371644+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

Executed a terminal sqlite3 command to audit LLM session costs in the Hermes state database. The query identified five models with negative estimated costs over the past 30 days, all with missing actual cost data and mixed unknown/estimated cost statuses, indicating potential data integrity issues in cost tracking.

## Facts
- Query: SELECT model, sum(estimated_cost_usd), sum(actual_cost_usd), count(*), group_concat(DISTINCT cost_status) FROM sessions WHERE started_at > now-30 days GROUP BY model HAVING est<0
- 5 models returned with negative estimated costs: kilo-auto/balanced (-330131.0), kilo-auto/efficient (-14400597.0), kilo-auto/free (-280098.0), openrouter/auto (-201013.0), upstage/solar-pro4:free (-18029.0)
- All returned rows have empty actual_cost_usd and cost_status values of unknown and/or estimated
- kilo-auto/efficient has the most negative estimate (-14,400,597.0) across 72 sessions
- Database path: ~/.hermes/state.db

## Concepts
- SQLite query
- LLM cost tracking
- negative estimated costs
- データ整合性

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
