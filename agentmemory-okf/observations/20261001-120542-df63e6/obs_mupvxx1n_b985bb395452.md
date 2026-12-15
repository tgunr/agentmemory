---
type: Search
title: Search task model and provider patterns
description: Searching kanban_db_dispatch.py for task model/provider logic
resource: agentmemory://observation/obs_mupvxx1n_b985bb395452
tags: ["model override", "provider override", "task dispatch", "backend resolution", "search"]
timestamp: 2026-10-01T18:46:25.160174+00:00
source: agentmemory
session_id: 20261001_120542_df63e6
importance: 5
confidence: 1
---
# Summary

The search identified how task models and providers are explicitly overridden in the command dispatch logic. This ensures that workers resolve the specific model against the intended backend provider, avoiding configuration mismatches.

## Facts
- Found task.model_override and task.provider_override usage in kanban_db_dispatch.py
- Provider override is used to prevent "board-stall" caused by model/provider mismatches
- The code extends command arguments with --skills, -m (model), and --provider

## Concepts
- model override
- provider override
- task dispatch
- backend resolution

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 5 · Confidence: 1_
