---
type: CommandRun
title: Inspected session_model_usage schema and recent rows
description: Read SQLite token/cost usage data from ~/.hermes/state.db
resource: agentmemory://observation/obs_mtyeqln3_2b6fb8e020f0
tags: ["SQLite", "token usage", "cost tracking", "kilocode gateway", "commandrun"]
timestamp: 2026-09-12T13:15:03.564807+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

Ran a SQLite inspection of session_model_usage to review schema and recent usage. The output shows gateway billing/token aggregates across multiple sessions and models, including an anomalous negative estimated cost for kilo-auto/efficient.

## Facts
- Database: ~/.hermes/state.db; table: session_model_usage.
- Schema has 18 columns: session_id, model, billing_provider, billing_base_url, billing_mode, task, api_call_count, input_tokens, output_tokens, cache_read_tokens, cache_write_tokens, reasoning_tokens, estimated_cost_usd, actual_cost_usd, cost_status, cost_source, first_seen, last_seen.
- Recent rows include kilocode gateway usage for cron and interactive sessions.
- Models shown include anthropic/claude-sonnet-5, kilo-auto/frontier, kilo-auto/efficient, deepseek/deepseek-v4-pro-0813, and deepseek/deepseek-v4-flash-0731.
- Row for session 20260912_071642_47f640 with model kilo-auto/efficient has estimated_cost_usd -126654.0 and cost_status unknown.
- Shown rows have actual_cost_usd 0.0 and cost_status values that are blank or unknown.

## Concepts
- SQLite
- token usage
- cost tracking
- kilocode gateway

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
