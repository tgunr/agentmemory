---
type: CommandRun
title: Query session model usage from SQLite
description: Checking billing and token usage for the current session
resource: agentmemory://observation/obs_mxnn5quy_b04de8fd919a
tags: ["sqlite3", "billing tracking", "token usage", "session management", "commandrun"]
timestamp: 2026-12-14T19:04:08.506913+00:00
source: agentmemory
session_id: local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d
importance: 3
confidence: 1
---
# Summary

The agent attempted to retrieve billing and token usage statistics for the current session from the local Hermes state database. No records were returned for the provided session ID, suggesting no usage data has been recorded yet for this specific session.

## Facts
- Command executed: sqlite3 -readonly ~/.hermes/state.db
- Query targets session_model_usage table
- Fields queried: model, billing_provider, billing_base_url, billing_mode, task, api_call_count, input_tokens, output_tokens, last_seen
- The command returned an empty output string

## Concepts
- sqlite3
- billing tracking
- token usage
- session management

## Files
- `~/.hermes/state.db`

_Importance: 3 · Confidence: 1_
