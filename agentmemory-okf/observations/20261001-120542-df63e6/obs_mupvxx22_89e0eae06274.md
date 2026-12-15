---
type: Search
title: Search for 'model' in kanban_tools.py
description: Analyzing task field definitions and model-related logic
resource: agentmemory://observation/obs_mupvxx22_89e0eae06274
tags: ["task schema", "model override", "auxiliary model", "heartbeat mechanism", "search"]
timestamp: 2026-10-01T18:46:25.175979+00:00
source: agentmemory
session_id: 20261001_120542_df63e6
importance: 4
confidence: 1
---
# Summary

Searched for the term 'model' within kanban_tools.py to understand how model overrides and auxiliary models are handled in task schemas. Identified relevant fields in task and summary tuples, and discovered the logic for checking auxiliary model availability for goal judging.

## Facts
- _TASK_FIELDS includes 'model_override' and 'provider_override'
- _TASK_SUMMARY_FIELDS includes 'model_override' and 'provider_override'
- _goal_judge_available function checks for the presence of an auxiliary client and model
- _AUTO_HEARTBEAT_MIN_INTERVAL_SECONDS is set to 60.0 seconds

## Concepts
- task schema
- model override
- auxiliary model
- heartbeat mechanism

## Files
- `/Users/davec/.hermes/hermes-agent/tools/kanban_tools.py`

_Importance: 4 · Confidence: 1_
