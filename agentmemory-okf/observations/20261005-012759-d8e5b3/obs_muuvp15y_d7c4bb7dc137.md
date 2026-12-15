---
type: CommandRun
title: Query model usage statistics
description: Executing SQLite query on session_model_usage table
resource: agentmemory://observation/obs_muuvp15y_d7c4bb7dc137
tags: ["SQL aggregation", "LLM usage metrics", "token usage analysis", "billing provider analysis", "commandrun"]
timestamp: 2026-10-05T06:38:21.476697+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 4
confidence: 1
---
# Summary

The user executed a Python script to run a SQL query against the local Hermes state database. This provides a detailed breakdown of model performance, usage volume, and costs across different providers.

## Facts
- Query aggregates sessions, calls, tokens (input, output, reasoning, cache), and estimated cost by model and billing provider.
- Top models by call volume include kilo-auto/efficient (10796 calls) and tencent/hy3:free (9519 calls).
- Significant token usage is observed for kilo-auto/efficient and upstage/solar-pro4:free.
- Some cost entries show extreme negative values, suggesting potential data issues or credits in the estimated_cost_usd column.

## Concepts
- SQL aggregation
- LLM usage metrics
- token usage analysis
- billing provider analysis

## Files
- `~/.hermes/state.db`

_Importance: 4 · Confidence: 1_
