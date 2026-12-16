---
type: Search
title: Search for model override patterns
description: Searching kanban.py for model configuration logic
resource: agentmemory://observation/obs_mupvxzmh_b8d31084a576
tags: ["model override", "provider override", "argument parsing", "kanban CLI", "search"]
timestamp: 2026-10-01T18:46:28.501253+00:00
source: agentmemory
session_id: 20261001_120542_df63e6
importance: 4
confidence: 1
---
# Summary

Searched the kanban.py file to identify how model overrides are passed via arguments and stored in tasks. The results show that model and provider overrides are part of the task configuration and are applied via a database connection.

## Facts
- The pattern 'model_override' or '--model' returned 23 matches.
- Lines 371, 515, and 517 handle 'model_override' logic in kanban.py.
- The code uses 'model_override' and 'provider_override' to configure task execution.
- A 'set_model_override' method exists on the kb object (kb.set_model_override).

## Concepts
- model override
- provider override
- argument parsing
- kanban CLI

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban.py`

_Importance: 4 · Confidence: 1_
