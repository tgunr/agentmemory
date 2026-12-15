---
type: CommandRun
title: Inspect GPU monitor jobs and system prompt schema
description: Querying cron jobs and SQLite database schemas
resource: agentmemory://observation/obs_mxmwi3iq_0b9307f02789
tags: ["SQLite schema inspection", "cron job monitoring", "SQLite triggers", "Full Text Search (FTS)", "commandrun"]
timestamp: 2026-12-14T06:37:55.154343+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 5
confidence: 1
---
# Summary

The user executed a composite shell command to inspect specific cron jobs and the schema of several SQLite databases. This reveals the structure of system prompts and message triggers within the hermes environment.

## Facts
- GPU price monitor job found in /Users/davec/.hermes/cron/jobs.json
- GPU price monitor prompt: "Run the GPU price monitor script and deliver its markdown output verbatim."
- system_prompts table in all state.db files contains: hash, prompt
- Multiple message-related triggers exist in state.db, including FTS and display logic

## Concepts
- SQLite schema inspection
- cron job monitoring
- SQLite triggers
- Full Text Search (FTS)

## Files
- `/Users/davec/.hermes/cron/jobs.json`
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/profiles/cc/state.db`
- `/Users/davec/.hermes/profiles/ai/state.db`

_Importance: 5 · Confidence: 1_
