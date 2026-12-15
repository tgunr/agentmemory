---
type: CommandRun
title: Check model usage and billing status
description: Running diagnostic scripts and querying local SQLite state database
resource: agentmemory://observation/obs_mxnn5ira_8bd066b3ab9a
tags: ["billing provider tracking", "model usage metrics", "SQLite telemetry", "session_model_usage", "commandrun"]
timestamp: 2026-12-14T19:03:58.006749+00:00
source: agentmemory
session_id: local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d
importance: 3
confidence: 1
---
# Summary

The agent executed a series of commands to inspect local usage logs and billing provider statistics. This provides visibility into token consumption patterns and the specific models being used across different billing tiers.

## Facts
- Ran python3 kilo_usage.py in ~/.hermes/scripts
- Querying ~/.hermes/state.db for session_model_usage metrics
- Total usage count: 93 sessions across various providers
- Highest usage provider is 'kilocode' with 1376 sessions
- Recent models include subquadratic/subq-savant-1.4 and google/gemma-4-26b-a4b-it

## Concepts
- billing provider tracking
- model usage metrics
- SQLite telemetry
- session_model_usage

## Files
- `~/.hermes/scripts/kilo_usage.py`
- `~/.hermes/state.db`
- `~/.hermes/scripts/kilo_usage_status.json`

_Importance: 3 · Confidence: 1_
