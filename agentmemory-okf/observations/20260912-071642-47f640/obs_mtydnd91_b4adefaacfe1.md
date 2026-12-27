---
type: CommandRun
title: Queried session_model_usage table in ~/.hermes/state.db
description: Inspected schema and recent rows of model usage tracking database
resource: agentmemory://observation/obs_mtydnd91_b4adefaacfe1
tags: ["SQLite database", "AI model usage tracking", "token counting and cost estimation", "commandrun"]
timestamp: 2026-09-12T12:44:33.100932+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

Ran sqlite3 against ~/.hermes/state.db to dump the session_model_usage schema and the 10 most recent rows. The table tracks per-session AI model usage including token counts, costs, billing provider info, and timestamps. Several sessions are visible with different models and tasks, and one row has a suspiciously negative estimated cost.

## Facts
- Database path: ~/.hermes/state.db
- Table: session_model_usage with 18 columns including session_id (TEXT PK), model, billing_provider, billing_base_url, billing_mode, task, token counters (input/output/cache/reasoning), cost fields, and timestamps
- Billing provider: kilocode; base URL: https://api.kilo.ai/api/gateway
- Observed models: kilo-auto/efficient, deepseek/deepseek-v4-flash-0731, anthropic/claude-sonnet-5, kilo-auto/frontier, google/gemma-4-26b-a4b-it
- Tasks observed: chat_completions, compression, approval
- One row shows estimated_cost_usd of -29445.0 (anomalous negative value)
- Timestamps stored as Unix epoch REAL values (e.g., 1789217052.0460212)

## Concepts
- SQLite database
- AI model usage tracking
- token counting and cost estimation

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
